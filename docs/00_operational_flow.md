# A.X.I.O.M. — Module 00: Complete Operational Flow
## End-to-End Request Pipeline: HTTP Request to Grounded Response

> **Elevator Summary:** Every incoming user query traverses an 11-stage sequential pipeline with target latency budgets, cryptographic security verification, and risk-tiered quality gates. Design targets specify Cache Hits in $<15\text{ms}$, Standard-Path Text RAG streaming in $<600\text{ms}$ TTFT (with trailing groundedness verification), Strict-Path Legal/Finance buffered responses in $1.5\text{s} - 2.5\text{s}$ E2E (with synchronous $\ge 0.90$ blocking), and Omnimodal Video RAG in $<2.5\text{s}$.

---

## 1. Full Pipeline Architecture Diagram

```mermaid
sequenceDiagram
    autonumber
    actor User as Client / User
    participant Gateway as 1. API Gateway (JWT Auth)
    participant GuardIn as 2. Input Guardrails
    participant Cache as 3. Role-Scoped Redis Cache
    participant Qdrant as 4. Qdrant HNSW Pre-Filter
    participant Router as 5. Modality Router
    participant ModelRouter as 6. Department Model Router
    participant LLM as 7. LLM / VLM Generation
    participant GuardOut as 8. Output Guardrails
    participant Telemetry as 9. RAG Triad Telemetry (Async)
    participant CacheWrite as 10. Cache Write (Async)

    User->>Gateway: HTTP Request (Bearer JWT + Query + Modality)
    alt Invalid Token / Expired
        Gateway-->>User: 401 Unauthorized (<0.5ms)
    end
    Gateway->>GuardIn: Validate Tenant, Dept, Clearance (<0.5ms)
    alt Prompt Injection / PII Detected
        GuardIn-->>User: 400 Bad Request (<5ms)
    end
    GuardIn->>Cache: Role-Scoped Key + PolicyEpoch Lookup (<15ms)
    alt Cache HIT (L1 Exact SHA-256 or L2 Vector >= 0.92)
        Cache-->>User: Return Instant Cached Response (<15ms)
    else Cache MISS
        Cache->>Qdrant: Execute HNSW Pre-Filter (RBAC Checkpoint 2) (<20ms)
        Qdrant->>Router: Retrieve Filtered Candidate Chunks
        Router->>ModelRouter: Multi-Vector / Hybrid RRF Context Pack
        ModelRouter->>LLM: Cost-Optimized Route (Flash-Lite / Flash / Pro)
        alt Standard Path (HR / Support / Engineering)
            LLM-->>User: Stream Tokens Immediately (<600ms TTFT Target)
            LLM->>GuardOut: Post-Stream Groundedness Verification (~200-400ms)
            alt Groundedness >= 0.90
                GuardOut-->>User: Trailing SSE Event [Verified · Grounded + Citations]
                par Asynchronous Telemetry & Cache Write
                    GuardOut-)Telemetry: Async OpenTelemetry Trace & RAG Triad Logging
                    GuardOut-)CacheWrite: Store Verified Payload (24h TTL + PolicyEpoch)
                end
            else Groundedness < 0.90
                GuardOut-->>User: Trailing SSE Event [Low Grounding Confidence — Verify Sources]
                GuardOut-)Telemetry: Log Grounding Alert (Skip Redis Cache Write)
            end
        else Strict Path (Legal / Finance — High Cost of Error)
            LLM->>GuardOut: Buffer Complete Response (No Streaming)
            alt Groundedness < 0.90 (Unbacked Claims)
                GuardOut-->>User: Hard Block — Safe Failure Warning (Citation Gap)
            else Groundedness >= 0.90
                GuardOut-->>User: Verified Answer + [Ref X] Citations (1.5-2.5s E2E Target)
                par Asynchronous Telemetry & Cache Write
                    GuardOut-)Telemetry: Async OpenTelemetry Trace & RAG Triad Logging
                    GuardOut-)CacheWrite: Store Verified Payload (24h TTL + PolicyEpoch)
                end
            end
        end
    end
```

---

## 2. The 11 Sequential Execution Stages (Design Targets)

| Stage | Subsystem | Target Latency | SLA Ceiling | Primary Architectural Function |
| :--- | :--- | :---: | :---: | :--- |
| **01** | **API Gateway** | `< 0.5ms` | `1.0ms` | Decodes JWT Bearer token; extracts `Tenant_ID`, `Department`, `Clearance_Level`; computes `Permission_Hash = SHA256(Tenant + Dept + Clearance)`. Rejects invalid tokens with HTTP 401. |
| **02** | **Input Guardrails** | `< 5.0ms` | `10.0ms` | Regex & classifier sanitization: strips PII, blocks adversarial jailbreaks/prompt injection, and enforces character bounds. |
| **03** | **Role-Scoped Cache** | `< 15.0ms` | `30.0ms` | Reads `PolicyEpoch` (`<0.5ms`) and checks L1 Exact Hash (SHA-256) and L2 Semantic Vector Similarity ($\ge 0.92$) in Redis RAM. On hit, bypasses vector search and LLM generation entirely. |
| **04** | **Qdrant Pre-Filter** | `< 20.0ms` | `50.0ms` | Enforces Checkpoint 2 RBAC directly inside Qdrant HNSW graph before similarity calculations: `rbac_roles CONTAINS user_role AND required_clearance <= user_clearance`. |
| **05** | **Modality Router** | `< 1.0ms` | `5.0ms` | Directs query to specialized retrieval engines: Text (Matryoshka + BM25 RRF), Image (ColPali ViT MaxSim + Binary Quantization), Audio (WhisperX + CLAP), or Video (3-Stream Temporal). |
| **06** | **Department Router** | `< 0.5ms` | `2.0ms` | Directs context to optimal intelligence tier: HR/Support $\to$ Gemini Flash-Lite; Engineering $\to$ Flash; Legal/Finance $\to$ Pro (**88.2%** modeled cost reduction). |
| **07** | **LLM/VLM Generation** | `< 600ms` TTFT / `1.5–2.5s` E2E | `4000ms` | Synthesizes answers under strict 8,000-token context budget. Standard Path streams tokens immediately; Strict Legal/Finance Path buffers full output prior to verification. Governed by a 6-key round-robin pool with stateful circuit breakers. |
| **08** | **Output Guardrails** | `~200–400ms` | `600ms` | Computes Faithfulness/Groundedness ($\ge 0.90$ target). Standard Path appends a trailing SSE Verified badge or Low-Grounding warning and skips Redis caching on failure; Strict Path synchronously blocks unverified output. |
| **09** | **RAG Triad Scoring** | *Async* | *Async* | Non-blocking telemetry: evaluates Context Relevance, Groundedness, and Answer Relevance. Emits OpenTelemetry traces without blocking response delivery. |
| **10** | **Cache Write** | *Async* | *Async* | Stores verified ($\ge 0.90$ grounded), pre-sanitized answer payload in Redis RAM under the caller's role-scoped + `PolicyEpoch` key with a 24-hour TTL. |
| **11** | **Client Delivery** | `< 1.0ms` | `5.0ms` | Delivers structured response with verified inline `[Ref X]` citations, document links, verification status event, and precise audio/video playback timestamps. |

---

## 3. Safe Failure Decision Gates

In enterprise mission-critical deployments, **a confident wrong answer is catastrophic**. A.X.I.O.M. introduces deterministic circuit breakers at four failure boundaries:

```text
[ Gate 1: Authentication ] ──► Invalid / Expired JWT ──────────────► HTTP 401 Unauthorized (Zero data exposed)
[ Gate 2: Retrieval ]      ──► Context Relevance < 0.40 ──────────► Block LLM generation; return Knowledge Gap notice
[ Gate 3: Generation ]     ──► Groundedness Score < 0.90 ─────────► Standard: trailing Low-Grounding warning + skip cache
                                                                    Strict (Legal/Finance): hard block + Safe Failure notice
[ Gate 4: Infrastructure ] ──► Upstream API HTTP 429 / 503 ───────► Instant fallback to Flash-Lite or local Ollama
```

---

## 4. Target End-to-End Latency Summary (Design Budgets)

```text
Cache Hit (L1/L2):               [========] ~15ms (99% latency reduction)
Text RAG (Standard TTFT):        [================================] ~450ms - 600ms (streaming + trailing SSE verify)
Text RAG (Strict Buffered E2E):  [==========================================================] ~1500ms - 2500ms (Legal/Finance)
Visual RAG (ColPali Retrieval):  [============================================] ~750ms - 1100ms (Binary Quant + SSD rescore)
Video 3-Stream RAG:              [================================================================] ~1800ms - 2400ms
```
