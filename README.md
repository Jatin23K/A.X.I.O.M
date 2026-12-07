# A.X.I.O.M. — Adaptive eXtended Intelligence & Omnimodal Memory
### Enterprise Multi-Modal RAG & 2-Tier Cache Architecture Specification for C.O.R.E.

[![Architecture Spec](https://img.shields.io/badge/Status-System_Architecture_RFC-blue.svg)](#)
[![Modalities](https://img.shields.io/badge/Modalities-Text_|_Image_|_Audio_|_Video-purple.svg)](#)
[![Cache SLA](https://img.shields.io/badge/Target_Cache_SLA-<15ms-emerald.svg)](#)
[![Security](https://img.shields.io/badge/Security-2--Checkpoint_RBAC-red.svg)](#)
[![Cost Reduction](https://img.shields.io/badge/Modeled_Cost_Savings-88.2%25_via_Model_Routing-orange.svg)](#)

---

## Executive Problem & Engineering Solution

* **The Problem It Kills:** Document Destruction by OCR in Dense Technical Retrieval (RAG).
  * **The Reality:** Standard text RAG requires Optical Character Recognition (OCR) to convert PDFs into text strings. When applied to multi-column financial statements, engineering blueprints, circuit schematics, or complex tables, OCR scrambles the visual geometry, destroying table relationships and turning data into unparseable text soup.
  * **How Naive Engineers Fail:** They chop PDFs into 500-token text chunks, severing table rows from column headers and causing severe RAG hallucinations.
  * **The Architectural Solution:** ColPali vision-language patch embeddings (`1,024` patches/page) compressed in RAM via 1-bit Binary Quantization with SSD top-K rescoring, paired with Matryoshka text slicing (`1536d → 128d`) and role-scoped 2-tier semantic caching with `PolicyEpoch` `O(1)` invalidation.
  * **Design Targets (RFC Modeled Estimates):** **91.7% raw text vector dimension reduction** (`1536d → 128d`), **32× ColPali RAM compression** (`512 KB/page → 16 KB/page`), **$< 15\text{ms}$ target cache hit SLA**, and complete preservation of visual table geometry.

---

## ⚡ 30-Second Executive Pitch
> **A.X.I.O.M.** is designed as the sovereign Knowledge Intelligence Layer RFC for the **C.O.R.E. ecosystem** — an Enterprise RAG & Semantic Cache architecture specification engineered to ingest and retrieve 4 heterogeneous data modalities (**Text, Image, Audio, Video**) with tiered groundedness verification ($\ge 0.90$), 2-checkpoint RBAC security, and `<15ms` target cache response times. Every design decision is backed by mathematical formulations and system trade-offs — from why **ColPali MaxSim** eliminates Cross-Encoder rerankers for visual retrieval (and requires Binary Quantization + SSD rescoring to control RAM), to why **Qdrant HNSW Pre-Filtering** and **`PolicyEpoch` Redis keys** are mandatory to prevent cross-tenant and stale-permission leakage.

---

## 🌐 C.O.R.E. Ecosystem Architecture Connection

A.X.I.O.M. is designed to operate as the central memory and knowledge retrieval backbone across C.O.R.E.'s distributed nodes:

```text
                     ┌─────────────────────────────────────────┐
                     │         C.O.R.E. SOVEREIGN AI OS        │
                     └────────────────────┬────────────────────┘
                                          │
            ┌─────────────────────────────┼─────────────────────────────┐
            │                             │                             │
            ▼                             ▼                             ▼
   ┌─────────────────┐           ┌─────────────────┐           ┌─────────────────┐
   │      JAMES      │           │      DAVID      │           │    A.X.I.O.M.   │
   │  Flutter Mobile │           │  Desktop Python │           │ Omnimodal Memory│
   │   Client Node   │           │   Agent Node    │           │ [THIS RFC SPEC] │
   └─────────────────┘           └─────────────────┘           └────────┬────────┘
                                                                        │
                         ┌───────────────────┬───────────────────┬──────┴────────────┐
                         ▼                   ▼                   ▼                   ▼
                 ┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
                 │  Text Memory │    │ Visual Memory│    │ Voice Memory │    │ Video Memory │
                 │Docs, RFCs, DB│    │Diagrams, PDFs│    │Calls, Notes  │    │Keyframe Sync │
                 └──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘
```

---

## 🔄 End-to-End Operational Sequence (11-Stage Pipeline)

Every user query passes through an 11-stage sequential pipeline with strict latency budgets and fail-safe boundaries:

```mermaid
sequenceDiagram
    autonumber
    actor User as Client Application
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
    alt Invalid / Expired Token
        Gateway-->>User: HTTP 401 Unauthorized (<0.5ms)
    end
    Gateway->>GuardIn: Validate Tenant, Dept, Clearance (<0.5ms)
    alt Prompt Injection / PII
        GuardIn-->>User: HTTP 400 Bad Request (<5ms)
    end
    GuardIn->>Cache: Role-Scoped Key Lookup (<15ms)
    alt Cache HIT (L1 Exact SHA-256 or L2 Vector >= 0.92)
        Cache-->>User: Return Cached Answer (<15ms)
    else Cache MISS
        Cache->>Qdrant: Execute HNSW Pre-Filter (<20ms)
        Qdrant->>Router: Filtered Multi-Vector Context
        Router->>ModelRouter: Modality Context Pack
        ModelRouter->>LLM: Cost-Optimized Route (Flash-Lite / Flash / Pro)
        alt Standard Path (HR / Support / Engineering)
            LLM-->>User: Stream Tokens Immediately (<600ms TTFT Target)
            LLM->>GuardOut: Post-Stream Groundedness Verification (~200-400ms)
            alt Groundedness >= 0.90
                GuardOut-->>User: Trailing SSE Event [Verified · Grounded + Citations]
                par Asynchronous Background Tasks
                    GuardOut-)Telemetry: Async OpenTelemetry Trace & RAG Triad Metrics
                    GuardOut-)CacheWrite: Store Verified Payload in Redis (24h TTL + PolicyEpoch)
                end
            else Groundedness < 0.90
                GuardOut-->>User: Trailing SSE Event [Low Grounding Confidence — Verify Sources]
                GuardOut-)Telemetry: Log Grounding Alert (Skip Redis Cache Write)
            end
        else Strict Path (Legal / Finance — High Cost of Error)
            LLM->>GuardOut: Buffer Complete Output (No Streaming)
            alt Groundedness < 0.90 (Unbacked Claims)
                GuardOut-->>User: Hard Block — Safe Failure Citation Warning
            else Groundedness >= 0.90
                GuardOut-->>User: Verified Answer + Inline [Ref X] Citations (1.5-2.5s E2E Target)
                par Asynchronous Background Tasks
                    GuardOut-)Telemetry: Async OpenTelemetry Trace & RAG Triad Metrics
                    GuardOut-)CacheWrite: Store Verified Payload in Redis (24h TTL + PolicyEpoch)
                end
            end
        end
    end
```

---

## 🎯 4-Modality Engine Matrix

A.X.I.O.M. replaces brittle, text-only RAG pipelines with dedicated, modality-specific retrieval engines:

| Modality | Ingestion & Representation Engine | Retrieval Algorithm | Key Architectural Differentiator |
| :--- | :--- | :--- | :--- |
| **Text** | **Parent-Child Chunking** (1000t / 200t) + **Matryoshka 1536d $\to$ 128d** slicing | **BM25 + HNSW Hybrid RRF** $\to$ Cross-Encoder (`bge-reranker-large`) | 91.7% RAM reduction; Cosine similarity converts to CPU SIMD Dot Product via L2 standardization. |
| **Image** | **ColPali ViT Patches** ($32 \times 32$ grid = 1,024 patch vectors/page, 1-bit Binary Quantized in RAM + SSD rescore) | **MaxSim Late Interaction** $\text{Score} = \sum_{q} \max_{p} (v_q \cdot v_p)$ | **Zero OCR / Zero text parsing.** `512 KB/page` raw `float32` (`~51.2 GB` / 100k pages) compressed **32×** to `16 KB/page` (`~1.6 GB` RAM) with SSD top-50 rescoring. |
| **Audio** | **Dual-Path Pipeline**: WhisperX (`speech_vec`) + CLAP (`acoustic_vec`) — Int8 Scalar Quantized | **Multi-Vector Qdrant Search** (`speech_vec` + `acoustic_vec`, RRF fusion) | Voice Activity Detection (VAD) chunking (10s–45s) prevents mid-word truncation; separate named vectors capture both *what* was said and *how* it sounded. |
| **Video** | **3-Stream Pipeline**: PySceneDetect keyframes (`visual_vec`) + WhisperX (`speech_vec`) + CLAP (`acoustic_vec`) — Int8 Quantized | **3-Stream Temporal RRF Search** with synchronized millisecond offsets | Sparse scene-change keyframes (~4–8 vectors/min) avoid frame-rate RAM bloat; deep-links directly to playback coordinates (`timestamp_start_ms`). |

---

## ⚡ 2-Tier Multi-Modal Cache Architecture

```text
Incoming Query
     │
     ├──► Tier 0: Exact Hash Lookup (< 1ms)
     │    Text: SHA-256 Hash  ·  Image: pHash (Hamming <= 4)  ·  Audio: Chromaprint
     │    └──► HIT: Return Instant Response
     │
     └──► Tier 1: Semantic Vector Cache (~15ms)
          Slices 128d Matryoshka vector in Redis RAM (Cosine Similarity >= 0.92)
          └──► HIT: Return Instant Response (Bypasses Qdrant & LLM!)
          └──► MISS: Pass pre-computed 1536d vector to Qdrant (Zero re-embedding overhead)
```

### Cryptographic Role-Scoped Cache Keys & `O(1)` `PolicyEpoch` Invalidation
$$\text{Key} = \text{SHA256}\Big( \text{TenantID} \parallel \text{DeptID} \parallel \text{ClearanceLevel} \parallel \text{PolicyEpoch} \parallel \text{NormalizedQuery} \Big)$$
* Cryptographically guarantees that executive answers are never leaked to unprivileged employees on identical search strings.
* **`O(1)` Stale-Data & RBAC Invalidation:** Chunk metadata (`doc_version`) keeps Qdrant fresh, while `PolicyEpoch` (a per-tenant/department integer counter in Redis) keeps the cache synchronized. Whenever a document is updated/purged or RBAC clearance changes, a background worker executes `INCR epoch:{tenant}:{dept}` (`<0.5ms`), instantly invalidating all stale cache entries without expensive `O(N)` Redis `SCAN` operations.

---

## 🛡️ 2-Checkpoint Enterprise Zero-Trust Security

1. **Checkpoint 1 (API Gateway Auth, $<0.5\text{ms}$):** Cryptographically verifies RS256 JWT signatures, checks expiration, and extracts `tenant_id`, `department_id`, and `clearance_level` (0 to 3). Unauthorized requests drop immediately.
2. **Checkpoint 2 (Qdrant HNSW Pre-Filtering, $<20\text{ms}$):** Evaluates payload security bitmasks **before** graph traversal:
   $$\text{Filter: } \text{tenant} == \text{user\_tenant} \land \text{dept} == \text{user\_dept} \land \text{clearance} \le \text{user\_clearance} \land \text{is\_active} == \text{true}$$
   * **Why Pre-Filtering vs. Post-Filtering:** Post-filtering causes **Candidate Starvation** (dropping unauthorized vectors after Top-$K$ retrieval leaves the user with 0 candidates) and **Side-Channel Leakage**. Pre-filtering guarantees a full set of $K$ authorized chunks with zero cross-tenant vector exposure.

---

## 📊 Design Target SLAs & Modeled Cost Economics

> **RFC Note:** All latency budgets and cost projections below are **architecture design targets and modeled estimates**, not empirical production benchmarks.

### Target Latency Budget
| Pipeline Segment | Target SLA | Hard Ceiling | Optimization Strategy |
| :--- | :---: | :---: | :--- |
| **JWT Gateway Verification** | `< 0.5ms` | `1.0ms` | Stateless public-key RS256 caching |
| **Cache Hit (L1/L2)** | `< 15.0ms` | `30.0ms` | In-memory Redis Stack HNSW / SIMD Dot Product + `PolicyEpoch` check |
| **Qdrant RBAC Pre-Filter** | `< 20.0ms` | `50.0ms` | Payload bitmask indexing in Rust engine |
| **Full Text RAG Retrieval** | `< 200.0ms` | `400.0ms` | 128d Matryoshka coarse search + Cross-Encoder rerank |
| **Visual ColPali Retrieval** | `< 400.0ms` | `800.0ms` | 1-bit Binary Quantized MaxSim in RAM + SSD top-50 rescore |
| **Standard Path (HR/Eng — Streaming TTFT)** | `< 600.0ms` | `1200.0ms` | Gemini 2.5 Flash/Flash-Lite streaming TTFT + trailing SSE verification (`≥ 0.90`) |
| **Strict Path (Legal/Finance — Buffered E2E)** | `1.5s – 2.5s` | `4000.0ms` | Non-streamed Gemini 2.5 Pro + synchronous Output Guardrails (`≥ 0.90` hard gate) |

### Department Model Routing Cost Economics (Modeled Estimate)
Instead of routing all enterprise traffic through costly frontier models ($20/M reference baseline), A.X.I.O.M. routes queries dynamically by department clearance (assuming an illustrative `60% / 30% / 10%` volume split):
* **HR & Support ($60\%$ volume):** Gemini 2.5 Flash-Lite ($0.10/M tokens, `<300ms` TTFT target).
* **Engineering ($30\%$ volume):** Gemini 2.5 Flash ($1.00/M tokens, `<600ms` TTFT target).
* **Legal & Finance ($10\%$ volume):** Gemini 2.5 Pro ($20.00/M reference tier, `1.5–2.5s` buffered E2E target).

$$\text{Modeled Enterprise API Cost Savings} = 1 - \frac{0.60(0.10) + 0.30(1.00) + 0.10(20.00)}{20.00} = 1 - \frac{2.36}{20.00} = \mathbf{88.2\% \text{ Modeled Reduction}}$$

---

## 📚 Complete Technical Specification Index

Deep-dive architectural RFCs with complete schemas, mathematical derivations, and state machine diagrams are documented in [`/docs`](./docs):

| Chapter | Module Title | Primary Focus & Deliverables |
| :---: | :--- | :--- |
| [**`00`**](./docs/00_operational_flow.md) | **Operational Flow** | 11-stage sequential pipeline, latency budgets, and safe failure decision gates. |
| [**`01`**](./docs/01_cache_architecture.md) | **Cache Architecture** | 2-Tier Multi-Modal Semantic Cache (SHA-256 + Matryoshka 128d) and Role-Scoped Keys. |
| [**`02`**](./docs/02_matryoshka_rag_engine.md) | **Matryoshka RAG Engine** | MRL 1536d $\to$ 128d slicing, L2 standardization, HyDE, and Hybrid RRF BM25+HNSW search. |
| [**`03`**](./docs/03_multimodal_rag.md) | **Omnimodal Engine** | ColPali MaxSim visual retrieval, WhisperX audio alignment, and 3-stream video search. |
| [**`04`**](./docs/04_enterprise_security.md) | **Enterprise Security** | 2-Checkpoint RBAC, 4-tier clearance levels, and Qdrant HNSW pre-filtering proof. |
| [**`05`**](./docs/05_ingestion_etl.md) | **Ingestion ETL & Purge** | Async CQRS write pipeline, 3-state soft-delete versioning, and department retention rules. |
| [**`06`**](./docs/06_observability.md) | **Observability & Telemetry**| RAG Triad scoring ($\ge 0.90$ Groundedness Target), OpenTelemetry spans, and citation mapping. |
| [**`07`**](./docs/07_circuit_breakers_sla.md) | **Circuit Breakers & SLAs** | 6-key round-robin rotation, 3-state circuit breaker machine, and department cost routing. |

---

## 🖥️ Local Visual Specifications
For rich visual browser rendering with interactive dark-mode CSS styling, open the visual blueprints located in [`/visual_specs`](./visual_specs):
* `visual_specs/00_operational_flow.html`
* `visual_specs/01_cache_architecture.html`
* `visual_specs/02_matryoshka_rag_engine.html`
* `visual_specs/03_multimodal_rag.html`
* `visual_specs/04_enterprise_security.html`
* `visual_specs/05_ingestion_etl.html`
* `visual_specs/06_observability.html`
* `visual_specs/07_circuit_breakers_sla.html`
* `visual_specs/visual_architecture.html`

---

## ⚖️ Architectural Status & Intellectual Property Notice
A.X.I.O.M. is authored as an **Enterprise System Architecture Specification and Request for Comments (RFC)** for the C.O.R.E. ecosystem. It defines mathematical bounds, distributed state machines, and latency budgets prior to hardware provisioning and distributed infrastructure deployment.
