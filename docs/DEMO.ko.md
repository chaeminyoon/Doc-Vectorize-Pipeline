<p align="left">
  <a href="DEMO.md">English</a> | <a href="DEMO.ko.md">한국어</a> · <a href="../README.ko.md">README로 돌아가기</a>
</p>

# 7단계 파이프라인 실행 캡처

저장소에 포함된 [가상 데모 공문 3건](../demo_data/)(첨부 PDF·HWP 포함)을 실제로 적재·검색·추출한 7단계 전체 터미널 캡처입니다. 문서 내 기관·기업·지명·인명은 모두 가상입니다.

1. **적재**: ODT 파싱 -> 청킹(표 보존) -> BGE-M3 임베딩 -> pgvector 적재

![pipeline run](images/pipeline-run.svg)

2. **검색**: 기본 벡터 검색, 기업·기관명 감지 시 하이브리드 검색 자동 전환

![semantic search](images/hybrid-search.svg)

3. **허가정보 추출**: 본문·표에서 9개 필드를 규칙 기반 추출 후 신뢰도 점수와 함께 저장

![permit extraction](images/permit-extraction.svg)

4. **첨부파일 수집 + HWP 내장 이미지 추출**: 첨부 HWP(OLE)의 `BinData` 스트림에서 이미지 추출

![hwp image extraction](images/hwp-image-extraction.svg)

5. **정규화 4테이블 적재**: `documents`, `document_chunks`, `attachments`, `permit_extractions`

![db tables](images/db-tables.svg)

6. **테이블별 실제 적재 행**: `documents`는 파싱값+메타데이터 병합, `document_chunks`는 청크 원문과 1024차원 pgvector 임베딩 저장

![table rows](images/table-rows.svg)

7. **증분 적재**: SHA-256 해시가 같은 문서는 skip, 변경된 문서만 재적재

![incremental update](images/incremental-update.svg)
