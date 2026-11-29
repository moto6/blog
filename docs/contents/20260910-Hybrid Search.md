# 사내 검색 시스템 (Phase 1) 아키텍처 및 구현 요약

## 결론: PostgreSQL(FTS + pgvector) + VoyageAI Rerank + FastAPI 조합이 최소 비용으로 최상의 검색 품질을 냄

PostgreSQL(FTS + pgvector) + VoyageAI Rerank 기반의 FastAPI 백엔드를 구축하고, Next.js와 REST API로 연동함.
별도 검색 엔진 없이 최소 비용으로 최상의 검색 품질을 내는 전략임.

## 핵심 아키텍처 논리 구조 (So What ↔ Why So)

### 파이프라인 구성: 하이브리드 검색 + RRF + Reranker

- **[So What]** 2단계 검색 구조(Retrieve & Rerank)와 RRF 상수 `k=60`을 채택함
- **[Why So 1] 단일 방식의 한계 극복:** 단순 FTS(키워드)는 의도·동의어를 못 잡고, 단순 pgvector(의미)는 품번·고유명사·정확한 단어 매칭률이 떨어짐. FTS 100개 + pgvector 100개를 병렬로 뽑아 상호 보완함
- **[Why So 2] RRF(Reciprocal Rank Fusion) 필요성:** 스케일이 다른 FTS 점수와 Vector 유사도 점수를 등수 기반 공식 `1 / (60 + r)`로 정규화해 중복을 제거하고, 상위 50개 후보를 공정하게 추림
- **[Why So 3] Reranker의 효율적 배치:** Cross-Encoder(Reranker)는 정밀하지만 Latency와 비용이 듦. 전체 DB가 아닌 RRF로 추린 50개 후보에만 VoyageAI rerank-2.5-lite를 적용하는 것이 속도(150~300ms)와 정확도를 모두 잡는 표준 기법임

### DB 및 백엔드 기술 스택: PostgreSQL + FastAPI

- **[So What]** Elasticsearch 등 별도 검색 엔진 없이 PostgreSQL 단일 DB와 FastAPI 백엔드로 구현함
- **[Why So 1] 스케일 적합성:** 임직원 300명 규모의 사내 위키/문서 데이터(수십만 청크)와 트래픽(Peak QPS 2~5건) 수준에서는 Postgres(FTS + pgvector HNSW 인덱스) 하나로 100ms 이내 조회가 가능함
- **[Why So 2] 파이프라인 구현 편의성:** FastAPI는 Async I/O 기반이라 VoyageAI 외부 API 연동, RRF 계산, 비동기 로그 적재(BackgroundTasks)를 가볍고 빠르게 처리할 수 있음

## REST API 인터페이스 및 DB 스키마

### REST API 명세

- `POST /api/v1/search`: 검색어 수신 → 4단계 파이프라인 수행 → `search_id`와 검색 결과 Top 5~10 반환
- `POST /api/v1/search/click`: Next.js에서 결과 클릭 시 `search_id`, `doc_id`, `rank` 비동기 적재

### DB 스키마 구조

```sql
-- 확장 기능 활성화
CREATE EXTENSION IF NOT EXISTS vector;
CREATE EXTENSION IF NOT EXISTS pg_trgm;

-- 문서 및 청크 테이블
CREATE TABLE documents (
    doc_id VARCHAR(64) PRIMARY KEY,
    title TEXT NOT NULL,
    url TEXT NOT NULL,
    category TEXT
);

CREATE TABLE document_chunks (
    chunk_id VARCHAR(64) PRIMARY KEY,
    doc_id VARCHAR(64) REFERENCES documents(doc_id) ON DELETE CASCADE,
    content_text TEXT NOT NULL,
    embedding vector(1024),
    tsv_content tsvector
);

-- 인덱스
CREATE INDEX idx_chunks_vec ON document_chunks USING hnsw (embedding vector_cosine_ops);
CREATE INDEX idx_chunks_tsv ON document_chunks USING gin (tsv_content);

-- 로그 테이블
CREATE TABLE search_log (
    search_id UUID PRIMARY KEY,
    query TEXT NOT NULL,
    result_count INT NOT NULL,
    latency_ms INT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE click_log (
    id BIGSERIAL PRIMARY KEY,
    search_id UUID REFERENCES search_log(search_id),
    doc_id VARCHAR(64) REFERENCES documents(doc_id),
    rank_position INT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

## 품질 보완 및 확장성 전략 (So What ↔ Why So)

### 비즈니스 스코어링 및 중복 제거

- **[So What]** 최종 노출 순위에 비즈니스 가중치를 적용하고, 동일 문서 중복을 제거함
- **[Why So 1] 점수 공식:** `Final Score = Reranker Score × (1 + 0.1 · log(1 + clicks))`를 적용해 특정 문서의 노출 독점을 방지함
- **[Why So 2] Collapse:** 위키 문서 특성상 한 문서의 여러 청크가 상위권을 독점할 수 있음. 동일 `doc_id` 기준 최상위 1개 청크만 남기는 Collapse 작업을 거쳐 다각적인 정보를 제공함

### 장애 대응 및 확장성

- **[So What]** VoyageAI API 예외 처리(Fallback)를 구축하고, 청크 단위 인덱싱을 적용함
- **[Why So 1] 안정성:** 외부 API(VoyageAI) 장애·타임아웃 시 시스템이 멈추지 않고 2단계 RRF 상위 20개 결과를 즉시 반환하도록 Try-Catch Fallback을 구성함
- **[Why So 2] 확장성:** 향후 사내 위키 등 긴 문서가 들어와도 500~1,000자 단위 Chunking 파이프라인만 태우면 50만~100만 건 이상까지 구조 변경 없이 확장 가능함

## 참고 문서

- [확인 필요] 원본 설계 문서 및 주요 참고 링크 추가 (VoyageAI rerank-2.5-lite, pgvector HNSW, RRF 등)
