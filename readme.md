<div align="center">

<img src="./assets/header.svg" width="100%" alt="Parth Sood — I build memory for AI agents, and I measure it."/>

<a href="http://parth-sood-portfolio-3gux.vercel.app/"><img src="https://img.shields.io/badge/portfolio-%E2%86%97-38BDF8?style=flat-square&labelColor=0B1020"/></a>
<a href="https://www.linkedin.com/in/parth-sood"><img src="https://img.shields.io/badge/linkedin-%E2%86%97-A78BFA?style=flat-square&labelColor=0B1020"/></a>
<a href="mailto:parthsood45@gmail.com"><img src="https://img.shields.io/badge/email-parthsood45%40gmail.com-FB923C?style=flat-square&labelColor=0B1020"/></a>
<a href="https://www.x.com/_welp_moriarty"><img src="https://img.shields.io/badge/x-%E2%86%97-34D399?style=flat-square&labelColor=0B1020"/></a>

<br/><br/>

<img src="./assets/proof.svg" width="100%" alt="55% lower query latency (Aspect Ratio) · 38% fewer false alarms (ISRO) · 40% higher anomaly-detection accuracy (MoMacMo) · 2K-token budget, 5 agents (MemoryWeave) · 98% recall at 1M vectors (HNSW, Rust) · ~2s per-URL audit (Agent Readiness)"/>

</div>

<br/>

> Most AI assistants forget you the moment the tab closes.
> I work on the layer underneath: **retrieval, memory and context**.
> I don't call a piece of work done until it has a number attached.

<br/>

<img src="./assets/s1.svg" width="100%" alt="01 — Evidence"/>

#### 🟦 Aspect Ratio — Data Science Analyst · `2025 → now`

| What I built | What changed |
|---|---|
| RAG pipeline + NLP cohort system (PubMedBERT embeddings, metadata indexing, chunking) over 10M+ records | **55%** lower analyst query latency |
| Physician referral knowledge graph with hybrid retrieval (dense embeddings + graph traversal) | **2×** more high-value targets than rule-based; fewer hallucinations in LLM outputs |
| Unsupervised patient segmentation over 500K+ clinical notes (BioBERT + UMAP) | **12** prescribing clusters found; **20%** lower targeting spend |
| Led a team of 3 building the Patient Insights Engine on Databricks | **2×** faster onboarding across teams |

#### 🟧 ISRO, Space Applications Centre — ML Research Intern · `2024`

| What I built | What changed |
|---|---|
| PySpark streaming ingestion in an air-gapped, mission-critical environment | **10TB+** of raw satellite telemetry processed |
| Kalman-filter anomaly detection with calibrated confidence and tiered alerts | **38%** fewer false positives · **45%** faster Spark training |

#### 🟥 MoMacMo — ML Engineer Intern · `2023 → 2024`

| What I built | What changed |
|---|---|
| Seismic dissimilarity pipeline (DTW, cross-correlation, Bi-LSTM) on geophone waveforms | **40%** higher anomaly-detection accuracy |
| Moved a monolith to containerized AWS microservices for real-time scoring | Powered client demos behind a **35%** quarterly profitability increase |

<br/>

<img src="./assets/s2.svg" width="100%" alt="02 — Built in public"/>

### 🟪 [MemoryWeave](https://github.com/psood708/memory-weave): long-term memory for LLM agents

*The flagship. It remembers what matters and forgets the rest, inside a fixed token budget.*

<img src="./assets/memoryweave.svg" width="100%" alt="MemoryWeave pipeline: ingest → score → extract → rank → respond, with decay-based forgetting, vector-to-graph retrieval, and a 2,000-token context budget"/>

- **Measured:** eval scripts score retrieval precision and token efficiency on 20 labeled test queries
- **Next proof:** LOCOMO long-context memory benchmark (running) · production MCP server (in progress)

### 🟩 [HNSW Vector Search](https://github.com/psood708/HNSW_Vector_DB): a vector index built from scratch in Rust

**98% recall at 1M vectors** · **40% lower query latency** than baseline · parameters tuned by grid search (M=16, ef_construction=128) · no managed vector DB

### 🟨 [Agent Readiness](https://github.com/psood708/agent-sites): scores how readable a website is to AI agents

**~2s per URL** across **1K+** real URLs · 8 async checks (llms.txt, JSON-LD, robots AI directives, OpenGraph…) · **100% CI pass rate**, zero failed deploys

<br/>

<img src="./assets/s3.svg" width="100%" alt="03 — Receipts pending"/>

| Work | Status |
|---|---|
| MemoryWeave on LOCOMO | 🟡 Benchmark running; results will be posted here |
| MemoryWeave MCP server | 🟡 In progress |
| Agent eval harness: golden-dataset regression tests for agent pipelines | ⚪ Planned |

<br/>

<div align="center">
<a href="mailto:parthsood45@gmail.com"><img src="./assets/footer.svg" width="100%" alt="Building agents that remember? Let's talk."/></a>
</div>
