<div align="center">

# Hi, I'm Royce

**ML × bioinformatics engineer** — production AI for mRNA design and cfDNA cancer detection.

<p>
  <a href="mailto:roycelam@umich.edu"><img src="https://img.shields.io/badge/Email-roycelam@umich.edu-blue?style=flat-square" alt="Email"/></a>
  <a href="https://orcid.org/0009-0008-9113-769X"><img src="https://img.shields.io/badge/ORCID-A6CE39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID"/></a>
  <a href="https://github.com/rollroyces"><img src="https://img.shields.io/badge/GitHub-rollroyces-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"/></a>
  <a href="https://rollroyces.github.io"><img src="https://img.shields.io/website?style=flat-square&url=https%3A%2F%2Frollroyces.github.io&label=Website&logo=githubpages&logoColor=white" alt="Personal site"/></a>
  <img src="https://img.shields.io/badge/HKT-UTC+8-2ea44f?style=flat-square" alt="Time zone"/>
  <img src="https://img.shields.io/badge/Open_to-Remote_%2F_Relocation-success?style=flat-square" alt="Open to"/>
</p>
<p>
  <img src="https://img.shields.io/github/stars/rollroyces?style=flat-square&logo=github&label=Stars" alt="Total stars"/>
  <img src="https://img.shields.io/github/followers/rollroyces?style=flat-square&logo=github&label=Followers" alt="Followers"/>
</p>
</div>

---

## About

I'm Royce — an ML engineer working at the intersection of **biology and AI**. I ship end-to-end systems: codon-optimized mRNA design, cfDNA fragmentomics pipelines for ultra-early cancer detection, and production AI tooling (LLM backends, OCR, NL→SQL) that runs at scale.

- 🎓 **M.S. Applied Data Science**, University of Michigan · **MSc in Genomics and Bioinformatics**, CUHK (2026–)
- 🧬 Day-job focus: **mRNA design × AI** (codon, UTR, structure, neoantigen, LNP) and **cfDNA fragmentomics + methylation** (0.001% VAF detection, multi-cancer)
- 🛠️ Also ship applied AI systems — production document AI (FastAPI, 23 LLM backends), NL→SQL transpilers, agentic workflows
- 🌏 Hong Kong (HKT, UTC+8) · **open to remote and relocation worldwide**

## Open to roles

- **ML Engineer** — applied AI / LLM systems
- **Bioinformatics / Computational Biology Engineer** — mRNA design, liquid biopsy, foundation models for biology
- **Research Engineer** — ML-for-biology, scRNA-seq, foundation models
- Part-time / consulting on cfDNA, mRNA tooling, formal methods

## Featured work

| Project | What it does | Why it matters |
| --- | --- | --- |
| [**deepcatch**](https://github.com/rollroyces/deepcatch) | Open-data benchmark for **multi-cancer early detection from cfDNA** — mutation panels plus a tumor-naive fragmentomics channel, scored on five public plasma cohorts. | Cross-study AUC **0.9684** on 627 samples; MIT, archived at [10.5281/zenodo.24788275](https://doi.org/10.5281/zenodo.24788275). |
| [**mrnavax**](https://github.com/rollroyces/mrnavax) | Stdlib-only Python toolkit for the AI layers of **mRNA cancer therapy** — codon optimization, neoantigen screening, TrialGPT-style trial matching, LNP composition. Published on PyPI (v0.34.6) · 387 tests · 12 model adapters. | Bridges foundation models with therapeutic mRNA workflows. |
| [**py-idp**](https://github.com/rollroyces/py-idp) | Production AI document processing: **23 LLM backends**, self-hosted OCR, HITL review, Pydantic schemas, FastAPI. | Real-world applied AI — 92% coverage, fuzzers, public `idp.console`, AGPL-3.0. |
| [**deepcatch-methylation**](https://github.com/rollroyces/deepcatch-methylation) | CpG methylation-based cfDNA cancer detection — FinaleMe validation pipeline. | Companion to deepcatch, focused on the methylation channel. |
| [**speaksql**](https://github.com/rollroyces/speaksql) | NL→SQL transpiler across **9 dialects** (Postgres, MySQL, Snowflake, BigQuery, SQL Server, Databricks, DuckDB, SQLite, SAP HANA). | Engineering-heavy language tooling — write once, query anywhere. |
| [**ns-blowup**](https://github.com/rollroyces/ns-blowup) | Lean 4 + Mathlib4 formalization toward Navier–Stokes regularity. | Differentiator: formal-methods chops you don't usually see on ML eng resumes. |

> See [**all 63 public repos →**](https://github.com/rollroyces?tab=repositories) for the full catalogue (cfDNA pipelines, quant signals, NL→SQL, formal math, LLM tooling).

## Selected work

**Bioinformatics & computational biology**
- [**cfdna-fragmentomics-pipeline**](https://github.com/rollroyces/cfdna-fragmentomics-pipeline) — Tumor-naive cfDNA features (FSD, 4-mer motifs, DELFI/WPS, GC-correction); Cancer-vs-Healthy on FinaleDB.
- [**cancer-screening**](https://github.com/rollroyces/cancer-screening) — ML / DL / RL for 0.001% VAF ctDNA detection.
- [**CMC**](https://github.com/rollroyces/CMC) — MICCAI 2024, robust semi-supervised multimodal medical image segmentation.

**Applied AI & production systems**
- [**nl2pbip**](https://github.com/rollroyces/nl2pbip) — NL → Power BI report generator (v1.0.0, agentic self-reflection, Fabric integration).
- [**scrapex**](https://github.com/rollroyces/scrapex) — AI-friendly web scraper (URL + schema → clean markdown/JSON).
- [**employee-voice-analytics**](https://github.com/rollroyces/employee-voice-analytics) — HR NLP toolkit (sentiment, emotion, theme, attrition risk).

**Quantitative**
- [**vcp-signals**](https://github.com/rollroyces/vcp-signals) · [**AI-Trader**](https://github.com/rollroyces/AI-Trader) · [**vmaa**](https://github.com/rollroyces/vmaa) — VCP patterns, mean-reversion, agent-native execution.

## Stack

**Production / ML**: Python · PyTorch · JAX · FastAPI · Pydantic · Hugging Face · Docker · GitHub Actions

**Bioinformatics**: scGPT · codon optimization · fragmentomics · methylation calling · LNP chemistry · single-cell pipelines

**Data**: pandas · scikit-learn · Jupyter · R

**Formal / tooling**: Lean 4 + Mathlib4 · LaTeX (Tectonic) · Bash · macOS

## Writing

Long-form posts on ML for biology, applied AI tooling, and formal methods — drafts and source in **[rollroyces/blog](https://github.com/rollroyces/blog)**.

| Post | Lane |
| --- | --- |
| [Multi-modal cfDNA fragmentomics for ultra-early cancer detection](https://github.com/rollroyces/blog/blob/main/posts/01-deepcatch-multi-modal-cfdna-fragmentomics.md) | Bioinformatics |
| [9 SQL dialects from one grammar](https://github.com/rollroyces/blog/blob/main/posts/02-speaksql-9-sql-dialects-one-grammar.md) | Applied AI / NL→SQL |
| [100 theorems toward Navier–Stokes regularity in Lean 4](https://github.com/rollroyces/blog/blob/main/posts/03-ns-blowup-100-lemmas-navier-stokes-lean-4.md) | Formal methods |
| [Production document AI: 23 LLM backends and a per-field eval harness](https://github.com/rollroyces/blog/blob/main/posts/04-py-idp-production-document-ai.md) | Applied AI |
| [Agentic Power BI generation: prompt → .pbip workspace](https://github.com/rollroyces/blog/blob/main/posts/05-nl2pbip-agentic-power-bi-generation.md) | Applied AI / BI |
| [Eleven tools and twelve model adapters for mRNA-therapy AI](https://github.com/rollroyces/blog/blob/main/posts/06-mrnavax-mrna-cancer-therapy-toolkit.md) | Bioinformatics / foundation models |
| [Turning exit interviews into attrition signals](https://github.com/rollroyces/blog/blob/main/posts/07-employee-voice-analytics-hr-nlp.md) | NLP / HR analytics |

## By the numbers

| | |
| --- | --- |
| 🦈 Achievements | Pull Shark · Quickdraw · Starstruck · Pair Extraordinaire |
| 🎓 Education | M.S. Applied Data Science — U-Michigan · MSc in Genomics and Bioinformatics — CUHK (2026–) |
| 📦 Public repos | [**63**](https://github.com/rollroyces?tab=repositories) · AGPL-3.0-or-later on the bigger ones |
| 🌍 Region | Hong Kong (HKT, UTC+8) · **open to remote and relocation worldwide** |
| 🏅 Open source | Production-grade code, fuzz-tested, semantic-versioned releases |

<p align="center">
  <a href="https://github.com/rollroyces"><img src="assets/stats.svg" alt="GitHub stats — stars, commits, followers, repos" width="480"/></a>
  &nbsp;
  <a href="https://github.com/rollroyces?tab=repositories"><img src="assets/langs.svg" alt="Top languages by repository count" width="330"/></a>
</p>

## Selected figures

<p align="center">
  <a href="https://github.com/rollroyces/deepcatch/blob/main/docs/figures/paper_crossstudy.png"><img src="https://raw.githubusercontent.com/rollroyces/deepcatch/main/docs/figures/paper_crossstudy.png" alt="deepcatch cross-study figure: pooled out-of-fold AUC per seed, pooled sensitivity at three fixed specificity levels, and per-cancer sensitivity at the same levels" width="900"/></a>
</p>
<p align="center"><em>deepcatch — the preprint's cross-study figure: (a) pooled out-of-fold AUC per seed, (b) pooled sensitivity at three fixed specificity levels, (c) the same for the five largest cancers (<a href="https://github.com/rollroyces/deepcatch/blob/main/docs/figures/paper_crossstudy.png">figure</a> · <a href="https://doi.org/10.5281/zenodo.24788275">DOI</a> · <a href="https://github.com/rollroyces/deepcatch">repo</a>)</em></p>

<p align="center">
  <a href="https://github.com/rollroyces/deepcatch/blob/main/docs/figures/fig1_pooled_roc.png"><img src="https://raw.githubusercontent.com/rollroyces/deepcatch/main/docs/figures/fig1_pooled_roc.png" alt="deepcatch pooled ROC curve across cancer types" width="900"/></a>
</p>
<p align="center"><em>deepcatch — pooled ROC across cancer types (<a href="https://github.com/rollroyces/deepcatch/blob/main/docs/figures/fig1_pooled_roc.png">fig1</a> · <a href="https://github.com/rollroyces/deepcatch">repo</a>)</em></p>

<p align="center">
  <a href="https://github.com/rollroyces/deepcatch/blob/main/results/real_tcga_performance.png"><img src="https://raw.githubusercontent.com/rollroyces/deepcatch/main/results/real_tcga_performance.png" alt="deepcatch detection AUC against ctDNA tumour fraction: the mutation panel's LLR, the variant caller, and the called-variant count on its own" width="450"/></a>
  &nbsp;&nbsp;
  <a href="https://github.com/rollroyces/mrnavax/blob/main/docs/assets/pipeline.svg"><img src="https://raw.githubusercontent.com/rollroyces/mrnavax/main/docs/assets/pipeline.svg" alt="mrnavax pipeline: codon → variant → neoantigen → trial → LNP → manufactured mRNA vaccine" width="450"/></a>
</p>
<p align="center"><em>deepcatch — the mutation panel against ctDNA tumour fraction (<a href="https://github.com/rollroyces/deepcatch/blob/main/results/real_tcga_performance.png">figure</a>) &nbsp;·&nbsp; mrnavax — codon → variant → neoantigen → trial → LNP → manufactured mRNA (<a href="https://github.com/rollroyces/mrnavax/blob/main/docs/assets/pipeline.svg">SVG source</a>)</em></p>

<p align="center">
  <a href="https://github.com/rollroyces/py-idp/blob/main/docs/assets/demo-hitl.svg"><img src="https://raw.githubusercontent.com/rollroyces/py-idp/main/docs/assets/demo-hitl.svg" alt="py-idp HITL review mockup: receipt queue + extracted fields panel" width="450"/></a>
  &nbsp;&nbsp;
  <a href="https://github.com/rollroyces/speaksql/blob/main/docs/join_graph_example/join_graph.svg"><img src="https://raw.githubusercontent.com/rollroyces/speaksql/main/docs/join_graph_example/join_graph.svg" alt="speakSQL auto-discovered join graph across 6 tables" width="450"/></a>
</p>
<p align="center"><em>py-idp HITL review (<a href="https://github.com/rollroyces/py-idp/blob/main/docs/assets/demo-hitl.svg">SVG</a>) &nbsp;·&nbsp; speakSQL auto-discovered join graph (<a href="https://github.com/rollroyces/speaksql/blob/main/docs/join_graph_example/join_graph.svg">SVG</a>)</em></p>

---

## Beyond work

Formal-methods hobbyist: Lean 4 + Mathlib4 — formal progress on Navier–Stokes regularity and Erdős #125 (sumset density). Copyleft by conviction — bigger repos ship under AGPL-3.0-or-later.

## Get in touch

- 📧 **roycelam@umich.edu**
- 🆔 **ORCID**: [0009-0008-9113-769X](https://orcid.org/0009-0008-9113-769X)
- 💬 **GitHub Issues** on any of the repos above — fastest way to start a thread
- 🌐 Open to remote worldwide · HK-based (UTC+8)

---

<sub>Last polished 2026-10. Edit history on the [commits page](https://github.com/rollroyces/rollroyces/commits/main).</sub>