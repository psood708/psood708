<div align="center">

<img src="https://capsule-render.vercel.app/api?type=soft&color=0:0f172a,100:1e3a5f&height=190&text=Parth%20Sood&fontSize=54&fontColor=e2e8f0&fontAlignY=38&desc=I%20build%20memory%20for%20AI%20agents%20%E2%80%94%20and%20I%20measure%20it.&descSize=18&descAlignY=62" width="100%"/>

**AI / ML Engineer** · Pune, India · Open to remote

[Portfolio](http://parth-sood-portfolio-3gux.vercel.app/) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/parth-sood) &nbsp;·&nbsp; [Email](mailto:parthsood45@gmail.com) &nbsp;·&nbsp; [X](https://www.x.com/_welp_moriarty)

<br/>

<table>
<tr>
<td align="center" width="20%"><h2>55%</h2><sub>lower query latency<br/>over 10M+ clinical records</sub></td>
<td align="center" width="20%"><h2>38%</h2><sub>fewer false alarms on<br/>ISRO satellite telemetry</sub></td>
<td align="center" width="20%"><h2>98%</h2><sub>recall at 1M vectors,<br/>HNSW built from scratch</sub></td>
<td align="center" width="20%"><h2>2×</h2><sub>more high-value targets<br/>than a rule-based system</sub></td>
<td align="center" width="20%"><h2>10TB+</h2><sub>raw telemetry through<br/>air-gapped pipelines</sub></td>
</tr>
</table>

</div>

<br/>

> Most AI assistants forget you the moment the tab closes.
> I work on the layer underneath: **retrieval, memory and context**.
> I don't call a piece of work done until it has a number attached.

<br/>

## Evidence

#### Aspect Ratio — Data Science Analyst · 2025 → now

| What I built | What changed |
|---|---|
| RAG pipeline + NLP cohort system (PubMedBERT embeddings, metadata indexing, chunking) over 10M+ records | **55%** lower analyst query latency |
| Physician referral knowledge graph with hybrid retrieval (dense embeddings + graph traversal) | **2×** more high-value targets than rule-based; fewer hallucinations in LLM outputs |
| Unsupervised patient segmentation over 500K+ clinical notes (BioBERT + UMAP) | **12** prescribing clusters found; **20%** lower targeting spend |
| Led a team of 3 building the Patient Insights Engine on Databricks | **2×** faster onboarding across teams |

#### ISRO, Space Applications Centre — ML Research Intern · 2024

| What I built | What changed |
|---|---|
| PySpark streaming ingestion in an air-gapped, mission-critical environment | **10TB+** of raw satellite telemetry processed |
| Kalman-filter anomaly detection with calibrated confidence and tiered alerts | **38%** fewer false positives · **45%** faster Spark training |

#### MoMacMo — ML Engineer Intern · 2023 → 2024

| What I built | What changed |
|---|---|
| Seismic dissimilarity pipeline (DTW, cross-correlation, Bi-LSTM) on geophone waveforms | **40%** higher anomaly-detection accuracy |
| Moved a monolith to containerized AWS microservices for real-time scoring | Powered client demos behind a **35%** quarterly profitability increase |

<br/>

## Built in public

### [MemoryWeave](https://github.com/psood708/memory-weave): long-term memory for LLM agents

*The flagship. It remembers what matters and forgets the rest, inside a fixed token budget.*

```
  ingest ──▶ score ──▶ extract ──▶ rank ──▶ respond        5 LangGraph agents
                │                     │
     importance + decay        vector search ──▶ 1–2 hop graph traversal
     (forgetting curve)        Hebbian reinforcement on what gets recalled
                                      │
                              ≤ 2K-token context budget
```

- **Measured:** eval scripts score retrieval precision and token efficiency on 20 labeled test queries
- **Next proof:** LOCOMO long-context memory benchmark (running) · production MCP server (in progress)

### [HNSW Vector Search](https://github.com/psood708/HNSW_Vector_DB): a vector index built from scratch

**98% recall at 1M vectors** · **40% lower query latency** than baseline · parameters tuned by grid search (M=16, ef_construction=128) · no managed vector DB

### [Agent Readiness](https://github.com/psood708/agent-sites): scores how readable a website is to AI agents

**~2s per URL** across **1K+** real URLs · 8 async checks (llms.txt, JSON-LD, robots AI directives, OpenGraph…) · **100% CI pass rate**, zero failed deploys

<br/>

## Receipts pending

| Work | Status |
|---|---|
| MemoryWeave on LOCOMO | Benchmark running; results will be posted here |
| MemoryWeave MCP server | In progress |
| Agent eval harness: golden-dataset regression tests for agent pipelines | Planned |

<br/>

---

<div align="center">
<sub>B.Tech Computer Engineering, PDEU · CGPA 9.41 / 10 &nbsp;|&nbsp; Python · C++ · Go · SQL</sub>
</div>
