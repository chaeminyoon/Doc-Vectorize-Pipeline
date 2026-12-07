<p align="center">
  <a href="README.md">English</a> | <a href="README.ko.md">한국어</a>
</p>

<h1 align="center">공문서 벡터 검색 데이터 파이프라인 (ODT → pgvector)</h1>

<p align="center">폐쇄망 환경에서 행정 공문서(ODT)를 파싱·청킹·임베딩해 PostgreSQL + pgvector에 적재하고 의미 검색과 구조화 허가필드 추출을 제공하는 파이프라인</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/PostgreSQL-16%20%2B%20pgvector-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL 16 + pgvector">
  <img src="https://img.shields.io/badge/Embedding-BGE--M3%20(1024d)-orange" alt="BGE-M3 1024d">
  <img src="https://img.shields.io/badge/Docker-air--gapped%20deploy-2496ED?logo=docker&logoColor=white" alt="Air-gapped Docker">
  <a href="https://github.com/chaeminyoon/Doc-Vectorize-Pipeline/actions/workflows/ci.yml"><img src="https://github.com/chaeminyoon/Doc-Vectorize-Pipeline/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT"></a>
</p>

공유수면 점용·사용 허가 공문 약 14개 연도(2013~2026) 분량을 폐쇄망 환경에서 의미 검색과 조건 기반 SQL 분석이 가능하도록 색인·구조화하기 위해 구축했습니다.

## 데모 미리보기

저장소에 포함된 [가상 데모 공문 3건](demo_data/)(첨부 PDF·HWP 포함)을 실제로 적재하고 검색한 캡처입니다.

**적재**: ODT 파싱 -> 청킹(표 보존) -> BGE-M3 `1024d` 임베딩 -> pgvector 적재

![pipeline run](docs/images/pipeline-run.svg)

**검색**: 기본 벡터 검색, 기업·기관명 감지 시 벡터 + 키워드 하이브리드 검색 자동 전환

![semantic search](docs/images/hybrid-search.svg)

7단계 전체 실행 캡처(9개 허가필드 추출, HWP `BinData` 이미지 추출, 4테이블 행 확인, SHA-256 증분 스킵): **[docs/DEMO.ko.md](docs/DEMO.ko.md)**

## 아키텍처 및 데이터 모델

```mermaid
flowchart TD
    A["CLI: main.py"] -->|run| B["DocumentPipeline<br/>(src/pipeline/processor.py)"]

    B --> C["MetadataLoader<br/>엑셀/CSV 문서목록 로딩"]
    B --> D["find_odt_files()<br/>연도별 디렉터리 스캔"]
    D --> E["ThreadPoolExecutor<br/>파일 단위 병렬 처리"]

    E --> F["ODTParser.parse()<br/>본문/표/첨부/기안자/결재일 추출<br/>+ SHA-256 파일 해시"]
    F --> G{"IncrementalUpdater<br/>해시 변경?"}
    G -->|No| H["skip"]
    G -->|Yes| I["SemanticDocumentChunker<br/>한국어 청킹 (표는 통째로)"]
    F --> J["PermitFieldExtractor<br/>허가정보 9개 필드 규칙 추출"]

    I --> K["BGEM3Embedder<br/>1024차원 임베딩"]
    K --> L["VectorRepository.upsert"]
    J --> L
    C --> L

    L --> M[("PostgreSQL + pgvector<br/>documents / document_chunks<br/>attachments / permit_extractions")]

    M -->|sync-to-mirror| N["MirrorRepository"]
    N --> O[("일반 PostgreSQL (서버 B)<br/>embedding = double precision[]<br/>permit -> 기존 연계 테이블 upsert")]
```

문서 1건을 `doc_id` 기준 4개 정규화 테이블로 분해 적재해 벡터 검색 결과와 구조화 허가 필터를 함께 조인합니다.

```mermaid
erDiagram
    documents ||--o{ document_chunks : "1:N (cascade)"
    documents ||--o{ attachments : "1:N (cascade)"
    documents ||--o| permit_extractions : "1:1"

    documents {
        varchar doc_id PK "문서 ID"
        text title "제목"
        varchar dept_name "부서"
        date report_date "결재일"
        varchar biz_full_path "분류 경로"
        varchar file_hash "SHA-256 (증분 판단)"
    }
    document_chunks {
        varchar chunk_id PK
        varchar doc_id FK
        varchar chunk_type "text | table"
        text text "청크 본문"
        vector embedding "vector(1024) - IVFFlat"
    }
    attachments {
        int attachment_id PK
        varchar doc_id FK
        varchar file_name "PDF / HWP"
        int file_order "첨부 순서"
        bool is_main_pdf "본문 PDF 여부"
    }
    permit_extractions {
        varchar doc_id PK "FK, 1:1"
        varchar org_nm "허가기관"
        text ask_org_nm "피허가자"
        text addr "위치"
        text xtn "면적"
        date permit_start_date "허가 시작일"
        date permit_end_date "허가 종료일"
        float confidence "추출 신뢰도"
    }
```

## 파이프라인 동작 및 설계 결정

1. **메타데이터 및 ODT 파싱**: `MetadataLoader`가 한글·영문·약어 3종 헤더를 자동 감지(실패 시 위치 기반 폴백)합니다. `ODTParser`는 `lxml`로 `content.xml`을 문서 순서대로 읽어 표를 Markdown으로 변환하고 결재표에서 기안자·부서·결재일을 추출하며, SHA-256 해시 비교로 미변경 문서를 건너뜁니다.
2. **한국어 특화 청킹**: 한국어 종결어미(`다.`, `니다.`) 기준으로 `1024`토큰(`128` 오버랩) 재귀 분할하며 표는 분할하지 않습니다. 오프라인·모킹 테스트 중 토크나이저 초기화에 묶이지 않도록 한글 `1.5 토큰/문자` 추정치를 사용합니다.
3. **규칙 기반 9개 허가필드 추출**: 붕괴된 표·Markdown key-value·서술형 정규식 등 10개 이상 추출기를 결합해 허가기관·피허가자·위치·면적·기간·금액 등 9개 필드를 추출하고, 필드별 오탐 제거 및 기관명 화이트리스트 정규화를 적용합니다.
4. **첨부 수집 및 HWP 이미지 추출**: 동일 폴더의 PDF/HWP를 `attachments`로 수집하고, 구형 HWP(OLE) `BinData` 스트림에서 매직바이트·zlib 상한 검증을 거쳐 내장 이미지를 추출합니다.
5. **BGE-M3 색인 및 하이브리드 검색**: `1024d` 임베딩을 pgvector `IVFFlat` 코사인 인덱스에 저장합니다(고정된 공문서 아카이브 기준 메모리 예측 가능성과 빠른 오프라인 재구축 때문에 `IVFFlat`을 택했으며, 동적 증가 코퍼스에는 `HNSW`가 유리합니다). 쿼리에서 기업·기관명이 감지되면 벡터+키워드 하이브리드로 자동 전환합니다.
6. **미러 동기화 및 폐쇄망 반출**: `MirrorRepository`와 `sync/` 컨테이너는 `Vector(1024)`를 `double precision[]`로 변환해 일반 PostgreSQL에 동기화하며 대상 DB의 기존 연계 테이블을 건드리지 않습니다(테스트로 보장). `scripts/build_onprem_bundle.ps1`이 앱·DB·모델 스냅샷을 단일 오프라인 번들로 묶습니다.

## 보안 설계 (시큐어 코딩)

- **CWE-20 / CWE-22**: CLI 인자·환경변수 검증 및 허용 루트 외부 경로 탐색 차단
- **CWE-209 / CWE-532**: 로그에서 절대경로 제거 및 DB URL 비밀번호 마스킹
- **XXE / zip-bomb 방어**: `lxml` 외부 엔티티·DTD·네트워크 비활성화, `content.xml` 20MB·압축비 200배 제한
- **공급망·SQL 인젝션 방어**: 모델 로딩을 `BAAI/bge-m3` 또는 로컬 경로로 제한, 바인딩 파라미터 및 `LIKE` 이스케이프 적용

## 실행 방법

### 데모 재현 (동봉 가상 공문 3건)

```bash
pip install -r requirements.txt

# pgvector DB 기동
docker run -d --name demo-pgvector -e POSTGRES_DB=vectordb -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=demo -p 15499:5432 pgvector/pgvector:pg16

# 데모 데이터 적재 및 검색
export DATABASE_URL=postgresql://postgres:demo@localhost:15499/vectordb
export METADATA_DOC_LIST=./demo_data/metadata
python main.py run --init-db -d demo_data/docs
python main.py search "항로 준설 협의" --top-k 3

# 첨부 HWP 내장 이미지만 추출
python main.py run -d demo_data/docs --extract-hwp-images --skip-pipeline
```

### 기본 명령 및 테스트

```bash
python main.py run --init-db       # 전체 적재
python main.py run --mock          # GPU/모델 없이 테스트
python main.py run                 # SHA-256 증분 적재
python main.py stats               # DB 통계
python main.py sync-to-mirror      # 미러 DB 동기화
pytest -q tests/                   # 9개 테스트 모듈 (CI 검증)
```

Docker 운영 및 폐쇄망 반출 상세 절차는 [HOW_TO_RUN.md](HOW_TO_RUN.md), [ONPREM_DOCKER.md](ONPREM_DOCKER.md), [MIRROR_SYNC.md](MIRROR_SYNC.md)를 참고하세요.

## 프로젝트 구조 및 라이선스

```text
├─ main.py / config/settings.py       # CLI 진입점 및 pydantic 환경설정
├─ src/
│  ├─ pipeline/processor.py           # DocumentPipeline 오케스트레이터
│  ├─ parsers/odt_parser.py           # ODT XML 파싱 및 첨부 수집
│  ├─ chunkers/semantic_chunker.py    # 한국어 특화 청킹
│  ├─ embeddings/bge_embedder.py      # BGE-M3 + Mock 임베더
│  ├─ extractors/permit_field_extractor.py # 9개 허가필드 추출기
│  ├─ metadata/loader.py              # 엑셀/CSV 메타데이터 매핑
│  ├─ vectordb/                       # pgvector 및 미러 PG 저장소
│  ├─ quality/ & converters/          # 감사, 마스킹, HWP BinData 이미지 추출
├─ sync/sync_to_mirror.py             # 경량 독립 동기화 컨테이너
├─ scripts/build_onprem_bundle.ps1    # 폐쇄망 번들 빌더
└─ tests/                             # 9개 pytest 모듈 (추출·보안·미러 정책·스키마)
```

라이선스: [MIT](LICENSE)
