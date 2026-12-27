<div align="center">

# Puneet Pathak

### AI Engineer · RAG Pipelines · Voice AI · On-Device Inference

*I build applied AI systems engineered for real-world constraints — noisy Hindi/Hinglish inputs, strict privacy boundaries, hallucination guardrails, and offline edge execution.*

<p>
  <a href="mailto:puneetpathak4707@gmail.com">
    <img src="https://img.shields.io/badge/Email-puneetpathak4707%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="#-featured-ai-systems">
    <img src="https://img.shields.io/badge/Featured_Systems-4_Projects-0F172A?style=for-the-badge&logo=github&logoColor=white" alt="Featured Systems" />
  </a>
  <a href="#-ai-engineering-focus">
    <img src="https://img.shields.io/badge/Focus-RAG_%7C_Guardrails_%7C_Edge_AI-0EA5E9?style=for-the-badge" alt="Focus" />
  </a>
</p>

</div>

> [!TIP]
> **Engineering Philosophy:** Models are only half the product. I focus on **deterministic schemas, multi-stage guardrails, measurable retrieval quality, and zero-leak privacy** so AI features hold up outside demos.

---

## 🧠 AI Engineering Focus

| Pillar | What I Build | Core Tools |
|---|---|---|
| **Multilingual & Voice RAG** | End-to-end speech-to-answer pipelines with semantic/metadata chunking, dense vector retrieval, and latency profiling | `FastAPI` · `Qdrant` · `FastEmbed` · `Sarvam AI` · `Groq` |
| **Guardrails & Evaluation** | Topic filters, safety checks, groundedness verification against retrieved chunks, and offline mock/eval harnesses | `Pydantic` · `Benchmark Suites` · `Schema Validation` |
| **On-Device & Privacy-First AI** | Zero-cloud local inference, local HNSW vector memory vaults, and strict PII-boundary enforcement | `LiteRT-LM` · `ObjectBox HNSW` · `ML Kit OCR` |
| **Applied LLM Products** | Full-stack AI workflows with structured extraction, intent routing, and human-in-the-loop confirmation | `Google Genkit` · `Next.js` · `TypeScript` · `Python` |

```mermaid
flowchart LR
    A["Noisy Real-World Input<br/>(Hindi Voice · Hinglish Chat · PDFs)"] --> B{"Pre-Inference Gate<br/>(Topic · Safety · Trigger Recall)"}
    B --> C["Retrieval & Extraction<br/>(Qdrant · ObjectBox HNSW · LiteRT-LM)"]
    C --> D["LLM Generation & Routing<br/>(Sarvam · Groq · Google Genkit)"]
    D --> E["Verification Layer<br/>(Groundedness · Strict Schema · Zero PII Leak)"]
```

---

## 🚀 Featured AI Systems

| System | Problem & Engineering Approach | Key Stack |
|---|---|---|
| [**IndicVoice RAG**](https://github.com/puneetpathak-arch/hacker-house) | Voice-first Hindi/Hinglish RAG pipeline with topic/safety pre-checks, Qdrant vector search, swappable Sarvam/Groq LLMs, and groundedness verification | `Python` `FastAPI` `Qdrant` `FastEmbed` `Sarvam AI` `Groq` |
| [**ScreenSense**](https://github.com/puneetpathak-arch/ScreenSense) | Offline-first Hinglish AI engine combining `LiteRT-LM` structured extraction and an `ObjectBox HNSW` local vector vault for cited Q&A (`0` PII leaks) | `LiteRT-LM` `ObjectBox HNSW` `On-Device AI` `Kotlin` |
| [**eCourtConnect**](https://github.com/puneetpathak-arch/Courtroom_acceleration_programs) | AI-assisted legal workflow platform with NLP case tagging, conflict-aware scheduling, automated summaries, and a legal-aid chatbot | `Google Genkit` `Next.js` `TypeScript` `Firebase` |
| [**MeshRoute**](https://github.com/puneetpathak-arch/meshconnect) | Offline-resilient emergency BLE mesh relay network with store-carry-forward routing and a real-time incident dispatch console | `Distributed Systems` `BLE Mesh` `Node.js` `Docker` |

<details>
<summary><b>🔍 Architecture & Verified Metrics (click to expand)</b></summary>

#### 1. IndicVoice RAG (`hacker-house`)
- **Pipeline:** `WebM Voice Input` → `Sarvam STT (saaras:v3)` → `Topic & Safety Filters` → `FastEmbed (paraphrase-multilingual-MiniLM-L12-v2)` → `Qdrant` → `Sarvam-2b / Groq Llama 3.3` → `Groundedness Check`
- **Highlights:** Supports fixed, semantic, and metadata chunking strategies (`ingestion/build_index.py`), per-stage latency benchmarking (`benchmarks/run_latency_suite.py`), and automatic offline mock fallback when API keys aren't set.

#### 2. ScreenSense (`ScreenSense`)
- **Pipeline:** Bilingual English/Hinglish & Devanagari/Latin OCR (`ML Kit v2` + `PdfBox`) → deterministic gate → `LiteRT-LM` on-device schema extraction → `ObjectBox HNSW` local vector memory vault → human-confirmed action chips.
- **Measured Results:** `100% (75/75)` gate recall · `50/50` JVM tests passing · `0` structured PII leaks · `0 B` cloud dependency in offline mode.

#### 3. eCourtConnect (`Courtroom_acceleration_programs`)
- **Capabilities:** Automated NLP issue/complexity tagging, AI case summaries with citation suggestions, conflict-aware hearing scheduling, and intent-detecting citizen chatbot built with `@genkit-ai/google-genai`.

#### 4. MeshRoute (`meshconnect`)
- **Capabilities:** Peer-to-peer BLE store-carry-forward packet relaying when cellular/internet infrastructure fails, opportunistic gateway sync, and live dispatch map console.

</details>

---

## 🛠️ Tech Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Qdrant-DC244C?style=flat-square" alt="Qdrant" />
  <img src="https://img.shields.io/badge/Google_Genkit-4285F4?style=flat-square&logo=google&logoColor=white" alt="Google Genkit" />
  <img src="https://img.shields.io/badge/LiteRT--LM-0EA5E9?style=flat-square" alt="LiteRT-LM" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase" />
</p>

---

<div align="center">

### 📫 Open to AI Engineering Roles & Technical Collaborations

**RAG Systems · LLM Evaluation & Guardrails · Voice AI · On-Device Inference**

Reach out at [**puneetpathak4707@gmail.com**](mailto:puneetpathak4707@gmail.com) or open an issue on any repository.

</div>
