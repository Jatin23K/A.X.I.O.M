# A.X.I.O.M. — Module 01: Multi-Tier Semantic Cache Architecture
## 2-Tier Multi-Modal In-Memory Acceleration & Cryptographic Isolation

> **Elevator Summary:** A.X.I.O.M. integrates a zero-redundancy, two-tier caching engine built on Redis Stack. Incoming queries undergo Input Guardrail sanitization followed by a Tier 0 SHA-256 exact string lookup ($<1\text{ms}$). If that misses, we slice a 128-dimensional Matryoshka vector from a single forward pass to execute Tier 1 cosine similarity search ($\ge 0.92$) in Redis RAM in $\sim 15\text{ms}$. For visual and acoustic media, we leverage pHash Hamming distance ($\le 4$) and CLIP/Chromaprint embeddings. On a cache hit, vector database search and LLM inference are completely bypassed, delivering a 99% reduction in latency and a 100% reduction in API token costs.

---

## 1. System Control Flow Architecture

```text
USER QUERY INPUT
   │
   ▼
[ 1. Input Guardrails (< 5ms) ] ──► (Fails Validation) ──► REJECT QUERY (HTTP 400/403)
   │
   ▼ (Passes Validation)
[ 2. Tier 0: Exact Match Lookup (< 1ms) ]
   │  Text: SHA-256 Hash  ·  Image: pHash  ·  Audio: Chromaprint
   │
   ├──► [ EXACT HIT ] ──────────────────────────────────────────┐
   │                                                           │
   ▼ (EXACT MISS)                                              │
[ 3. Generate Embedding Vector ONCE (< 5ms) ]                  │
   │  Matryoshka Model generates V_full = [1536 dims]          │
   │  Slice V_128 = V_full[:128]                               │
   │                                                           │
   ▼                                                           │
[ 4. Tier 1: Semantic Vector Cache Check (~15ms) ]              │
   │  Redis RAM Cosine Similarity Search (>= 0.92)             │
   │                                                           │
   ├──► [ SEMANTIC HIT ] ──────────────────────────────────────┼──► RETURN INSTANT ANSWER
   │                                                           │    (Bypasses RAG & LLM!)
   ▼ (SEMANTIC MISS)                                           │
[ 5. Execute Full RAG Pipeline (~2.5s) ]                       │
   │  Reuses V_full [1536 dims] in Qdrant (NO RE-EMBEDDING!)   │
   │  BM25 Sparse + HNSW Dense ──► RRF ──► Cross-Encoder      │
   │  LLM Generates Raw Response                               │
   │                                                           │
   ▼                                                           │
[ 6. Output Guardrails (Groundedness >= 0.90) ]                 │
   │  Validates grounding & source mapping before cache write  │
   │                                                           │
   ▼                                                           │
[ 7. Write Clean Answer to Redis Cache ]                       │
   │  Stores V_128 + Clean Answer + TTL (24h) in Redis RAM    │
   │                                                           │
   └───────────────────────────────────────────────────────────┘
```

---

## 2. Multi-Modal Cache Stores & Match Thresholds

A.X.I.O.M. partitions its in-memory cache into three dedicated namespaces to prevent cross-modality collision:

### 1. Text Cache Store (`cache:text`)
* **Tier 0 Exact String Match:** Normalized lowercase string hashed with SHA-256. Lookup executes in Redis RAM in $<0.2\text{ms}$.
* **Tier 1 Semantic Vector Match:** Matryoshka 128-dimensional vector slice evaluated using Cosine Similarity with a strict production threshold:
  $$\text{CosineSim}(\mathbf{u}, \mathbf{v}) = \frac{\mathbf{u} \cdot \mathbf{v}}{\|\mathbf{u}\| \|\mathbf{v}\|} \ge 0.92$$
* **Zero-Redundancy Vector Reuse:** A single forward pass generates the 1536d embedding. The first 128 dimensions are sliced for the Redis cache check. If a cache miss occurs, the already computed 1536d vector is passed directly to Qdrant without re-embedding.

### 2. Image Cache Store (`cache:image`)
* **Tier 0 Perceptual Hash (pHash):** Evaluates $8 \times 8$ discrete cosine transform (DCT) luminance gradients. Matches cropped, compressed, or resized variants of identical images using Hamming distance:
  $$\text{Hamming}(H_1, H_2) \le 4 \implies \text{Instant Hit (< 1ms)}$$
* **Tier 1 Visual CLIP Vector Match:** 512-dimensional CLIP visual embeddings evaluated via Cosine Similarity ($\ge 0.90$) to match identical objects photographed from slightly different perspectives in $\sim 20\text{ms}$.

### 3. Audio & Video Cache Store (`cache:multimodal`)
* **Audio Stream Cache:** Chromaprint acoustic waveform fingerprinting (Hamming $\le 2$, $<2\text{ms}$) combined with Whisper transcript Matryoshka embeddings.
* **Video Sequence Cache:** Temporal keyframe sequence perceptual hashes (1 frame/sec, mean Hamming distance $\le 3$, $<5\text{ms}$) combined with speech transcript vectors.

---

### Cryptographic Role-Scoped Cache Keys & `O(1)` `PolicyEpoch` Versioning

A critical vulnerability in enterprise RAG systems is **Cache-Layer Data Leakage**: if an executive asks a sensitive financial question and the answer is cached under `query_hash`, an unauthorized junior employee asking the same question could receive the cached privileged answer. A second vulnerability is **Stale-Permission / Stale-Document Serving**: even if Qdrant chunk metadata (`doc_version`) is updated, a Redis cache hit bypasses Qdrant entirely and would serve stale answers until the 24h TTL expires.

A.X.I.O.M. eliminates both via **Cryptographic Role-Scoped Key Derivation with `PolicyEpoch`**:

$$\text{CacheKey} = \text{Namespace} \parallel \text{SHA256} \Big( \text{TenantID} \parallel \text{DeptID} \parallel \text{ClearanceLevel} \parallel \text{PolicyEpoch} \parallel \text{NormalizedQuery} \Big)$$

```python
import hashlib

def generate_role_scoped_cache_key(
    tenant_id: str, dept_id: str, clearance: int, policy_epoch: int, query: str
) -> str:
    raw_payload = f"{tenant_id}:{dept_id}:{clearance}:v{policy_epoch}:{query.strip().lower()}"
    crypto_hash = hashlib.sha256(raw_payload.encode('utf-8')).hexdigest()
    return f"cache:text:{crypto_hash}"
```

* Even if two users across different departments or clearance tiers submit the exact same string query, their derived cache keys are completely orthogonal.
* Cross-tenant and cross-clearance cache leakage is **mathematically impossible**.
* **`O(1)` Instant Invalidation:** Whenever any document is updated/soft-deleted in Qdrant or RBAC permissions change for a tenant/department, the background worker runs one `<0.5ms` command (`INCR epoch:{tenant}:{dept}`). All prior cached keys immediately become cache misses without scanning Redis, and old entries expire naturally via TTL.

---

## 4. Cache Creation & Eviction Protocol

### Pre-Sanitized Write Pattern
Cache writes execute **strictly downstream** of Output Guardrails. If an LLM response fails the Groundedness check ($<0.90$), the response is **never written to Redis** (on the Standard Path it is flagged with a trailing Low-Grounding warning; on the Strict Legal/Finance Path it is blocked entirely). This invariant guarantees that any future Cache Hit is pre-verified ($\ge 0.90$ grounded) and safe to serve immediately.

### Redis Memory Configuration
```ini
# Production Redis Configuration
maxmemory 16gb
maxmemory-policy allkeys-lru
save "" # Disable RDB snapshots to eliminate disk I/O latency jitter
appendonly no # In-memory volatile cache does not require AOF persistence
```

* **Eviction Policy:** `allkeys-lru` automatically evicts least-recently-used keys when RAM pressure reaches 16GB.
* **Time-to-Live (TTL):** Every cache entry is stamped with a 24-hour expiration (`EXPIRE key 86400`).
* **Active `O(1)` Invalidation (`PolicyEpoch`) & Churn Trade-Off:** Instead of slow `O(N)` Redis `SCAN`/`UNLINK` sweeps, RBAC clearance changes and critical document purges increment the per-department `PolicyEpoch` counter (`INCR epoch:{tenant}:{dept}`), instantly versioning out stale entries in `<0.5ms`. For high-churn departments (e.g., Engineering CI/CD docs updated dozens of times per hour), epoch bumps are debounced on a 5-minute batch window (or paired with shorter TTLs) to prevent cache stampedes.
