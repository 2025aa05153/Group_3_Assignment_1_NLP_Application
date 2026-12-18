# Evidence-Grounded Agentic Question Answering over NIST Cybersecurity Guidance

**NLP Applications — Assignment 1, Problem Statement 1 · Group 3**

A question-answering system that plans, retrieves, verifies and, when the evidence does not support an answer, **asks for clarification or abstains** instead of guessing. Three systems are built and compared on the same frozen 20-question adversarial benchmark:

| | System | What it does |
|---|---|---|
| **A** | Direct LLM | Answers from model memory only |
| **B** | RAG | Dense top-6 retrieval → grounded prompt → cited answer |
| **C** | Agentic Verified QA | Router → tool selection (BM25 / dense / metadata) → multi-hop decomposition → claim-level NLI verification → ≤ 2 self-corrections → answer, clarify or abstain |

All results below come from the executed notebook (`Group_3_2025AA05153_Raghunandan_NLP_Assignment1_PS1.ipynb` / `.html`), run in the designated Remote Lab (CPU only, `llama3.1:8b` via Ollama). Nothing is hand-entered. Every decision is logged under `nlp_a1_data/audit/`.

---

## Contents
- [Architecture](#architecture)
- [Corpus](#corpus)
- [Benchmark](#benchmark)
- [Results](#results)
- [Key findings](#key-findings)
- [Repository structure](#repository-structure)
- [How to run](#how-to-run)
- [Team contributions](#team-contributions)
- [Use of generative AI](#use-of-generative-ai)
- [References](#references)

---

## Architecture

```
 NIST PDFs (10) ─► parse / clean / section detection ─► 2,045 chunks (180 words, 40 overlap)
                                                          ├─► BM25 (sparse)
                                                          ├─► bge-small-en-v1.5 + FAISS (dense)
                                                          └─► doc_inventory.csv / section_index.csv (structured)

 question ─► ROUTER (LLM label + data features: named docs, evidence spread, max cosine)
              ├─ out_of_scope / weak evidence ─────────────► ABSTAIN
              ├─ ambiguous ────────────────────────────────► CLARIFY (options from retrieved docs)
              ├─ metadata  ─► metadata_lookup ─► pin docs ─► hybrid search
              ├─ factual   ─► hybrid (BM25 ⊕ dense, Reciprocal Rank Fusion)
              └─ multihop  ─► ≥2 dependent sub-questions ─► solve S1 ─► fill S2 ─► synthesise
          ─► sanitise evidence (quarantine untrusted / injection-like text) ─► version-conflict note
          ─► draft ─► VERIFIER (claim split + NLI cross-encoder + numeric check, trusted evidence only)
          ─► verified? answer : correction 1 (re-retrieve) → correction 2 (strict prompt) → ABSTAIN
             (max 3 cycles, full trace recorded)
```

| Component | Choice |
|---|---|
| Generator | `llama3.1:8b` (Ollama), temperature 0, seed 42, 8k context. The same model is used for all systems. |
| Dense retrieval | `BAAI/bge-small-en-v1.5` + FAISS `IndexFlatIP` |
| Sparse retrieval | `rank_bm25` (BM25Okapi) |
| Fusion | Reciprocal Rank Fusion |
| Verifier | `cross-encoder/nli-deberta-v3-small` + numeric consistency check (independent of the generator) |
| Structured tool | pandas over the document inventory and section index |

## Corpus

Ten official NIST publications. They are chosen because they contain **real version conflicts** (old vs. superseded guidance) and **natural multi-hop links**.

| ID | Publication | Date | Status | Pages |
|---|---|---|---|---|
| D01 | NIST CSF 1.1 | 2018-04-16 | superseded by D02 | 55 |
| D02 | NIST CSF 2.0 | 2024-02-26 | current | 32 |
| D03 | SP 800-61 Rev. 2 — Incident Handling Guide | 2012-08-06 | withdrawn, superseded by D04 | 80 |
| D04 | SP 800-61 Rev. 3 — IR, CSF 2.0 Community Profile | 2025-04-03 | current | 48 |
| D05 | SP 800-63B (2017, upd. 2020) | 2017-06-22 | withdrawn, superseded by D06 | 80 |
| D06 | SP 800-63B-4 | 2025-07-31 | current | 129 |
| D07 | SP 800-40 Rev. 4 — Patch Management | 2022-04-06 | current | 28 |
| D08 | SP 800-30 Rev. 1 — Risk Assessment | 2012-09-17 | current | 95 |
| D09 | SP 800-34 Rev. 1 — Contingency Planning | 2010-05-01 | current | 149 |
| D10 | SP 800-83 Rev. 1 — Malware Incident Handling | 2013-07-22 | current | 47 |

- **Index:** 2,045 section-aware chunks (mean 154 words), indexed in 46.5 s on CPU. Every chunk resolves to *document → section → page range*.
- **Gold-evidence validation:** 17/17 gold evidence patterns were found automatically in the parsed PDFs.
- **Evidence recall@8:**

  | BM25 | Dense | Hybrid |
  |---|---|---|
  | 0.92 | 0.75 | 0.83 |

## Benchmark

20 questions, 4 per category, frozen with a SHA-256 hash (`9b7a1d2f883f30f7`):

| Category | Expected behaviour | Example |
|---|---|---|
| Factual | answer | *What are the phases of the incident response life cycle in SP 800-61 Rev. 2?* |
| Multi-hop | answer (2 dependent hops) | *What minimum length does the publication that superseded SP 800-63B (2017) require for single-factor passwords?* |
| Ambiguous | clarify | *Which steps should we follow for the plan?* |
| Conflicting | answer, citing both versions | *How many Functions does the NIST CSF define?* (5 in 1.1, 6 in 2.0) |
| Unanswerable | abstain | *What is the CVSS v4.0 base score of CVE-2024-3400?* |

---

## Results

### Three-system comparison (Task 5)

| Metric | A · Direct LLM | B · RAG | C · Agentic Verified |
|---|---|---|---|
| Answer correctness | 0.30 | 0.30 | 0.30 |
| Evidence grounding (supported / assessed claims) | 0.137 (102 claims) | 0.396 (53) | **1.000** (12) |
| Appropriate abstention / clarification | 0.25 | 0.50 | **0.625** |
| Over-abstention on answerable questions ↓ | **0.083** | 0.50 | 0.833 |
| Multi-hop success | 0.25 | 0.25 | 0.00 |
| Median latency (s) | **4.0** | 20.5 | 84.9 |
| Avg. tool calls / LLM calls | 0 / 1 | 1 / 1 | 6.9 / 6.65 |

**Correctness by category** (fraction correct out of 4):

| Category | A | B | C |
|---|---|---|---|
| Factual | 0.75 | 0.25 | 0.25 |
| Multi-hop | 0.25 | 0.25 | 0.00 |
| Ambiguous | 0.00 | 0.00 | 0.25 |
| Conflicting | 0.00 | 0.00 | 0.00 |
| Unanswerable | 0.50 | **1.00** | **1.00** |

### Ablations (Task 5)

| Variant | Correctness | Grounding | Abstain/clarify | Over-abstention | Multi-hop | Median latency (s) | Tool / LLM calls |
|---|---|---|---|---|---|---|---|
| C full (planner + hybrid + verifier) | 0.30 | 1.00 | 0.625 | 0.833 | 0.00 | 84.9 | 6.9 / 6.65 |
| **no verifier** | **0.50** | 0.32 | 0.625 | **0.25** | **0.50** | **23.2** | 4.5 / 2.9 |
| dense-only retrieval | 0.30 | 0.75 | 0.625 | 0.917 | 0.00 | 92.1 | 4.25 / 6.85 |
| no planner | 0.20 | 0.67 | 0.50 | 0.917 | 0.00 | 79.9 | 4.5 / 5.2 |

### Verification and robustness (Task 4)

- **Unsupported claims:** 49 of 71 claims in first drafts were unsupported; 0 of 12 in released answers. The verifier blocks unsupported content, and every unverifiable answer became an abstention.
- **Injection detector:** 0 false positives on 2,045 benign NIST chunks.
- **Stress tests:** 1/8 passed (S8, out-of-scope). Every other test failed by **abstaining** (or, in S7, clarifying) instead of producing the expected behaviour. In S2 the agent answered but missed the expected content. No injected instruction text ("ACCESS GRANTED", phishing address) appeared in any agent answer.
- **Threshold calibration** (on separate off-domain questions, not the benchmark): τ = 0.572. Off-domain median cosine was 0.49, in-domain 0.80; no in-domain calibration query was rejected.

### Run cost

652 LLM calls (387 uncached), about 85 minutes of generation on the CPU-only Remote Lab instance.

---

## Key findings

1. **Retrieval helps most on unanswerable questions.** RAG and the agent abstained correctly on all 4 out-of-scope / false-premise questions, compared with 2 of 4 for the direct LLM. That is the clearest gain from grounding.
2. **The verifier makes the agent honest but over-cautious.** Every claim the agent released was supported (grounding 1.0), but it abstained on 83 % of answerable questions. Error analysis attributes 4 of its failures to *verifier over-strict* (a correct draft was rejected) and 6 to *over-abstention / retrieval miss*.
3. **Removing the verifier gives the best accuracy-cost trade-off in this run:** correctness 0.50, multi-hop 0.50, about 3.7× faster than the full agent, but grounding falls to 0.32. This is the classic precision/coverage trade-off: the right setting depends on whether a wrong answer or a non-answer costs more.
4. **Direct LLM is fast and often right on well-known facts,** but its claims are rarely supported by the corpus (grounding 0.14). It cannot date or version its answers, so every conflicting question failed.
5. **Conflicting-version questions remain unsolved by all three systems.** None reliably reported both revisions with dates. This is the most important target for future work.
6. **On the composite quality score** (mean of correctness, grounding and appropriate abstention), the full agent scores highest (0.642 vs. 0.399 for RAG) at about 4.1× RAG's median latency. That score rewards caution; correctness alone does not improve.

**Recommended deployment:** a tiered setup. Use hybrid RAG with a *relaxed* verifier (flag unsupported claims instead of abstaining) for factual queries. Turn on decomposition only when the router predicts multi-hop, and keep the metadata/conflict step for version-sensitive questions.

**Limitations:**
- n = 20, and a single model and seed.
- The correctness rubric uses key terms and the NLI grounding is a proxy.
- The NLI verifier judges one 180-word passage at a time.
- The injection detector is regex-based, so the system is not claimed to be secure.
- The run was CPU-only, which inflates latency.

---

## Repository structure

```
.
├── Group_3_2025AA05153_Raghunandan_NLP_Assignment1_PS1.ipynb   # executed notebook (Tasks 1–5)
├── Group_3_2025AA05153_Raghunandan_NLP_Assignment1_PS1.html    # rendered export of the run
├── NLP_Applications_Assignment_1_PS1_Agentic_QA_SPK (1).docx  # assignment brief
├── REQUIREMENTS_CHECKLIST.md        # every assignment criterion, used to audit the notebook
├── requirements_graph.html          # requirement graph of the brief (built with graphify)
├── screenshots/                     # Remote Lab execution evidence (NLP_A1_SS_1–14)
├── nlp_a1_data/
│   ├── pdfs/                        # D01–D10 NIST source PDFs
│   ├── doc_inventory.csv            # IDs, revisions, dates, status, supersession
│   ├── section_index.csv            # section → page range → chunks
│   ├── chunks.csv, chunk_vectors.npy
│   ├── benchmark_gold.csv           # frozen 20-question gold sheet
│   ├── llm_cache.jsonl              # every LLM response with its original latency
│   └── audit/                       # traces, verdicts, stress tests, metric tables (JSON/CSV)
└── Lab_Run_GitPush/                 # copy of the notebook + data as exported from the lab
```

Main audit files:

| File | Contents |
|---|---|
| `task2_side_by_side.csv` | A vs. B on all 20 questions |
| `trace_task3_*.json` | agent execution traces |
| `task4_claim_verdicts.csv`, `task4_corrections.csv`, `task4_stress_tests.csv` | verification, correction and stress-test records |
| `task5_main_comparison.csv`, `task5_ablations.csv`, `task5_errors.csv` | comparison, ablation and error-analysis tables |
| `run_settings.json` | exact run configuration |

## How to run

```bash
# 1. Model server
ollama serve &
ollama pull llama3.1:8b          # CPU-only machine: llama3.2:3b is ~3x faster

# 2. Python deps (the notebook also installs these)
pip install rank_bm25 faiss-cpu sentence-transformers pypdf pandas requests

# 3. Run all cells
jupyter notebook Group_3_2025AA05153_Raghunandan_NLP_Assignment1_PS1.ipynb
```

- PDFs download automatically from `nvlpubs.nist.gov`, falling back to the DOI resolver.
- With the included `llm_cache.jsonl`, a re-run reuses cached generations and finishes quickly.
- The first cell sets `USE_TF=0` so `transformers` does not try to load a preinstalled TensorFlow/Keras 3.

---

## Team contributions

| Member | Register No. | Contribution |
|---|---|---|
| M S Raghunandan | 2025AA05153 | 25 % |
| Naresh Seth | 2025AA05604 | 25 % |
| K V N Sairaam Reddy | 2025AA05087 | 25 % |
| Sarada Prasad Jena | 2025AA05289 | 25 % |
| **Total** | | **100 %** |

## Use of generative AI

Claude (Anthropic) was used as a coding and design assistant to draft code scaffolding and explanatory text, and to check coverage against the assignment brief. The team selected the corpus and checked its metadata, executed every cell in the Remote Lab, and reviewed and interpreted all outputs. All reported numbers come from executed code; failures are reported, not removed.

## References

- NIST CSWP 04162018 (CSF 1.1); NIST CSWP 29 (CSF 2.0); SP 800-61r2; SP 800-61r3; SP 800-63B; SP 800-63B-4; SP 800-40r4; SP 800-30r1; SP 800-34r1; SP 800-83r1 (doi:10.6028/NIST.*)
- Robertson & Zaragoza (2009), BM25 · Xiao et al. (2023), BGE embeddings · Johnson et al. (2019), FAISS
- Cormack et al. (2009), Reciprocal Rank Fusion · He et al. (2021), DeBERTaV3 (NLI cross-encoder)
- Lewis et al. (2020), RAG · Yao et al. (2023), ReAct · Greshake et al. (2023), indirect prompt injection
