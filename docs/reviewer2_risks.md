# Reviewer 2 Risks — AgentCollapse

Top objections a hostile NeurIPS workshop reviewer will raise, ranked by fatality, with concrete mitigations.

## Convention

- **Severity** `fatal` = the paper is rejected if not addressed.
- **Severity** `major` = paper is wounded; addressing it materially improves the chance of acceptance.
- **Severity** `minor` = reviewer will complain but it won't sink the paper.

---

### O-1. "This is just model collapse (Shumailov 2024) relabeled."

- **Severity**: fatal.
- **The objection**: Shumailov et al. already established that recursive training on generated data produces variance collapse. AgentRxiv is just recursion. You renamed the setting from training to inference and added a citation graph. There is no new mechanism here.
- **Mitigation**: Frame the contribution as **measurement, not mechanism**. The novel claim is that (a) collapse occurs at *inference time without retraining*, which Shumailov's mechanism does not predict directly, (b) the federation/retrieval loop is a distinct attractor structure with no analog in single-corpus recursive training, and (c) the *intervention* (Nova-style diversity prompt) is unique to inference-time agents and meaningless in the training-data setting. Write a single explicit section "Relationship to model collapse" with these three differentiators stated up front.
- **Residual risk**: Reviewer can still dismiss as "incremental." Bolt the AI co-scientist / IRIS / AgentRxiv citation chain to a *trend* — agent ecosystems are scaling now — to make the measurement timely. If novelty is still flagged weak after the lit review (see `docs/novelty_audit.md`), consider reframing as an *audit* of AgentRxiv specifically.

### O-2. "The facet extractor is an LLM; the metric is circular."

- **Severity**: fatal.
- **The objection**: The lab model produces ideas. An LLM extracts facets. They share priors. If both drift along the same latent axis, "collapse" is just the shared bias of two models that look at the world similarly. You are not measuring content collapse, you are measuring how a judge model summarizes a lab model's outputs.
- **Mitigation**: Four-layered (see `docs/metrics_review.md` §Anti-circularity). (a) Cross-vendor — Sonnet writes, GPT-4o judges. (b) Frozen vocabulary built and locked before the full run. (c) Judge-swap ablation on a 200-output subsample with Sonnet as the judge — the qualitative direction must survive. (d) Three orthogonal metrics (facet entropy, lineage entropy, Uzzi atypicality) — and (e) human IRR validation on 100 outputs.
- **Residual risk**: Even with cross-vendor, the two frontier models share a lot of web pre-training. The strongest hedge is reporting the human IRR result *first* in the results table and letting the LLM-based metrics be supporting.

### O-3. "Underpowered: n=3 seeds."

- **Severity**: major.
- **The objection**: Three seeds is not enough for any inferential claim about an LLM system.
- **Mitigation**: The unit of analysis is not "seed." It is the (seed, lab_id) cluster, of which there are 3 × 4 = 12 per condition. Across rounds (10) we have 120 paired comparisons per (SHARED, NO_SHARE) contrast. Cluster-bootstrap respects the within-cluster correlation. State this explicitly in the methods. Pre-register B=1000 bootstrap iterations.
- **Residual risk**: A reviewer will say "n=3 seeds × 4 labs is still 12, not enough for a normality assumption" — the bootstrap is non-parametric and that's the entire point. State the assumption-free nature of the test.

### O-4. "Weak baselines: NO_SHARE is a strawman."

- **Severity**: major.
- **The objection**: NO_SHARE just turns off retrieval. That's not a real alternative system. Where is a strong baseline — humans, single-agent ideation, retrieval-from-fixed-corpus?
- **Mitigation**: NO_SHARE is the *isolated-protocol-effect* baseline, not a "competing system." The four conditions are designed to *attribute* collapse to a specific cause, not to compare systems. Frame the experiment as a controlled mechanism study. Add `NO_SHARE_HIGHT` (high-temperature) to defend against "any randomness defeats collapse." If reviewer pushes further: add an arXiv-retrieval-only condition (retrieve from arXiv graph-ML corpus, never from other labs) as a future-work appendix.
- **Residual risk**: If the reviewer insists on a "real system" baseline, point to AgentRxiv itself — `SHARED` is faithful to the AgentRxiv protocol, and that *is* the deployed system being audited.

### O-5. "Task artificiality: graph-ML ideation has no ground-truth evaluation."

- **Severity**: major.
- **The objection**: You measure diversity of ideas no one ever executes. There is no link between diversity and downstream research value.
- **Mitigation**: This paper deliberately decouples diversity *measurement* from idea *quality* — those are separate axes. State this in §Limitations. Add a small appendix: pick 10 ideas from SHARED round 10 and 10 from NO_SHARE round 10, have a graph-ML expert (Maruthi + 1 collaborator if available) blind-rate them for "plausibility" — show they're comparable in plausibility, so the diversity drop is not a quality-vs-diversity tradeoff.
- **Residual risk**: Workshop reviewer may still find the task too synthetic. Cite Nova (arXiv 2410.14255) which legitimizes open-ended ideation evaluation as a research direction.

### O-6. "Overclaiming: 'science will collapse' from a toy."

- **Severity**: major.
- **The objection**: The abstract or framing oversells the implications. A measurement on graph-ML ideation in 4 simulated labs does not predict what happens in real federated science.
- **Mitigation**: Pre-write the scoping sentence and put it in the abstract: *"We measure homogenization in a controlled, four-lab simulation of AgentRxiv-style sharing on graph-ML ideation, not in real federated science."* Add an explicit "Scope and limits" subsection. Forbid the phrase "scientific progress" anywhere in the body.
- **Residual risk**: Low if discipline is maintained throughout.

### O-7. "Judge bias: GPT-4o's facet vocabulary tilts the result."

- **Severity**: major.
- **The objection**: If GPT-4o systematically labels related-but-distinct ideas with the same facet, you under-count diversity. The collapse you see could be GPT-4o's label resolution, not the lab agent's behavior.
- **Mitigation**: Judge-swap ablation (O-2 mitigation). Plus a vocabulary-size sensitivity sweep: re-run analysis with `vocab_size = 16, 32, 64` per facet, show the SHARED < NO_SHARE direction is stable.
- **Residual risk**: At very coarse vocabulary (size 8) every metric collapses. Report this honestly as a sensitivity finding.

### O-8. "Same model on both sides."

- **Severity**: major.
- **The objection**: Sonnet writes; what if Sonnet specifically drifts in a way GPT-4o specifically *fails to detect as drift*? This is the inverse of O-2.
- **Mitigation**: Cross-model lab-agent ablation as future work — too expensive for v1. State this explicitly. Show that Sonnet's drift is independently detected by Uzzi z, which is a *frequency* statistic over a *static* arXiv corpus and has no LLM in the loop.
- **Residual risk**: A reviewer may still ask for a different lab model. Budget-permitting, run a 1-seed Haiku ablation as a sanity check.

### O-9. "Lineage entropy is undefined."

- **Severity**: minor.
- **The objection**: What is the support? What does "depth ≤ t" mean? What about round 0?
- **Mitigation**: `docs/metrics_review.md` §4 specifies: support is the set of distinct unordered ancestor sets in the citation DAG up to depth `t`; round 0 has no parents so `L_0 = 0` by convention; NO_SHARE has no retrieval edges so L is not defined and not compared. Lift this directly into the methods section.
- **Residual risk**: None if the definition is in the paper.

### O-10. "Reproducibility: AgentRxiv repo state."

- **Severity**: major.
- **The objection**: If the AgentRxiv repo is brittle or you used a fork, your "AgentRxiv-style loop" may not match the published one. The result is then "Maruthi's reimplementation collapses," not "AgentRxiv collapses."
- **Mitigation**: Run the experiment on the hand-rolled minimal stub *and* (if feasible) the actual AgentRxiv repo. Show the SHARED/NO_SHARE direction is the same in both. State that the headline result is on the minimal stub (controlled), with the AgentRxiv repo as a robustness check.
- **Residual risk**: If AgentRxiv repo can't be reproduced at all, the framing has to soften from "we measure AgentRxiv" to "we measure an AgentRxiv-style protocol."

### O-11. "Workshop-worthy?"

- **Severity**: minor.
- **The objection**: This is a measurement on a niche task — is it more than a blog post?
- **Mitigation**: Position as the first content-grounded measurement of inference-time collapse in federated agent systems, with a released harness that future agent systems can be audited with. That's a workshop contribution.
- **Residual risk**: If novelty audit flags this as weak, this objection escalates to major.

### O-12. "Insufficient human evaluation."

- **Severity**: minor.
- **The objection**: 100 samples × 2 raters is small; IRR is post-hoc.
- **Mitigation**: Pre-register sample size and Cohen's κ floor (≥ 0.6); stratify samples by (condition, round); blind raters to condition. Report κ and refuse to claim if κ < 0.6.
- **Residual risk**: Low; this is standard practice.

---

## Top 3 fatal-if-unaddressed

1. **O-1 (Model collapse relabel).** Most likely paper-killer. Must have a crisp differentiator section.
2. **O-2 (Metric circularity).** Must have cross-vendor judge + frozen vocab + judge swap + human IRR.
3. **O-10 (AgentRxiv reproducibility).** Must have the hand-rolled stub *and* an honest framing of what "AgentRxiv-style" means.

If any of these three is not crisply addressed, the paper will be desk-rejected or short-reviewed out.
