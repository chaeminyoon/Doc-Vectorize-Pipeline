<p align="center">
  <a href="README.md">English</a> | <a href="README.ko.md">한국어</a>
</p>

<h1 align="center">Document-to-Vector Search Pipeline (ODT → pgvector)</h1>

<p align="center">Air-gapped document ingestion, Korean-aware chunking, BGE-M3 pgvector indexing, and rule-based structured extraction for government permit records.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/PostgreSQL-16%20%2B%20pgvector-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL 16 + pgvector">
  <img src="https://img.shields.io/badge/Embedding-BGE--M3%20(1024d)-orange" alt="BGE-M3 1024d">
  <img src="https://img.shields.io/badge/Docker-air--gapped%20deploy-2496ED?logo=docker&logoColor=white" alt="Air-gapped Docker">
  <a href="https://github.com/chaeminyoon/Doc-Vectorize-Pipeline/actions/workflows/ci.yml"><img src="https://github.com/chaeminyoon/Doc-Vectorize-Pipeline/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT"></a>
</p>

Built to index ~14 years (2013–2026) of Korean coastal and marine land-use permit records (`공유수면 점용·사용 허가`) for air-gapped semantic search and structured SQL analytics.

## Demo Preview

Captured from real runs against the three fictional demo ODT documents (with PDF and HWP attachments) bundled in [`demo_data/`](demo_data/). Terminal output appears in Korean because the pipeline processes Korean records.

**Ingestion**: ODT parsing -> table-preserving chunking -> BGE-M3 `1024d` embedding -> pgvector upsert

![pipeline run](docs/images/en/pipeline-run.svg)

**Search**: Cosine vector search by default; switches automatically to vector + keyword hybrid search when an organization or company name is detected

![semantic search](docs/images/en/hybrid-search.svg)

Full 7-step terminal captures (permit extraction, HWP `BinData` image extraction, 4-table row inspection, and SHA-256 incremental skip): **[docs/DEMO.md](docs/DEMO.md)**

## Architecture & Data Model

```mermaid
flowchart TD
    A["CLI: main.py"] -->|run| B["DocumentPipeline<br/>(src/pipeline/processor.py)"]

    B --> C["MetadataLoader<br/>Excel/CSV document list"]
    B --> D["find_odt_files()<br/>scan year directories"]
    D --> E["ThreadPoolExecutor<br/>per-file parallelism"]

    E --> F["ODTParser.parse()<br/>body/tables/attachments/case officer/date<br/>+ SHA-256 file hash"]
    F --> G{"IncrementalUpdater<br/>hash changed?"}
    G -->|No| H["skip"]
    G -->|Yes| I["SemanticDocumentChunker<br/>Korean chunking (tables kept whole)"]
    F --> J["PermitFieldExtractor<br/>rule-based 9-field extraction"]

    I --> K["BGEM3Embedder<br/>1024-dim embeddings"]
    K --> L["VectorRepository.upsert"]
    J --> L
    C --> L

    L --> M[("PostgreSQL + pgvector<br/>documents / document_chunks<br/>attachments / permit_extractions")]

    M -->|sync-to-mirror| N["MirrorRepository"]
    N --> O[("plain PostgreSQL (Server B)<br/>embedding = double precision[]<br/>permit -> upsert into existing link table")]
```

Each document decomposes across four normalized tables so semantic vector matches and SQL permit filters join on `doc_id`:

```mermaid
erDiagram
    documents ||--o{ document_chunks : "1:N (cascade)"
    documents ||--o{ attachments : "1:N (cascade)"
    documents ||--o| permit_extractions : "1:1"

    documents {
        varchar doc_id PK "document ID"
        text title
        varchar dept_name "department"
        date report_date "approval date"
        varchar biz_full_path "category path"
        varchar file_hash "SHA-256 (incremental check)"
    }
    document_chunks {
        varchar chunk_id PK
        varchar doc_id FK
        varchar chunk_type "text | table"
        text text "chunk body"
        vector embedding "vector(1024) - IVFFlat"
    }
    attachments {
        int attachment_id PK
        varchar doc_id FK
        varchar file_name "PDF / HWP"
        int file_order "attachment order"
        bool is_main_pdf "main-body PDF flag"
    }
    permit_extractions {
        varchar doc_id PK "FK, 1:1"
        varchar org_nm "issuing authority"
        text ask_org_nm "permittee"
        text addr "location"
        text xtn "area"
        date permit_start_date
        date permit_end_date
        float confidence "extraction confidence"
    }
```

## Pipeline & Design Decisions

1. **Metadata & ODT parsing**: `MetadataLoader` indexes document-list spreadsheets across Korean, English, or abbreviated schemas (with positional fallback). `ODTParser` parses `content.xml` via `lxml` in document order, renders tables as Markdown, extracts case officer (`기안자`), department, and approval date from the final approval table, and computes a SHA-256 hash so unchanged records are skipped on re-runs.
2. **Korean-aware chunking**: Splits recursively on Korean sentence endings (`다.`, `니다.`) at `1024` tokens (`128` overlap) while keeping every table intact as a single chunk. Uses a lightweight `1.5 tokens/Korean char` estimator so chunking stays decoupled from model tokenizer loading during offline/mock runs.
3. **Rule-based permit extraction**: Runs 10+ extractors (collapsed-table patterns, Markdown key-value tables, narrative regexes) to populate 9 permit fields (`org_nm`, `ask_org_nm`, `addr`, `xtn`, period, fee, etc.) with per-field false-positive sanitizers and authority normalization.
4. **HWP attachment & image extraction**: Collects sibling PDF/HWP attachments (`attachments`) and binary-parses `BinData` streams from legacy Korean HWP (OLE) files with magic-byte checks, zlib bounds, and decompression guards.
5. **BGE-M3 indexing & hybrid search**: Stores `1024d` embeddings in pgvector with an `IVFFlat` cosine index (chosen for predictable memory usage and fast offline rebuilds on bounded archives; `HNSW` is preferable if scaling dynamically without reindexing). Queries use the BGE instruction prefix and switch to weighted vector + keyword hybrid search when proper-noun company/organization patterns are detected.
6. **Mirror sync & air-gapped deployment**: `MirrorRepository` and `sync/` export `Vector(1024)` to `double precision[]` on plain PostgreSQL targets while never creating or dropping the target system's existing link table (enforced by tests). `scripts/build_onprem_bundle.ps1` bundles app, DB, and model snapshots into a single offline tar archive.

## Security Hardening

- **CWE-20 / CWE-22**: Strict validation on CLI arguments/env vars and root-bounded file path checks prevent traversal.
- **CWE-209 / CWE-532**: Logs strip absolute paths to filenames and mask DB credentials.
- **XXE & zip-bomb defense**: `lxml` disables external entities, DTDs, and network access; enforces `20 MB` `content.xml` and `200x` compression-ratio caps.
- **Supply-chain & SQL safety**: Restricts model loading to `BAAI/bge-m3` or verified local paths; uses bound parameters and `LIKE` escaping.

## Getting Started

### Reproduce the Demo (3 Fictional Permit Records Included)

```bash
pip install -r requirements.txt

# Start pgvector DB
docker run -d --name demo-pgvector -e POSTGRES_DB=vectordb -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=demo -p 15499:5432 pgvector/pgvector:pg16

# Ingest demo data and run search
export DATABASE_URL=postgresql://postgres:demo@localhost:15499/vectordb
export METADATA_DOC_LIST=./demo_data/metadata
python main.py run --init-db -d demo_data/docs
python main.py search "항로 준설 협의" --top-k 3

# Extract embedded images from attached HWP files only
python main.py run -d demo_data/docs --extract-hwp-images --skip-pipeline
```

### Standard CLI & Tests

```bash
python main.py run --init-db       # full ingestion
python main.py run --mock          # test without GPU/model weights
python main.py run                 # SHA-256 incremental run
python main.py stats               # DB statistics
python main.py sync-to-mirror      # mirror DB sync
pytest -q tests/                   # 9 test modules (CI verified)
```

For Docker operations and air-gapped deployment, see [HOW_TO_RUN.md](HOW_TO_RUN.md), [ONPREM_DOCKER.md](ONPREM_DOCKER.md), and [MIRROR_SYNC.md](MIRROR_SYNC.md).

## Project Layout & License

```text
├─ main.py / config/settings.py       # CLI entry point & pydantic validation
├─ src/
│  ├─ pipeline/processor.py           # DocumentPipeline orchestrator
│  ├─ parsers/odt_parser.py           # ODT XML parsing & attachment discovery
│  ├─ chunkers/semantic_chunker.py    # Korean-aware chunking
│  ├─ embeddings/bge_embedder.py      # BGE-M3 + Mock embedder
│  ├─ extractors/permit_field_extractor.py # 9-field rule extractor
│  ├─ metadata/loader.py              # Excel/CSV metadata mapping
│  ├─ vectordb/                       # pgvector & mirror PG repositories
│  ├─ quality/ & converters/          # Audit checks, masking, HWP BinData extractor
├─ sync/sync_to_mirror.py             # Lightweight standalone sync container
├─ scripts/build_onprem_bundle.ps1    # Air-gapped bundle builder
└─ tests/                             # 9 pytest modules (extractor, security, mirror policy, schema)
```

License: [MIT](LICENSE)
