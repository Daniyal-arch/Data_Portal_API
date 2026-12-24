# GeoDataHub: Architecture

GeoDataHub turns a plain-English request such as *"Sentinel-2 images of Paris from last month
with less than 20% cloud cover"* into a search across Earth-observation data providers, and
then downloads the matching products. One core library serves four interfaces: a Python API,
a CLI, a REST API (FastAPI), an MCP server for AI assistants, and a QGIS plugin with an AI
dataset-recommendation chat.

```
Python 3.8+ · EODAG (provider abstraction) · FastAPI · MCP · QGIS / PyQt
LLM parsing: Groq, Ollama or OpenRouter, with an offline regex fallback · Nominatim geocoding
```

---

## 1. System overview

```mermaid
flowchart TB
    subgraph Interfaces["Interfaces (thin adapters)"]
        CLI["CLI<br/>geodatahub/cli.py"]
        PYAPI["Python API<br/>search_natural_language()"]
        REST["REST API<br/>geodatahub_api/main.py"]
        MCP["MCP server<br/>geodatahub_mcp/server.py"]
        QGIS["QGIS plugin<br/>geodatahub_qgis/"]
    end

    subgraph Core["Core library (geodatahub/)"]
        NLP["NLParser<br/>nlp/parser.py"]
        LLM["LLM clients<br/>nlp/llm_client.py"]
        GEO["Geocoder<br/>nlp/geocoder.py"]
        MODEL["DataRequest / SearchResult<br/>models/"]
        HUB["GeoDataHub<br/>core/downloader.py"]
        CAT["Static catalogues<br/>eodag_catalog.py, data_sources.py"]
        WF["Analysis workflows<br/>workflows.py"]
        PCFG["ProviderConfigManager<br/>provider_config.py"]
    end

    subgraph External["External services"]
        GROQ["Groq API"]
        OLLAMA["Ollama (local)"]
        OR["OpenRouter"]
        NOM["Nominatim (OSM)"]
        EODAG["EODAG"]
        PROV["Copernicus Data Space, USGS,<br/>AWS, Planetary Computer, ..."]
    end

    CLI & PYAPI & REST & MCP & QGIS --> NLP
    CLI & PYAPI & REST & MCP & QGIS --> HUB
    REST & QGIS --> CAT & WF & PCFG
    NLP --> LLM --> GROQ & OLLAMA & OR
    NLP --> GEO --> NOM
    NLP --> MODEL
    HUB --> MODEL
    HUB --> EODAG --> PROV
    PCFG -->|reads| YML[("~/.config/eodag/eodag.yml")]
```

The main design rule: **all logic is in the core library, and every interface is a thin
adapter over it.** The CLI, the REST API, the MCP server and the QGIS plugin build the same
`DataRequest` and call the same `GeoDataHub.search()` and `download()`. A fix in the parser
or the search reaches all four interfaces at once.

---

## 2. Core domain model

`geodatahub/models/` holds the two types that every layer speaks.

**`DataRequest`** (`models/request.py`) is the one request model for all interfaces:

| Field | Meaning |
|---|---|
| `data_type` | `DataType` enum: optical, SAR, DEM, land cover, climate, population, air quality |
| `product` | provider-neutral product code, e.g. `S2_MSI_L2A`, `LANDSAT_C2L2`, `COP-DEM_GLO-30` |
| `provider` | optional preferred provider |
| `geometry` / `bbox` / `location_name` | area of interest: GeoJSON, `(minx, miny, maxx, maxy)`, or a name to geocode |
| `start_date`, `end_date` | `YYYY-MM-DD` |
| `cloud_cover_max` | 0-100 |
| `limit`, `output_format` | result cap; GeoTIFF, COG, NetCDF or raw |

`__post_init__` validates the request at construction: strings are converted to enums, the
bbox must have four values, and cloud cover must be in range. An invalid request fails early,
before any network call.

**`SearchResult`** (`models/result.py`) is the provider-neutral result: id, title, provider,
product type, footprint geometry and bbox, acquisition datetime, cloud cover, thumbnail URL,
size, metadata, and a private reference to the EODAG product needed to download it.

---

## 3. Natural-language parsing

```mermaid
flowchart LR
    Q["query text"] --> HAS{"LLM client<br/>available?"}
    HAS -->|yes| LLMP["prompt with schema,<br/>product and time mappings"]
    LLMP --> EXTRACT["extract JSON object<br/>from the reply"]
    EXTRACT --> OK{"valid JSON?"}
    OK -->|yes| DICT["dict to DataRequest"]
    OK -->|"no / exception"| RX
    HAS -->|no| RX["regex parser<br/>product, dates, cloud cover, location"]
    RX --> DICT
    DICT --> LOC{"bbox given?"}
    LOC -->|no, location name| GC["Nominatim geocode<br/>1 request / s"] --> REQ["DataRequest"]
    LOC -->|yes| REQ
```

- **Graceful degradation.** The LLM gives better recall on free-form phrasing. If no LLM is
  configured, or the call fails or returns invalid JSON, the regex parser takes over. The tool
  therefore always works offline and without keys, and it gets better when a key is present.
- **Strategy pattern for providers.** `BaseLLMClient` defines `complete(prompt) -> str`.
  `GroqClient`, `OllamaClient` and `OpenRouterClient` implement it. `get_llm_client("auto")`
  picks the first one that is available: Groq if `GROQ_API_KEY` is set, then Ollama if
  `localhost:11434` answers within 2 s, then OpenRouter. Adding a provider is one class.
- **Prompt as a contract.** The prompt defines the exact JSON shape and the mappings from
  everyday words to product codes ("s2" → `S2_MSI_L2A`, "elevation" → `COP-DEM_GLO-30`) and
  from phrases to dates and cloud cover. Small, cheap models (Llama 3.1 8B) are enough because
  the task is extraction, not reasoning.
- **Robust JSON extraction.** Models often wrap JSON in prose, so `_extract_json` finds the
  first balanced object before `json.loads`.
- **Geocoding** (`nlp/geocoder.py`): a location name becomes a bbox and a GeoJSON geometry
  through Nominatim. A client-side limiter enforces Nominatim's policy of at most one request
  per second, and requests send an identifying `User-Agent`.

---

## 4. Search and download through EODAG

`GeoDataHub` (`core/downloader.py`) wraps **EODAG** (Earth Observation Data Access Gateway).
EODAG is an adapter over dozens of providers. Each provider has its own API (STAC, OpenSearch,
OData, USGS M2M) and its own authentication, and EODAG hides both behind one `search()` /
`download()` interface with shared product-type names.

```mermaid
sequenceDiagram
    participant C as Caller (any interface)
    participant P as NLParser
    participant H as GeoDataHub
    participant E as EODAG
    participant S as Provider (e.g. Copernicus)

    C->>P: parse("Sentinel-2 of Paris, last month, < 20% cloud")
    P-->>C: DataRequest(product=S2_MSI_L2A, bbox, dates, cloud_cover_max=20)
    C->>H: search(request)
    H->>H: map DataRequest to EODAG params<br/>(productType, geom, start, end, cloudCover, provider)
    H->>E: dag.search(**params)
    E->>S: provider-specific query + auth
    S-->>E: products
    E-->>H: SearchResult list (EODAG)
    H-->>C: SearchResult list (ours), capped at limit
    C->>H: download(result, output_dir)
    H->>E: product.download()
    E->>S: authenticated download
    H-->>C: local file path
```

- **Mapping layer**: `search()` translates the neutral `DataRequest` into EODAG parameters.
  A bbox becomes `{lonmin, latmin, lonmax, latmax}`. Without a product, the default is
  Sentinel-2 L2A. Results are converted into `SearchResult`, so no interface depends on EODAG
  types.
- **Credentials** stay in EODAG's own config (`~/.config/eodag/eodag.yml`), never in this code.
  Provider priority decides which one answers when several serve a product.

### Provider awareness

`ProviderConfigManager` (`provider_config.py`) reads `eodag.yml` and answers practical
questions: which providers are configured, whether a product can be accessed now, which other
providers serve it, and what the config snippet for a missing provider looks like. The REST API
and the QGIS plugin use it to tell the user *why* a search returned nothing and how to fix it.

---

## 5. Catalogues and recommendations

- **`eodag_catalog.py`** is a static catalogue of EODAG providers and products (status, auth
  type, free or paid, sensor type). It is **generated** by `scripts/fetch_eodag_catalog.py`
  from a live EODAG instance, so lookups (`get_providers_for_product`,
  `get_alternative_providers`, `search_products`) need no network and no EODAG start-up.
- **`data_sources.py`** is a curated catalogue of data sources with metadata for
  recommendations: category, resolution, revisit time, typical uses and keywords.
  `get_sources_for_analysis(text)` matches an analysis description to sources.
- **`workflows.py`** holds analysis templates: steps, required data and spectral indices
  (NDVI, NDWI, NBR, ...) with band formulas per sensor. `match_workflow(query)` finds
  templates for a task, and `get_qgis_formula("NDVI", "sentinel2")` returns a QGIS
  raster-calculator expression.

Together these answer the question that comes before a search: *"I want to map flood extent.
Which data do I need, and what do I do with it?"*

---

## 6. Interfaces

| Interface | Entry point | Notes |
|---|---|---|
| Python API | `geodatahub.search_natural_language()`, `GeoDataHub` | keyword overrides after parsing |
| CLI | `geodatahub search / download / list` (`cli.py`) | |
| REST API | `uvicorn geodatahub_api.main:app` | OpenAPI at `/docs`; Pydantic request and response models |
| MCP server | `python -m geodatahub_mcp` | stdio transport; six tools for AI assistants (see below) |
| QGIS plugin | `geodatahub_qgis/` | search dialog, recommendation chat, results added as layers |

**REST endpoints**: `POST /search` (structured), `GET /search/nl` (natural language),
`POST /download`, `POST /search-and-download`, `GET /products`, `GET /products/{id}`,
`GET /providers`, `GET /data-types`, `GET /datasources`, `GET /datasources/{id}`,
`POST /datasources/recommend`, `GET /health`.

**MCP tools** (`geodatahub_mcp/server.py`): `search_satellite_data` (natural language),
`search_satellite_data_structured`, `download_satellite_data`, `list_data_providers`,
`list_products`, `geocode_location`. An assistant such as Claude Desktop can find and download
imagery as part of a conversation.

**QGIS plugin**:

- The search dialog has a natural-language tab and an advanced tab. It can use the **current
  map canvas extent** as the area of interest, and it adds downloaded rasters to the project
  as layers.
- Network work runs in **`QThread` workers** (`SearchWorker`, `DownloadWorker`, `AIWorker`)
  that report back through Qt signals. The QGIS UI thread is never blocked.
- The recommendation dialog is a chat: it builds a prompt from the conversation history, the
  data-source catalogue and the workflows, and asks the LLM which data and workflow fit the
  user's task. Without an LLM, a rule-based fallback matches the question to a workflow and returns its
  steps and index formulas.

---

## 7. Design decisions and trade-offs

| Decision | Alternative | Why | Cost |
|---|---|---|---|
| One core library, thin interfaces | Logic per interface | one fix reaches CLI, REST, MCP and QGIS | the core must stay UI-agnostic |
| EODAG as provider layer | Own client per provider | dozens of providers, auth and protocols handled | EODAG's start-up time and its abstractions |
| LLM first, regex fallback | LLM only | works offline and free; better with a key | two parsers to keep in step |
| Small open models (Llama 3.1 8B) | Large frontier models | extraction is easy; free tiers and local Ollama | weaker on unusual phrasing |
| Generated static catalogue | Query EODAG every time | instant lookups, no network | must be regenerated when EODAG changes |
| Nominatim | Commercial geocoder | free, no key | 1 request/s; place-level precision |

---

## 8. Known limitations and next steps

These are the gaps between the current prototype and a multi-user service, with the fix for
each.

| Limitation | Effect | Next step |
|---|---|---|
| REST keeps recent results in a module-level dict (`_last_search_results`) | works with one process only; grows without limit; lost on restart | Redis (or SQLite) result cache with a TTL, keyed per session |
| `/download` runs synchronously | a large scene blocks the worker for minutes | job queue (RQ, Celery or Arq): `202 Accepted` + job id, `GET /jobs/{id}` for status |
| Caller-supplied `output_dir` and a hard-coded default path | unsafe on a shared server; not portable | one configured download root (pydantic-settings), names resolved inside it |
| The LLM prompt asks for relative dates ("last month") without today's date | the model can guess the wrong year | resolve relative dates in code, or inject today's date into the prompt |
| Free-text JSON from the LLM | occasional invalid replies | structured output or tool calling against the `DataRequest` JSON schema |
| `print` for diagnostics | no levels or correlation in production | `logging` with request ids |
| CORS `*`, no auth | fine locally, not for a public service | API keys or OAuth; explicit origin list; rate limits per key |
| Tests cover models and the regex parser | provider integration is untested | recorded EODAG responses (VCR) for search; contract tests per interface |

Planned features: STAC output for results, cloud-optimised clipping on download (read only the
area of interest from a COG), and caching of geocodes.

---

## 9. Repository map

```
geodatahub/
  models/          DataRequest, SearchResult, enums
  nlp/             NLParser (LLM + regex), LLM clients, Nominatim geocoder
  core/            GeoDataHub: EODAG search, download, product mapping
  eodag_catalog.py generated provider and product catalogue
  data_sources.py  curated data sources for recommendations
  workflows.py     analysis templates and spectral indices
  provider_config.py  reads eodag.yml, access checks, setup guides
  cli.py
geodatahub_api/    FastAPI service
geodatahub_mcp/    MCP server (stdio)
geodatahub_qgis/   QGIS plugin: search dialog, recommendation chat
scripts/           catalogue generator
tests/             model and parser tests
examples/          Python and REST client examples
```
