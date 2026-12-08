<div align="center">

# Hi, I'm Royce

**ML × bioinformatics engineer** — production AI for mRNA design and cfDNA cancer detection.

<p>
  <a href="https://rollroyces.github.io/blog/"><img src="https://img.shields.io/badge/Writing-rollroyces.github.io%2Fblog-22d3ee?style=flat-square&logo=ghost&logoColor=white" alt="Writing"/></a>
  <a href="https://rollroyces.github.io/blog/feed.xml"><img src="https://img.shields.io/badge/RSS-Subscribe-34d399?style=flat-square&logo=rss&logoColor=white" alt="RSS feed"/></a>
  <a href="https://orcid.org/0009-0008-9113-769X"><img src="https://img.shields.io/badge/ORCID-A6CE39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID"/></a>
  <a href="https://github.com/sponsors/rollroyces"><img src="https://img.shields.io/badge/Sponsor-34d399?style=flat-square&logo=github-sponsors&logoColor=white" alt="Sponsor"/></a>
  <a href="mailto:roycelam@umich.edu"><img src="https://img.shields.io/badge/Email-roycelam@umich.edu-blue?style=flat-square" alt="Email"/></a>
</p>
<p>
  <img src="https://img.shields.io/github/stars/rollroyces?style=flat-square&logo=github&label=Stars" alt="Total stars"/>
  <img src="https://img.shields.io/github/followers/rollroyces?style=flat-square&logo=github&label=Followers" alt="Followers"/>
  <img src="https://img.shields.io/github/repos/rollroyces?per_page=1&style=flat-square&logo=github&label=Repos" alt="Public repos"/>
</p>
</div>

---

## What I work on

Two research lanes and one engineering lane, all in the open:

| | |
| --- | --- |
| 🧬 **cfDNA cancer detection** | Fragmentomics + methylation + mutation panels for multi-cancer early detection. Open-data benchmark, real plasma cohorts, no clinical claims. |
| 🧪 **mRNA therapeutics × AI** | Codon optimization, UTR and secondary structure, neoantigen screening, LNP composition — a usable Python layer over the mRNA-therapy literature. |
| 🛠️ **Production AI tooling** | Document AI (23 LLM backends, self-hosted OCR, HITL review), NL→SQL transpilers across 9 dialects, agentic workflows. |

## Featured work

| Project | What it does | Why it matters |
| --- | --- | --- |
| [**deepcatch**](https://github.com/rollroyces/deepcatch) | Open-data benchmark for **multi-cancer early detection from cfDNA** — mutation panels plus a tumor-naive fragmentomics channel, scored on five public plasma cohorts. | Cross-study AUC **0.9684** on 627 samples; MIT, archived at [10.5281/zenodo.24788275](https://doi.org/10.5281/zenodo.24788275). Research use only — not clinically validated. |
| [**py-idp**](https://github.com/rollroyces/py-idp) | Production AI document processing: **23 LLM backends**, self-hosted OCR, HITL review, Pydantic schemas, FastAPI. | Real-world applied AI — 92% coverage, fuzzers, public `idp.console`, AGPL-3.0. |
| [**mrnavax**](https://github.com/rollroyces/mrnavax) | Stdlib-only Python toolkit for the AI layers of **mRNA cancer therapy** — codon optimization, neoantigen screening, TrialGPT-style trial matching, LNP composition. | Published on PyPI (v0.34.6) · 387 tests · 12 model adapters. |
| [**speaksql**](https://github.com/rollroyces/speaksql) | NL→SQL transpiler across **9 dialects** (Postgres, MySQL, Snowflake, BigQuery, SQL Server, Databricks, DuckDB, SQLite, SAP HANA). | Engineering-heavy language tooling — write once, query anywhere. |
| [**ns-blowup**](https://github.com/rollroyces/ns-blowup) | Lean 4 + Mathlib4 formalization toward Navier–Stokes regularity. | Differentiator: formal-methods chops you don't usually see on ML eng resumes. |
| [**deepcatch-methylation**](https://github.com/rollroyces/deepcatch-methylation) | CpG methylation-based cfDNA cancer detection — FinaleMe validation pipeline. | Companion to deepcatch, focused on the methylation channel. |

> See [**all 63 public repos →**](https://github.com/rollroyces?tab=repositories) for the full catalogue (cfDNA pipelines, quant signals, NL→SQL, formal math, LLM tooling).

## Writing

Long-form posts on ML for biology, applied AI tooling, and formal methods — published at **[rollroyces.github.io/blog](https://rollroyces.github.io/blog/)** and [subscribable via RSS](https://rollroyces.github.io/blog/feed.xml).

| Post | Lane |
| --- | --- |
| [Multi-modal cfDNA fragmentomics for ultra-early cancer detection](https://rollroyces.github.io/blog/deepcatch-multi-modal-cfdna-fragmentomics/) | Bioinformatics |
| [9 SQL dialects from one grammar](https://rollroyces.github.io/blog/speaksql-9-sql-dialects-one-grammar/) | Applied AI / NL→SQL |
| [100 theorems toward Navier–Stokes regularity in Lean 4](https://rollroyces.github.io/blog/ns-blowup-100-lemmas-navier-stokes-lean-4/) | Formal methods |
| [Production document AI: 23 LLM backends and a per-field eval harness](https://rollroyces.github.io/blog/py-idp-production-document-ai/) | Applied AI |
| [Agentic Power BI generation: prompt → .pbip workspace](https://rollroyces.github.io/blog/nl2pbip-agentic-power-bi-generation/) | Applied AI / BI |
| [Eleven tools and twelve model adapters for mRNA-therapy AI](https://rollroyces.github.io/blog/mrnavax-mrna-cancer-therapy-toolkit/) | Bioinformatics / foundation models |
| [Turning exit interviews into attrition signals](https://rollroyces.github.io/blog/employee-voice-analytics-hr-nlp/) | NLP / HR analytics |

Source of truth and drafts live in **[rollroyces/blog](https://github.com/rollroyces/blog)**.

## Contributing upstream

I don't only ship on my own repos — I contribute to other people's. **127 pull requests across 21 upstream projects: 44 merged, 24 still open.**

| Upstream project | PRs | Merged | Open |
| --- | --- | --- | --- |
| [**deeplethe/utopia**](https://github.com/deeplethe/utopia) | 54 | 29 | — |
| [**OpenBMB/PilotDeck**](https://github.com/OpenBMB/PilotDeck/pull/598) | 15 | 2 | 10 |
| [**tt-a1i/archify**](https://github.com/tt-a1i/archify/pull/960) | 14 | 4 | 1 |
| [**storytold/soundcraft**](https://github.com/storytold/soundcraft/pull/961) | 7 | 3 | 2 |
| [**storytold/filmcraft**](https://github.com/storytold/filmcraft/pull/2977) | 5 | 1 | 3 |
| [**biopython/biopython**](https://github.com/biopython/biopython) | 3 | — | — |
| [**pandas-dev/pandas**](https://github.com/pandas-dev/pandas) | 2 | — | — |
| [**morluto/rea**](https://github.com/morluto/rea) | 6 | 1 | — |
| [**storytold/lightcraft**](https://github.com/storytold/lightcraft) | 2 | 1 | — |
| [**farion1231/cc-switch**](https://github.com/farion1231/cc-switch) | 2 | 1 | — |
| [**HKUDS/AI-Trader**](https://github.com/HKUDS/AI-Trader/pull/286) | 2 | — | 2 |
| [**KuekHaoYang/KVideo**](https://github.com/KuekHaoYang/KVideo/pull/255) | 2 | — | 2 |
| [**med-air/CMC**](https://github.com/med-air/CMC/pull/29) | 1 | 1 | — |
| [**google/artemis**](https://github.com/google/artemis/pull/81) | 1 | — | 1 |
| [**deeplethe/ontology2sql**](https://github.com/deeplethe/ontology2sql/pull/1) | 1 | — | 1 |
| [**storytold/photocraft**](https://github.com/storytold/photocraft/pull/5070) | 2 | — | 1 |
| [**storytold/vectorcraft**](https://github.com/storytold/vectorcraft/pull/1093) | 4 | 1 | 1 |
| [**Droid-Deck/DroidDeck**](https://github.com/Droid-Deck/DroidDeck) | 1 | — | — |
| [**TencentCloud/CubeSandbox**](https://github.com/TencentCloud/CubeSandbox) | 1 | — | — |
| [**future-agi/future-agi**](https://github.com/future-agi/future-agi) | 1 | — | — |
| [**storytold/pdfcraft**](https://github.com/storytold/pdfcraft) | 1 | — | — |

Recent merged work: **[`med-air/CMC#29`](https://github.com/med-air/CMC/pull/29)** (reconnect CSC/CAC gradients, stabilise training) · **[`deeplethe/utopia#1455`](https://github.com/deeplethe/utopia/pull/1455)**, **[`#1397`](https://github.com/deeplethe/utopia/pull/1397)** (source-precision, sync budget) · **[`OpenBMB/PilotDeck#589`](https://github.com/OpenBMB/PilotDeck/pull/589)**, **[`#76`](https://github.com/OpenBMB/PilotDeck/pull/76)** · **[`tt-a1i/archify#403`](https://github.com/tt-a1i/archify/pull/403)**, **[`#606`](https://github.com/tt-a1i/archify/pull/606)**, **[`#607`](https://github.com/tt-a1i/archify/pull/607)**, **[`#608`](https://github.com/tt-a1i/archify/pull/608)** · **[`storytold/soundcraft#181`](https://github.com/storytold/soundcraft/pull/181)**, **[`#495`](https://github.com/storytold/soundcraft/pull/495)**, **[`#960`](https://github.com/storytold/soundcraft/pull/960)** · **[`storytold/filmcraft#2974`](https://github.com/storytold/filmcraft/pull/2974)** · **[`storytold/vectorcraft#1320`](https://github.com/storytold/vectorcraft/pull/1320)** · **[`storytold/lightcraft#1182`](https://github.com/storytold/lightcraft/pull/1182)** · **[`farion1231/cc-switch#7780`](https://github.com/farion1231/cc-switch/pull/7780)** · **[`morluto/rea#2686`](https://github.com/morluto/rea/pull/2686)**.

## More of the work

**Bioinformatics & computational biology**
- [**cfdna-fragmentomics-pipeline**](https://github.com/rollroyces/cfdna-fragmentomics-pipeline) — Tumor-naive cfDNA features (FSD, 4-mer motifs, DELFI/WPS, GC-correction); Cancer-vs-Healthy on FinaleDB.
- [**relapse-competence**](https://github.com/rollroyces/relapse-competence) — Longitudinal cfDNA modelling for the relapse-competent state.
- [**alphagenome-scn1a-pipeline**](https://github.com/rollroyces/alphagenome-scn1a-pipeline) — AlphaGenome work: rare-disease non-coding variant scoring.
- [**mrnavax-rare**](https://github.com/rollroyces/mrnavax-rare) — mRNA therapeutics design for rare Mendelian diseases.

**Applied AI & production systems**
- [**nl2pbip**](https://github.com/rollroyces/nl2pbip) — NL → Power BI report generator (v1.0.0, agentic self-reflection, Fabric integration).
- [**scrapex**](https://github.com/rollroyces/scrapex) — AI-friendly web scraper (URL + schema → clean markdown/JSON).
- [**employee-voice-analytics**](https://github.com/rollroyces/employee-voice-analytics) — HR NLP toolkit (sentiment, emotion, theme, attrition risk).
- [**nocoly-explorer**](https://github.com/rollroyces/nocoly-explorer) — Pull Nocoly data into a format your team can work with.

**Quantitative**
- [**vcp-signals**](https://github.com/rollroyces/vcp-signals) · [**vmaa**](https://github.com/rollroyces/vmaa) · [**mr-strategy**](https://github.com/rollroyces/mr-strategy) · [**worldquant-brain-research**](https://github.com/rollroyces/worldquant-brain-research) — VCP patterns, multi-market momentum, mean reversion, alpha research.

**Built and shipped**
- [**buseta-hk**](https://github.com/rollroyces/buseta-hk) — Real-time Hong Kong transit arrivals, bilingual, zero build step.
- [**ELI_DEAL**](https://github.com/rollroyces/ELI_DEAL) — Interactive Hong Kong ELI portfolio manager, static, no server.
- [**gnbf5020-study-kit**](https://github.com/rollroyces/gnbf5020-study-kit) — GNBF5020 Cantonese-audio revision pack, 905 terms across 13 chapters.
- [**protein-flow-explorer**](https://github.com/rollroyces/protein-flow-explorer) — Interactive 3D protein-structure explorer for teaching.

## Stack

**Production / ML**: Python · PyTorch · JAX · FastAPI · Pydantic · Hugging Face · Docker · GitHub Actions

**Bioinformatics**: scGPT · codon optimization · fragmentomics · methylation calling · LNP chemistry · single-cell pipelines

**Data**: pandas · scikit-learn · Jupyter · R

**Formal / tooling**: Lean 4 + Mathlib4 · LaTeX (Tectonic) · Bash · macOS

## By the numbers

| | |
| --- | --- |
| 🦈 Achievements | Pull Shark · Quickdraw · Starstruck · Pair Extraordinaire |
| 🎓 Education | M.S. Applied Data Science — U-Michigan · MSc in Genomics and Bioinformatics — CUHK (2026–) |
| 📦 Public repos | [**63**](https://github.com/rollroyces?tab=repositories) · AGPL-3.0-or-later on the bigger ones |
| 🌏 Region | Hong Kong (HKT, UTC+8) · **open to remote and relocation worldwide** |
| 🏅 Open source | Production-grade code, fuzz-tested, semantic-versioned releases |

<p align="center">
  <a href="https://github.com/rollroyces"><img src="assets/stats.svg" alt="GitHub stats — stars, commits, followers, repos" width="480"/></a>
  &nbsp;
  <a href="https://github.com/rollroyces?tab=repositories"><img src="assets/langs.svg" alt="Top languages by repository count" width="330"/></a>
</p>

## Open to roles

- **ML Engineer** — applied AI / LLM systems
- **Bioinformatics / Computational Biology Engineer** — mRNA design, liquid biopsy, foundation models for biology
- **Research Engineer** — ML-for-biology, scRNA-seq, foundation models
- Part-time / consulting on cfDNA, mRNA tooling, formal methods

## Get in touch

- 📧 **roycelam@umich.edu**
- 🆔 **ORCID**: [0009-0008-9113-769X](https://orcid.org/0009-0008-9113-769X)
- 💬 **GitHub Issues** on any of the repos above — fastest way to start a thread
- 💚 **Sponsor** this work: [github.com/sponsors/rollroyces](https://github.com/sponsors/rollroyces)
- 🌐 Open to remote worldwide · HK-based (UTC+8)

---

## Beyond work

Formal-methods hobbyist: Lean 4 + Mathlib4 — formal progress on Navier–Stokes regularity and Erdős #125 (sumset density). Copyleft by conviction — bigger repos ship under AGPL-3.0-or-later.

---

<sub>Last polished 2026-12. Edit history on the [commits page](https://github.com/rollroyces/rollroyces/commits/main).</sub>
