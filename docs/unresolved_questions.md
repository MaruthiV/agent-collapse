# Unresolved Questions — AgentCollapse

Only questions that **genuinely require Maruthi's decision**. Routine implementation choices are decided in `docs/build_plan.md` and `docs/experiment_design_review.md` and are *not* listed here.

## Q1. Target venue: NeurIPS 2026 Multi-Turn Interactions vs ICML 2026 SCALE — which calendar drives Phase 3 timing?

**Why it matters.** Phase 3 (full experiment) is 7 days of wall-clock and ~$30 of API spend. The 6-week plan ends ~2026-06-28. ICML 2026 SCALE workshop date is July 10–11, 2026 (per memo §12), with deadline late May / early June 2026 — that is **right now**, which means SCALE is realistic only if Maruthi accepts an aggressive 2-week timeline (pilot only, no ablations, no human IRR). NeurIPS Multi-Turn 2026 is projected from the 2025 program; the 2025 deadline was September; if 2026 mirrors that, deadline is ~Sept 2026, giving a comfortable 6-week plan.

**Decision needed.** Confirm one of:
- (a) ICML SCALE — aggressive 2-week scope, no human IRR, no ablations. Risk: rushed paper, weak novelty defense.
- (b) NeurIPS Multi-Turn — 6-week scope including ablations and human IRR. Risk: workshop CFP may not exist for 2026 yet; we are planning against a hypothetical venue.
- (c) Both, with NeurIPS as primary and SCALE as a stretch.

**This decision changes Phase 4/5 scope materially. Required before Phase 2 starts.**

## Q2. AgentRxiv repo reproduction: skip entirely, or attempt as a Phase 6 robustness check?

**Why it matters.** Feasibility audit recommends skipping (3–5 days saved, no methodology gain). However, reviewer-two objection O-10 ("Maruthi's reimplementation collapses, not AgentRxiv") is best defended by *also* running on the actual AgentRxiv code on a small subset and showing direction agreement.

**Decision needed.** Confirm one of:
- (a) Skip entirely; defend O-10 by framing as "AgentRxiv-style protocol" not "AgentRxiv per se." Saves 3–5 days.
- (b) Phase 6 optional: 1 seed × 2 labs × 5 rounds on the actual AgentRxiv repo for a robustness-check appendix. Costs 3 days + ~$2 in API.

Recommend (b) **if and only if** the AgentRxiv repo (https://github.com/SamuelSchmidgall/AgentLaboratory — AgentRxiv appears to be folded into AgentLaboratory) runs end-to-end in under 2 hours of setup. Decision blocked on Maruthi opening the repo and confirming.

## Q3. Human IRR collaborator: who, and is their time committed?

**Why it matters.** `metrics_review.md` and `build_plan.md` Phase 4 require a second rater for the 100-sample human IRR validation. Without a collaborator, IRR is undefined and we cannot claim the human-validation result. Reviewer-two objection O-12 then escalates from minor to major.

**Decision needed.** Either:
- (a) Confirm a specific collaborator + their available 5-hour window. Name them.
- (b) Accept that we report uniqueness without IRR (single rater) and mark this as a limitation. Reduces strength of the human-validation claim.
- (c) Self-rate twice on a 2-week gap to establish intra-rater reliability instead — weaker but feasible solo.

## Q4. Uzzi null distribution: build the full ~2k arXiv corpus, or use a published Uzzi-z reference set?

**Why it matters.** Building the null costs ~$15 of GPT-4o facet-extraction calls on 2k abstracts. If a published Uzzi-style reference distribution for graph-ML exists, we can skip this. Literature scout didn't find one, but didn't search exhaustively.

**Decision needed.** Either:
- (a) Build the null ourselves (Phase 3 step 2). Cost: $15 + 1 day. Owned, reproducible.
- (b) Drop Uzzi z from secondary metrics. Saves $15 and 1 day. Reviewer-two attack surface widens slightly.

Recommend (a) unless budget gets tight after Phase 3.

## Q5. Lab agent model: stick with Claude-3.5-Sonnet, or use the latest model (Sonnet 4.6 / Opus 4.7) per current pricing?

**Why it matters.** The memo specifies Claude-3.5-Sonnet (2024-10-22). As of 2026-05-19 there are newer Claude models available with different pricing and behavior. Pinning to 3.5-Sonnet makes the paper *reproducible* but may not be the obvious modern choice for reviewers.

**Decision needed.** Either:
- (a) Stick with `claude-3-5-sonnet-20241022` as the memo specifies. Reproducible; well-known behavior; literature-comparable.
- (b) Use a newer Claude model (e.g., `claude-sonnet-4-6` or `claude-haiku-4-5`). More current; smaller per-call cost; less precedent in the diversity literature.

Recommend (a) for paper credibility; switching the lab model is an *ablation*, not the primary run.

## Q6. Workshop submission name: is "AgentCollapse" the right title, or does it overclaim?

**Why it matters.** Reviewer-two objection O-6 ("overclaiming"). "AgentCollapse" sounds catastrophic. The phenomenon we measure is best described as "diversity drift" or "convergence under federated retrieval." If novelty audit's verdict is medium-strong (it is), the bombastic name may attract reviewer hostility on the framing alone.

**Decision needed.** Either:
- (a) Keep "AgentCollapse" as the project codename; use a more measured title in the paper (e.g., "Measuring Diversity Drift in Federated Agent Research").
- (b) Use "AgentCollapse" throughout, including the paper title.

Recommend (a). Project-internal slug stays; paper title scopes more carefully.

## Out-of-scope / decided (do not re-litigate)

The following are decided by the canonical memo + audit docs and are not unresolved:

- Number of labs (4), rounds (10), ideas/round (5), seeds (3). — fixed.
- Facet schema (P, M, D, C). — fixed.
- Cross-vendor judge (Sonnet writes, GPT-4o judges). — fixed.
- Primary metric: facet entropy (MM-corrected) + facet Jaccard, paired bootstrap. — fixed.
- AgentRxiv repo is *not* a Week-1 dependency. — decided by feasibility audit.
- Mock pilot before any real-API run. — mandatory per CLAUDE.md.
