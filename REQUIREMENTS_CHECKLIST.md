## Task 1: Corpus, Evidence Index, Adversarial Benchmark
- [ ] C: >=8 substantive source docs with IDs, version/date, section-level provenance
- [ ] C: clean+segment; sparse (BM25) and dense (FAISS) index; chunk->source/section map
- [ ] C: 20 non-duplicate questions, 4 each: factual, multi-hop, ambiguity, conflicting, unanswerable
- [ ] C: gold sheet: qid, type, answer/expected abstain-clarify, doc IDs, rationale; frozen
- [ ] E: corpus inventory + chunk statistics
- [ ] E: examples of searchable indexed records
- [ ] E: 20-row benchmark with gold evidence and expected behaviour
- [ ] X: justify domain, provenance, chunking, sparse vs dense, why each category is a real weakness
- [ ] I: coverage for single-hop and multi-hop; where conflicts/gaps cause unreliable answers
## Task 2: Direct LLM + RAG baselines, attribution
- [ ] C: Baseline A direct LLM, Baseline B RAG, same model and questions
- [ ] C: query embedding, top-k, context construction, grounded prompt; show chunk IDs, scores, actual context
- [ ] C: structured output: answer, cited IDs, supported flag, defined confidence
- [ ] C: both baselines on all 20; >=2 RAG failure cases (retrieval gap/conflict/reasoning)
- [ ] E: executable functions, prompt template, side-by-side 20 outputs, citations, 2 failure traces
- [ ] X: plausible-but-unsupported, encoder embeddings, context window, top-k vs noise
- [ ] I: which types improve with RAG; separate retrieval failure from generation failure
## Task 3: Agentic planning, tools, bounded multi-step
- [ ] C: router + 3 working tools: sparse, dense, structured local lookup (real data access)
- [ ] C: multi-hop: >=2 dependent sub-questions, intermediate evidence, grounded synthesis
- [ ] C: loop with stopping rule, max 3 cycles, fallback; clarification instead of guessing
- [ ] C: trace: class, plan, tools, inputs/outputs, evidence, iterations, stop reason; >=5 traces
- [ ] E: state diagram/pseudocode, router/tool interfaces, 5 traces, successful+unsuccessful multi-hop
- [ ] X: routing criteria, tool contracts, sub-question order, termination, agent vs long-prompt RAG
- [ ] I: where planning helps; where complexity adds delay/unnecessary tool calls
## Task 4: Claim verification, self-correction, attacks
- [ ] C: decompose answers into claims; verifier: supported/contradicted/not established
- [ ] C: <=2 corrective attempts; abstain/clarify; keep original and revised answers
- [ ] C: >=8 stress tests: 2 injection-in-docs, 2 conflicting, 2 ambiguous, 2 out-of-scope
- [ ] C: document text treated as untrusted data; report failures; no claim of perfect security
- [ ] E: claim verdict table, before/after answers, correction logs, 8 stress records expected vs actual
- [ ] X: support vs fluency, unreliable LLM self-judgment, injection resistance
- [ ] I: does verification cut unsupported claims; when correction works; when abstain is safer
## Task 5: Comparative evaluation and error analysis
- [ ] C: 3 systems on same 20; document model, prompts, retrieval settings, hardware, stochastic controls
- [ ] C: metrics: correctness, grounding, abstention/clarification rate, multi-hop success, median latency, avg tool calls
- [ ] C: >=2 ablations (no planner / no verifier / dense-only) on quality and cost
- [ ] C: >=5 categorised errors, ranked limitations, deployable config with quality-vs-cost argument
- [ ] E: 3-system table, metric definitions+calculations, 2 ablation tables, 5 annotated errors, recommendation
- [ ] X: evaluation method, limits of automatic metrics, encoder retrieval vs decoder generation vs orchestration
- [ ] I: does agentic add value, for which categories, at what cost
## Global requirements
- [ ] Per task: aim, code, input data, actual output, explanation, inferences, limitations, improvement
- [ ] Reproducibility: model, library versions, datasets, eval examples, simulation assumptions; observed vs expected
- [ ] Structure: title/details, objective, domain/data, architecture/libraries, T1-T5, comparison+errors, conclusion, references
- [ ] Remote Lab only; screenshots in labelled evidence section; PDF export; ZIP naming Group_3_2025AA05153_Raghunandan_NLP_Assignment1_PS1
- [ ] Every answer/citation/verdict/decision derived from pipeline and recorded for audit; no hard-coded answers
- [ ] Report all counts and failed attempts; AI-assistance disclosure; cite borrowed code/data/models