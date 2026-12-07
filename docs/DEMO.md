<p align="left">
  <a href="DEMO.md">English</a> | <a href="DEMO.ko.md">한국어</a> · <a href="../README.md">Back to README</a>
</p>

# 7-Step Pipeline Demo Captures

All captures below were recorded from real runs against the three fictional demo permit documents bundled in [`demo_data/`](../demo_data/) (including attached PDF and HWP files). Terminal output appears in Korean because the pipeline processes Korean government records.

1. **Ingestion**: ODT parsing -> table-preserving chunking -> BGE-M3 embedding -> pgvector upsert

![pipeline run](images/en/pipeline-run.svg)

2. **Search**: Defaults to cosine vector search; automatically switches to hybrid search when an organization or company name is detected

![semantic search](images/en/hybrid-search.svg)

3. **Permit field extraction**: Extracts nine structured fields from body text and tables with confidence scores

![permit extraction](images/en/permit-extraction.svg)

4. **Attachment collection + HWP embedded image extraction**: Pulls embedded images from `BinData` streams inside attached HWP (OLE) files

![hwp image extraction](images/en/hwp-image-extraction.svg)

5. **Normalized 4-table output**: Documents, chunks, attachments, and extracted permit rows

![db tables](images/en/db-tables.svg)

6. **Per-table row contents**: `documents` merges parsed values with spreadsheet metadata; `document_chunks` stores chunk text alongside 1024-dimension pgvector embeddings

![table rows](images/en/table-rows.svg)

7. **Incremental ingestion**: Unchanged documents are skipped via SHA-256 hash comparison; only modified records re-embed

![incremental update](images/en/incremental-update.svg)
