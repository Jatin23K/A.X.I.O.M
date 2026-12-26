# A.X.I.O.M. — Module 03: Omnimodal RAG Engine
## ColPali Patch-Based Visual RAG · Dual-Path Audio RAG · 3-Stream Video RAG

> **Elevator Summary:** A.X.I.O.M. processes 4 distinct data modalities — Text, Image, Audio, and Video — each backed by a specialized ingestion strategy, vector schema, and retrieval algorithm. Text utilizes Matryoshka 2-vector hybrid search. Images bypass OCR entirely using ColPali Vision Transformer (ViT) spatial patch multi-vector matrices evaluated via MaxSim Late Interaction — completely eliminating the need for a Cross-Encoder reranker. Audio employs a Dual-Path pipeline combining WhisperX speech transcription with CLAP acoustic waveform fingerprinting. Video applies a 3-Stream synchronized temporal pipeline. All 4 modalities are indexed in a unified Qdrant cluster using Named Vector Fields.

---

## 1. Modality Routing Architecture

```text
INPUT QUERY
  │
  ▼
[ Modality Router ]
  │
  ├──► TEXT QUERY ──────────► Matryoshka Embedding → BM25+HNSW RRF → Cross-Encoder → LLM
  ├──► IMAGE QUERY ─────────► ColPali Query Token Embeddings (PaliGemma-3B) → ColPali MaxSim → VLM
  ├──► AUDIO QUERY (Text) ──► WhisperX Embed → V_speech + V_acoustic → LLM
  ├──► AUDIO QUERY (Sound) ──► CLAP Embed → V_acoustic search → LLM
  └──► VIDEO QUERY ──────────► CLIP+WhisperX+CLAP → 3-Stream RRF → VLM
```

---

## 2. Image RAG — ColPali Patch-Based Multi-Vector Retrieval

Traditional OCR-based document RAG degrades severely on PDFs containing complex tables, infographics, multi-column layouts, and scientific diagrams. A.X.I.O.M. completely eliminates OCR in favor of **ColPali Visual Retrieval**:

### Building Phase (Zero-OCR Ingestion)
1. **Rasterization:** Every PDF page is rendered as a clean $1024 \times 1024$ RGB image tensor.
2. **ViT Patch Extraction:** A Vision Transformer (PaliGemma-3B / SigLIP backbone) divides each page into a $32 \times 32$ grid, producing $1,024$ distinct spatial patch embeddings per page.
3. **Multi-Vector Storage:** Instead of collapsing a page into a single averaged vector, the page is stored in Qdrant as a multi-vector matrix of $1,024$ vectors, preserving precise spatial coordinates.

### Retrieval Phase (MaxSim Late Interaction)
When a text query $Q$ arrives, it is tokenized into $N$ query token vectors $\{q_1, q_2, \dots, q_N\}$. Retrieval computes the **MaxSim Late Interaction operator** across every page $D$ with patch vectors $\{p_1, p_2, \dots, p_M\}$:

$$\text{Score}(Q, D) = \sum_{i=1}^{N} \max_{j=1}^{M} \left( \mathbf{q}_i \cdot \mathbf{p}_j^T \right)$$

* **Why No Reranker is Needed:** MaxSim evaluates token-to-patch fine-grained cross-attention natively in a single vector operation. Adding a secondary Cross-Encoder reranker would duplicate computational overhead and introduce 1.5–2.0 seconds of unnecessary latency.
* **Why No Text Normalization:** Text preprocessing (stopword removal, stemming) operates on strings. ColPali operates directly on raw pixel tensors, meaning visual elements (bold headers, table borders, colored chart bars) are intrinsically preserved.

---

## 3. Audio RAG — Dual-Path Ingestion Pipeline

Audio files contain two independent streams of information: **semantic speech** (what was spoken) and **acoustic events** (background alarms, mechanical vibrations, ambient tone). A.X.I.O.M. implements a Dual-Path pipeline:

```text
RAW AUDIO FILE (.wav / .mp3)
  │
  ├──► PATH A: SEMANTIC (SPEECH)
  │    • WhisperX STT → Word-level timestamped transcript
  │    • Text Embedding → V_speech vector
  │    • VAD Silence Chunking: 10s - 45s windows
  │
  └──► PATH B: ACOUSTIC (SOUND)
       • CLAP Mel-Spectrogram → V_acoustic 512d vector
       • Chromaprint acoustic fingerprint (Tier 0 Cache)
       • 10s sliding window chunks
```

### Unified Qdrant Multi-Vector Payload
```json
{
  "audio_id": "AUD_1042",
  "start_time": "02:15",
  "end_time": "02:45",
  "transcript": "Replace valve 4 immediately, pressure exceeding 400 PSI",
  "vectors": {
    "speech_vec": [0.88, 0.05, -0.12, "..."],
    "acoustic_vec": [0.12, -0.44, 0.91, "..."]
  }
}
```

* **Voice Activity Detection (VAD) Chunking:** Audio is chunked dynamically based on speech pauses ($>0.5\text{s}$) with a 2-second overlap, bounded between 10s minimum and 45s maximum, ensuring words are never truncated mid-syllable.

---

## 4. Video RAG — 3-Stream Synchronized Temporal Pipeline

Video represents the most computationally demanding modality. A.X.I.O.M. splits incoming video into three synchronized parallel streams:

1. **Stream 1 (Visual Keyframes):** PySceneDetect extracts keyframe images on scene transitions (adaptive content-aware thresholding, bounded at 1 frame per scene). Keyframes are embedded via ColPali / CLIP.
2. **Stream 2 (Spoken Transcript):** WhisperX extracts word-level timestamped transcripts, embedded via Matryoshka.
3. **Stream 3 (Acoustic Track):** CLAP extracts ambient sound fingerprints and non-verbal acoustic vectors.

### Temporal Synchronization & Playback Anchoring
All three vector streams share a synchronized temporal coordinate: `{"video_id": "VID_902", "timestamp_start_ms": 142000, "timestamp_end_ms": 165000}`. When a query matches, the user response includes an exact deep-link timestamp (`https://player.core.internal/watch?v=VID_902&t=142s`), allowing instant playback at the exact second the answer occurs.

---

## 5. Vector Storage Sizing & Quantization Strategy (RAM vs. Disk Trade-Off)

Because vector indexes live in expensive RAM while raw media and unrounded vectors live on cheap SSD storage, A.X.I.O.M. applies a **two-stage quantization pattern** (compressed index in RAM for fast candidate lookup → full-precision `float32` vectors loaded from SSD only to rescore the top ~50 candidates):

### ColPali RAM Budget Math (Multi-Vector Bottleneck)
Unlike text/audio/video (which emit a handful of vectors per chunk), ColPali emits **1,024 patch vectors (`128d`) per single PDF page**:
* **Raw `float32` (4 bytes/dim):** $1,024 \times 128 \times 4\text{ bytes} = \mathbf{512\text{ KB/page}}$ → **`~51.2 GB` raw RAM for 100,000 pages** (before HNSW graph overhead).
* **Int8 Scalar Quantization (4× smaller):** $\mathbf{128\text{ KB/page}}$ → **`~12.8 GB` for 100,000 pages**.
* **1-Bit Binary Quantization (32× smaller, Qdrant native):** $\mathbf{16\text{ KB/page}}$ → **`~1.6 GB` RAM for 100,000 pages**. First-pass MaxSim search scans the `1.6 GB` binary index in RAM to retrieve the top ~50 candidate pages, then loads full `float32` patch vectors from SSD solely for those 50 pages to rescore down to the exact top 3–5 pages.

### Audio & Video Quantization (Sparse Named Vectors)
* **Audio (`speech_vec` + `acoustic_vec`):** ~2 vectors per 30s VAD clip (`~50 KB` per 10-min call; `~3 GB` raw for 10,000 hours). Compressed **4×** via **Int8 Scalar Quantization** in RAM (`< 1 GB`), with full-precision SSD rescoring and RRF rank fusion across the two separate named vectors.
* **Video (`visual_vec` + `speech_vec` + `acoustic_vec`):** PySceneDetect extracts sparse scene-change keyframes (not raw 30 FPS), emitting ~4–8 vectors/minute (`~170 KB` per 10-min video; `~1 GB` raw for 1,000 hours). Compressed **4×** via **Int8 Scalar Quantization** (`~250 MB` RAM) with RRF fusion across the three separate named vectors.
