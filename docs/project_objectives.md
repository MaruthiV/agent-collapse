# Project Objectives — AgentCollapse

Canonical reference: `docs/research_memo.md`. This document distills the memo into a contract: what the paper claims, what it does not claim, and what would falsify it.

## 1. Research questions

**RQ1 (primary).** Does a federated agent-to-agent research system with a shared preprint/retrieval store produce more homogeneous outputs across rounds than a matched no-share control, when decoding hyperparameters and prompts are held constant?

**RQ2.** Is any observed homogenization a *protocol effect* (driven by shared retrieval) or a *decoding effect* (driven by any randomness reduction)?

**RQ3.** Can a simple intervention — an explicit Nova-style diversity instruction inside the shared loop — recover diversity, and by how much?

**RQ4 (descriptive).** What does the collapse curve look like on three orthogonal axes (facet entropy, lineage entropy, Uzzi atypicality) and do they agree?

## 2. Hypotheses

- **H1 (collapse).** In SHARED, the facet-entropy collapse curve `Δ_t = H_t / H_0` falls monotonically across rounds and ends ≥15 absolute points below the NO-SHARE curve at round K, paired-bootstrap p<0.05.
- **H2 (protocol vs decoding).** NO-SHARE high-temperature (T=1.1) does *not* close the gap to SHARED. Decoding randomness is not the explanation.
- **H3 (mitigation).** SHARED + diversity prompt recovers at least 50% of the lost diversity vs SHARED alone, but does not fully reach NO-SHARE.
- **H4 (orthogonality).** Lineage entropy and Uzzi atypicality independently corroborate facet-entropy collapse; the three signals are not perfectly correlated, indicating that each measures a distinct collapse mechanism.

## 3. Claimed contribution

A measurement study that:

1. **Defines and validates** a content-grounded diversity-collapse metric for inference-time federated agent loops (not training-time data collapse).
2. **Empirically demonstrates** that AgentRxiv-style federation produces measurable homogenization on an open-ended ideation task, separating the protocol effect from decoding randomness via paired conditions.
3. **Benchmarks one off-the-shelf mitigation** (Nova-style diversity prompting) against the no-mitigation baseline, providing a first reference point for future agent-diversity interventions.
4. **Releases** an experiment harness, four-condition design, facet vocabulary, JSONL outputs, and analysis code so other federated agent systems (AI co-scientist, IRIS, future AgentRxiv variants) can be audited the same way.

## 4. What the paper IS NOT claiming

- Not claiming AgentRxiv "fails" or is harmful.
- Not claiming this generalizes to all open-ended tasks beyond graph-ML ideation.
- Not claiming agent outputs map cleanly onto human scientific output.
- Not claiming a fundamental theoretical result about agent collapse — this is a measurement.
- Not claiming Sonnet/GPT-4o results transfer to other model families without verification.
- Not claiming the proposed mitigation is optimal.

## 5. Falsifiers (what would kill the headline)

- SHARED and NO-SHARE collapse curves overlap within bootstrap CI → collapse is a decoding artifact, not a sharing artifact.
- Both curves stay flat → no measurable collapse to study.
- Facet entropy collapses but lineage entropy and Uzzi z do not → result is judge-bias-dependent, not real.
- Human-rated uniqueness does not corroborate facet entropy → metric does not track perceived diversity.
- Diversity-prompt mitigation closes the entire gap effortlessly → the protocol effect is so trivially fixable that the measurement is uninteresting.

We pre-commit to reporting any of these outcomes if they occur. The "failure result" section of the memo is binding.

## 6. Out of scope

- Multi-domain generalization (only graph-ML ideation in this paper).
- Real-task evaluation of idea quality (idea-execution success is left to future work).
- Cross-model sweeps beyond a single judge-bias ablation (GPT-4o ↔ Sonnet for facet extraction).
- Long-horizon ablations beyond K=10 rounds.

## 7. Success criteria (workshop submission)

- 7-page paper.
- At least one of H1, H2, or H3 supported with significance.
- Anonymized artifact (code + data + figures).
- Clear scoping statement that prevents the obvious overclaim.

## 8. Target venues (verify deadlines before committing)

- Primary: **NeurIPS 2026 Multi-Turn Interactions in LLMs** workshop *(projected from 2025; deadline unverified)*.
- Backup: **ICML 2026 SCALE** *(deadline unverified, late May / early June 2026)*.

Both deadlines must be re-checked before any submission planning is finalized.
