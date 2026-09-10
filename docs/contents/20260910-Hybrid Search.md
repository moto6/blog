사내 검색 시스템 (Phase 1) 아키텍처 및 구현 요약
1. 최상위 결론 (Top-Level So What)
PostgreSQL(FTS + pgvector) + VoyageAI Rerank 기반의 FastAPI 백엔드를 구축하여 Next.js와 REST API로 연동하는 것이 최소 비용으로 최상의 검색 품질을 내는 최적 전략이다.
2. 핵심 아키텍처 논리 구조 (So What ↔ Why So)
① 파이프라인 구성: 하이브리드 검색 + RRF + Reranker
⚬	[So What] 2단계 검색 구조(Retrieve & Rerank) 및 RRF 상수 ‭$k=60$‬‭‬을 채택한다.
⚬	[Why So 1] 단일 방식의 한계 극복: 단순 FTS(키워드)는 의도/동의어를 못 잡고, 단순 pgvector(의미)는 품번·고유명사·정확한 단어 매칭율이 떨어진다. FTS 100개 + pgvector 100개를 병렬로 뽑아 상호 보완한다.
⚬	[Why So 2] RRF(Reciprocal Rank Fusion) 필요성: 서로 스케일이 다른 FTS 점수와 Vector 유사도 점수를 등수 기반 공식(‭$\frac{1}{60 + r}$‬)으로 정규화하여 중복을 제거하고 상위 50개 후보를 공정하게 추려낸다.
⚬	[Why So 3] Reranker의 효율적배치: Cross-Encoder(Reranker)는 정밀하지만 Latency와 비용이 든다. 전체 DB가 아닌 RRF로 추려낸 50개 후보 문서에만 VoyageAI rerank-2.5-lite를 적용하는 것이 속도(150~300ms)와 정확도를 모두 잡는 표준 기법이다.
② DB 및 백엔드 기술 스택: PostgreSQL + FastAPI
⚬	[So What] Elasticsearch 등 별도 검색 엔진 없이 PostgreSQL 단일 DB와 FastAPI 백엔드로 구현한다.
⚬	[Why So 1] 스케일 적합성: 임직원 300명 규모의 사내 위키/문서 데이터(수십만 청크) 및 트래픽(Peak QPS 2~5건) 수준에서는 Postgres(FTS + pgvector HNSW 인덱스) 하나로 100ms 이내 조회가 가능하다.
⚬	[Why So 2] 파이프라인 구현 편의성: FastAPI는 Async I/O 기반으로 VoyageAI 외부 API 연동, RRF 계산, 비동기 로그 적재(BackgroundTasks)를 가볍고 빠르게 처리할 수 있다.
3. REST API 인터페이스 및 DB 스키마
① REST API 명세
⚬	POST /api/v1/search: 검색어 수신 $\rightarrow$‬ 4단계 파이프라인 수행 ‭$\rightarrow$‬ search_id 및 검색 결과 Top 5~10 반환
⚬	POST /api/v1/search/click: Next.js에서 결과 클릭 시 search_id, doc_id, rank 비동기 적재
② DB 스키마 구조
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

4. 품질 보완 및 확장성 전략 (So What ↔ Why So)
① 비즈니스 스코어링 및 중복 제거
⚬	[So What] 최종 노출 순위는 비즈니스 가중치를 적용하고 동일 문서 중복을 제거한다.
⚬	[Why So]
⚬	점수 공식 ‭$\text{Final Score} = \text{Reranker Score} \times (1 + 0.1 \cdot \log(1 + \text{clicks}))$‬‭‬‭‬‭‬‭‬‭‬‭‬‭‬‭‬‭‬‭‬‭‬ 적용으로 특정 문서의 노출 독점을 방지한다.
⚬	위키 문서 특성상 한 문서에서 여러 청크가 상위권을 독점할 수 있으므로, 동일 doc_id 기준 최상위 1개 청크만 남기는 Collapse 작업을 거쳐 다각적인 정보를 제공한다.
② 장애 대응 및 확장성
⚬	[So What] VoyageAI API 예외 처리(Fallback)를 구축하고 청크 단위 인덱싱을 적용한다.
⚬	[Why So 1] 안정성: 외부 API(VoyageAI) 장애/타임아웃 발생 시, 시스템이 멈추지 않고 2단계 RRF 상위 20개 결과를 즉시 반환하도록 Try-Catch Fallback을 구성한다.
⚬	[Why So 2] 확장성: 향후 사내 위키 등 긴 문서가 들어오더라도 5001,000자 단위 Chunking 파이프라인만 태우면 50만100만 건 이상의 데이터까지 구조 변경 없이 확장 가능하다.