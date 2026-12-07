# A.X.I.O.M. — Module 06: Observability & RAG Triad Telemetry
## Groundedness Target ($\ge 0.90$) · OpenTelemetry Distributed Traces · Tiered Safe Failure Contracts · Verbatim Citations

> **Elevator Summary:** In production enterprise RAG systems, a confident hallucination is far more damaging than a declared knowledge gap. A.X.I.O.M. mitigates hallucinations through three interlocking mechanisms: the **RAG Triad** (continuous mathematical scoring of Context Relevance, Groundedness, and Answer Relevance), **Risk-Tiered Safe Failure Contracts** (trailing SSE verification warnings + cache-write blocking on the Standard Path; synchronous hard blocking on the Strict Legal/Finance Path), and the **Verbatim Citation Engine** (tagging every factual claim with `[Ref X]` pointing directly to exact PDF pages, audio timestamps, or video frames).

---

## 1. The RAG Triad Quality Framework

A.X.I.O.M. continuously computes three foundational quality metrics on every generation cycle:

### Metric 1: Context Relevance (Retrieval Precision)
* **Definition:** Evaluates the proportion of retrieved chunks that contain factual information relevant to answering the prompt.
$$\text{Context Relevance} = \frac{|\text{Relevant Chunks Retrieved}|}{|\text{Total Chunks Retrieved}|}$$
* **Design Target SLA:** Target $> 0.70$ | **Safe Failure Floor:** $< 0.40$
* **Failure Remediation:** If Context Relevance falls below $0.40$, vector search failed to retrieve authoritative context. The pipeline triggers Safe Failure Gate 2, bypassing the LLM to return a Knowledge Gap disclosure.

### Metric 2: Groundedness / Faithfulness (Hallucination Suppression)
* **Definition:** Verifies that assertions, numerical quantities, dates, and claims made in the generated answer are directly entailed by the retrieved context.
$$\text{Groundedness} = \frac{|\text{LLM Assertions Supported by Context}|}{|\text{Total LLM Assertions}|}$$
* **Design Target SLA:** **$\ge 0.90$ Target** (calibrated to tolerate benign paraphrasing without excessive false-positive rejections).
* **Risk-Tiered Remediation:**
  * **Standard Path (HR / Support / Engineering):** Streams tokens immediately (`<600ms` TTFT target), keeps the SSE connection open briefly for verification (`~200–400ms`), and emits a trailing verification event (`Verified · Grounded` vs. `Low Grounding Confidence — Verify Sources`). Failed answers (`< 0.90`) are **never written to Redis**.
  * **Strict Path (Legal / Finance):** Buffers the complete output without streaming, runs synchronous verification, and hard-blocks delivery if Groundedness $< 0.90$.

### Metric 3: Answer Relevance (Semantic Intent Alignment)
* **Definition:** Verifies that the generated response directly answers the user's inquiry rather than digressing into tangential topics.
$$\text{Answer Relevance} = \text{CosineSimilarity}(\mathbf{v}_{\text{query}}, \mathbf{v}_{\text{answer}}) \ge 0.85$$
* **Design Target SLA:** Target $\ge 0.85$.

---

## 2. OpenTelemetry Distributed Trace Topology (Illustrative Target Trace)

Every request is assigned a globally unique `Trace_ID` (e.g. `TRC_4f6eea4f`) propagated across the entire pipeline. The illustrative target trace below shows latency budgets, token consumption, and cost attribution:

```text
Trace_ID: 'TRC_4f6eea4f'  [Illustrative Target Trace — Standard Streaming Path]
  │
  ├── Span 1: gateway_jwt_auth       duration: 0.3ms
  ├── Span 2: input_guardrails        duration: 3.1ms
  ├── Span 3: redis_cache_lookup      duration: 12.4ms  → CACHE_MISS (PolicyEpoch v42)
  ├── Span 4: qdrant_prefilter        duration: 18.7ms
  ├── Span 5: modality_router         duration: 0.5ms   → TEXT
  ├── Span 6: matryoshka_embed        duration: 45.2ms
  ├── Span 7: rrf_hybrid_search       duration: 38.1ms
  ├── Span 8: cross_encoder_rerank    duration: 82.3ms
  ├── Span 9: gemini_flash_ttft       duration: 340.0ms (Streaming TTFT < 600ms target)
  ├── Span 10: output_guardrails      duration: 240.0ms (Post-stream SSE verification)
  ├── Span 11: citation_mapping       duration: 8.2ms
  └── Span 12: redis_cache_write      duration: 4.1ms   (Async Background — G >= 0.90)

Target TTFT: 540.6ms | RAG Triad: CR=0.92, G=0.96, AR=0.91 | Modeled Cost: $0.0014
```

---

## 3. Safe Failure Decision Boundaries

```text
[ Trigger 1: Context Starvation ]
  Context Relevance < 0.40 ──► Block LLM Call ──► Return: "A.X.I.O.M. has no verified documentation on this topic."

[ Trigger 2: Groundedness Violation ]
  Groundedness < 0.90 ──► Standard Path: emit trailing Low-Grounding warning + skip Redis cache write
                      ──► Strict Path (Legal/Finance): hard-block output + return Safe Failure notice

[ Trigger 3: Upstream Provider Fault ]
  HTTP 429 / 503 / Timeout ──► Circuit Breaker ──► Instant fallback to secondary tier (Never serve 500 error).
```

---

## 4. Verbatim Citation Mapping Engine

Enterprise users cannot rely on unreferenced summaries. A.X.I.O.M. tags every factual sentence with an immutable citation anchor `[Ref X]` mapping to exact physical artifacts:

```text
[Ref 1] ──► PDF Document: "Q2_Financial_Audit.pdf", Page 42, Paragraph 3
[Ref 2] ──► Audio Recording: "Executive_AllHands.wav", Timestamp: 14:32 - 14:55
[Ref 3] ──► Video Keyframe: "Turbine_Inspection.mp4", Frame #4520 (Timestamp: 02:30.6)
```
