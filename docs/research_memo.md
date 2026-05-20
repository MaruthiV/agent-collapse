# One-Page Research Memo: AgentCollapse — Diversity Collapse in Federated Agent-to-Agent Research

## Metadata
- Idea slug: `agent-collapse`
- Author: Maruthi Vemula (synthesized by synthesis-lead, Cycle 4)
- Date: 2026-05-18
- Status: promoted
- Target workshops: NeurIPS 2026 Multi-Turn Interactions in LLMs (projected); backup ICML 2026 SCALE

## 1. Problem
AgentRxiv (arXiv 2503.18102) shows federated agent labs that share a preprint server gain on MATH-500. Nobody has measured whether this same sharing protocol homogenizes outputs across rounds. If agent-to-agent research ecosystems are scaling (AgentRxiv, AI co-scientist, IRIS), and the shared store drives outputs toward a single attractor, the field will silently lose idea diversity exactly as it scales. This is the model-collapse hypothesis (Shumailov et al., Nature 2024) applied to agent-generated research artifacts rather than training data — and currently unmeasured.

## 2. Gap
Existing diversity work in LLMs is single-agent (Padmakumar & He, ICLR 2024) or training-data (Shumailov, Nature 2024). AgentRxiv reports gains but not diversity loss. Nova (arXiv 2410.14255) tracks unique-idea count inside one system but not across federated labs. No published study runs an AgentRxiv-style protocol and reports a content-grounded diversity curve over rounds with a no-share control.

## 3. Closest Prior Work
- **AgentRxiv: Towards Collaborative Autonomous Research**, arXiv 2025, https://arxiv.org/abs/2503.18102. Substrate; reports performance gain, not diversity.
- **Shumailov et al., "The Curse of Recursion: Training on Generated Data Makes Models Forget"**, Nature 2024 / arXiv 2305.17493, https://arxiv.org/abs/2305.17493. Establishes collapse at training time; we apply the framing to inference-time federated agents.
- **Padmakumar & He, "Does Writing with Language Models Reduce Content Diversity?"**, ICLR 2024 / arXiv 2309.05196, https://arxiv.org/abs/2309.05196. Same diagnostic, single-user setting.

## 4. Proposed Mechanism
Reproduce a minimal AgentRxiv loop: N=4 labs, K=10 rounds, open-ended graph-ML ideation task. Two conditions, SHARED vs NO-SHARE, identical decoding hyperparameters. For each output `o_{t,i}`, an external held-out LLM (GPT-4o) extracts a tuple `f(o) = (P, M, D, C)` over discrete vocabularies built from a pilot. Round-`t` diversity is Shannon entropy of the facet distribution with Miller-Madow bias correction: `H_t = sum_x alpha_x * H_hat(p_t^x)`. Headline statistic is collapse curve `Delta_t = H_t / H_0`. Secondary: lineage entropy `L_t` over the citation tree, and Uzzi atypicality z (Science 2013) on (M, D) co-occurrence. The diversity vocabulary is fixed by the external model and frozen before runs — this defuses the "embedding diversity is circular" objection.

## 5. Why It Should Work
Model-collapse theory (Shumailov 2024) predicts variance shrinkage under recursive conditioning on prior outputs; AgentRxiv is precisely that loop. Three orthogonal collapse signals on a vocabulary fixed by a held-out model make the metric non-circular: the lab model cannot homogenize the measurement axis by drifting in its own embedding space. A paired SHARED/NO-SHARE design with identical seeds isolates the sharing protocol from decoding-temperature confounds.

## 6. Minimum Viable Experiment
- **Datasets**: self-generated agent outputs (4 labs × 10 rounds × 5 ideas/round = 200 per condition); arXiv graph-ML seed corpus (~5k abstracts via OAI-PMH); 100 human-labeled facet samples (Maruthi + 1 rater).
- **Systems**: AgentRxiv-style loop reimplemented from the public repo with Claude-3.5-Sonnet as lab agent; OpenAI text-embedding-3-large for retrieval.
- **Compute budget**: ~$200 API (8M output tokens at $15/M). 3-4 weeks wall-clock, laptop only.

## 7. Baselines (trivial included)
- **Trivial baseline (NO-SHARE)**: same labs, same prompts, no shared preprint store. Defines noise floor.
- **High-temperature NO-SHARE (T=1.1)**: rules out "any randomness defeats collapse."
- **Strong mitigation baseline**: Nova-style explicit diversity prompt (arXiv 2410.14255) inside SHARED.

## 8. Metrics (with decision threshold)
- Primary: facet-Jaccard diversity drop at round K vs round 1 in SHARED minus in NO-SHARE, paired bootstrap p<0.05 over 1000 resamples, **threshold: SHARED drop exceeds NO-SHARE drop by >= 15 absolute points**.
- Secondary: embedding cosine diversity (legacy compat), human-labeled facet uniqueness on 100 samples, lineage entropy, Uzzi atypicality z.

## 9. Expected Result
Facet-Jaccard in SHARED drops monotonically across rounds; NO-SHARE stays flat; human-rated uniqueness corroborates; Nova-style mitigation partially recovers diversity, indicating collapse is mechanism-driven not unavoidable.

## 10. Failure Result
SHARED and NO-SHARE drop equivalently — collapse is a decoding artifact, not a sharing artifact. Or both stay flat — there is no collapse to measure. Both outcomes kill the headline.

## 11. Reviewer Objections
- **"Diversity collapse is just temperature drift."** → Paired SHARED/NO-SHARE with identical temperature and seeds; the difference is the protocol effect, not decoding.
- **"Embedding-space diversity is circular."** → Headline metric is content-grounded facet entropy on a vocabulary frozen by a held-out frontier model, not embedding similarity.
- **"AgentRxiv runs on MATH-500; you cannot measure diversity on closed-answer tasks."** → Task is open-ended graph-ML ideation, not MATH-500.
- **"Lineage entropy is undefined."** → Defined as Shannon entropy over the empirical distribution of retrieval-derived citation trees of depth <= t.
- **"3 seeds is underpowered."** → Pre-registered paired bootstrap on (round, lab) clusters; 3 seeds × 4 labs × 10 rounds gives 120 paired comparisons.

## 12. Workshop Targets
- **Primary**: NeurIPS 2026 Multi-Turn Interactions in LLMs workshop (projected from 2025). Deadline ~Sept 2026 *(unverified — projecting from 2025)*. Long-horizon agent interaction is explicitly in scope.
- **Backup**: ICML 2026 SCALE (Scalable and Resilient Agentic Systems), 7 pages, *(deadline unverified, late May/early June 2026)*. Workshop date July 10-11, 2026.

## 13. Two-Week Plan (May 18 – May 31)
- Week 1: clone AgentRxiv public repo; verify it runs end-to-end on a toy task; lock facet schema and external-judge prompts; pilot 50 outputs to size vocabulary.
- Week 2: run SHARED + NO-SHARE + high-T conditions, 3 seeds each, on open-ended graph-ML ideation task; collect 600 outputs.

## 14. Four-Week Plan (May 18 – June 14)
- Above plus:
- Week 3: human-label 100 sampled ideas (Maruthi + 1 collaborator) for IRR; run Nova-style mitigation condition.
- Week 4: compute collapse curves, lineage entropy, Uzzi-z; statistical tests; first plots.

## 15. Six-Week Plan (May 18 – June 28)
- Above plus:
- Week 5: ablations (retrieval top-k = 1/3/10, N = 2 vs 4, judge-bias swap GPT-4o ↔ Sonnet for facet extraction).
- Week 6: writeup, anonymize, target NeurIPS 2026 Multi-Turn (or SCALE if Multi-Turn CFP slips).

## Biggest Single Risk
Reproducing the AgentRxiv plumbing in Week 1: if the public repo glue is brittle or its retrieval index isn't reproducible, the entire timeline slips by 1-2 weeks and the cost balloons because re-running 600 outputs per re-implementation iteration burns API budget. Mitigation: cap reproduction effort at 5 working days, then implement a hand-rolled minimal preprint-server stub if needed.

## Scoring (post-Cycle-3 evidence)
| Axis | Score (1-10) |
|------|--------------|
| Novelty | 8 |
| Importance | 8 |
| Feasibility | 7 |
| Technical depth | 7 |
| Experimental clarity | 8 |
| Workshop fit | 8 |
| Maruthi advantage | 9 |
| Reviewer risk (higher = riskier) | 5 |

## Unverified Items
- NeurIPS 2026 Multi-Turn workshop existence (projected from 2025).
- AgentRxiv public-repo retrieval-index completeness.
- Whether Sonnet API quota holds for 8M output tokens in 4 weeks under one account.
