# Metrics Review — AgentCollapse

Every diversity metric in the memo, stress-tested. Decision per metric: **primary / secondary / drop**.

## Notation

For a round `t` of a `(condition, seed, lab)` run with `n_t` outputs, let:
- `f(o) = (P, M, D, C)` be the facet tuple from the held-out judge,
- `p_t^x` be the empirical distribution over labels of facet `x ∈ {P, M, D, C}`,
- `H(·)` denote Shannon entropy in nats (we convert to bits for plots).

## 1. Facet-Jaccard diversity

**Definition.** Per facet `x`, `J_t^x = |unique values of x in round t| / n_t`. Aggregate `J_t = mean_x J_t^x`.

**Compute.** Trivial.

**What it misses.** Insensitive to *frequency* — 1 dominant label + (n-1) singletons looks as diverse as a uniform distribution. Penalty when small `n_t`.

**Gameability.** Lab agent can hit a high score by inserting one unique facet label per output (e.g., always pick `OTHER`).

**Power at n=200 per condition.** Adequate for 15-point drops at the within-condition level. Bootstrap is needed.

**Reviewer attack surface.** "Jaccard doesn't capture skew."

**Recommendation.** **Co-primary** alongside facet entropy. Easy to explain; matches the memo's pre-registered threshold.

## 2. Facet entropy (Shannon plug-in)

**Definition.** `H_t^x = -Σ_l p_t^x(l) log p_t^x(l)`. Aggregate `H_t = Σ_x α_x · H_t^x` with `α_x` defaulting to uniform `1/4`.

**Compute.** One line of `scipy.stats.entropy`.

**What it misses.** Plug-in entropy is biased *downward* at small `n_t` — exactly the regime we care about.

**Gameability.** Same as Jaccard plus: spread is rewarded even when ideas are near-paraphrases that happen to land on different labels.

**Power.** With Miller-Madow correction (below), good detection at our scale.

**Reviewer attack surface.** "You report entropy on 5 outputs per (lab, round). The plug-in estimator is biased."

**Recommendation.** **Co-primary**, with Miller-Madow correction applied.

## 3. Miller-Madow bias correction

**Definition.** `H_MM = H_plug + (S - 1) / (2n)`, where `S` is the number of *observed* support points. From Miller (1955), elaborated by Madow.

**Compute.** Trivial add-on to plug-in.

**Why it matters here.** `n_t = ideas_per_round × labs = 5 × 4 = 20` per (condition, seed, round) at full scale. The plug-in bias at n=20 with ~10 support points is non-trivial (~0.2 nats). Correction defangs the "your entropy is biased" complaint.

**Gameability.** Same surface as plug-in.

**Recommendation.** **Primary correction layer.** Not a metric on its own; report both plug-in and MM-corrected values.

## 4. Lineage entropy

**Definition.** Construct the citation DAG from `retrieval_ids` in the JSONL. For each round `t > 0`, let `λ_t(o)` = the set of distinct ancestor-`idea_id`s of output `o` up to depth `t`. Compute the empirical distribution over *unordered ancestor sets* across round-`t` outputs; take Shannon entropy `L_t`.

**Edge cases.** Round 0 has no parents → `L_0 = 0` by convention (or `L_0` undefined; we report `L_t - L_1` instead). NO-SHARE condition has no retrieval edges → `L_t = 0` definitionally; *do not compute L on NO-SHARE*. Use lineage entropy only to study the SHARED conditions internally.

**Compute.** `networkx.descendants` over the constructed DAG; then `scipy.stats.entropy`.

**What it misses.** Doesn't measure *content* convergence, only structural convergence.

**Gameability.** Agent cites every retrieval; we get a single dense parent set; entropy collapses by construction.

**Reviewer attack surface.** "Lineage entropy is undefined." → Define it formally as above and pre-register the convention.

**Recommendation.** **Secondary.** Used to characterize the SHARED condition's citation graph; not for SHARED-vs-NO-SHARE comparison.

## 5. Embedding diversity (cosine)

**Definition.** Embed each `title + abstract` with `text-embedding-3-large`. Per round, `E_t = mean_{i<j}(1 - cos(e_i, e_j))`.

**Compute.** Cheap; ~$0.01 for the whole dataset.

**Circularity risk.** **High.** The lab model and the embedding model share priors; collapse in lab-output embedding space could be the model homogenizing along its own latent axes, not a genuine content effect.

**What it adds.** Legacy comparability with Padmakumar & He (ICLR 2024).

**Reviewer attack surface.** Already neutered by the memo: that's *why* facet entropy is primary.

**Recommendation.** **Secondary, supportive.** Report it; do not headline it.

## 6. Uzzi atypicality z

**Definition.** Following Uzzi, Mukherjee, Stringer, Jones (Science 2013): for each output with method `M = m` and dataset `D = d`, compute the observed (m, d) co-occurrence frequency. Build a null distribution by degree-preserving rewiring on a reference graph-ML corpus (~5k arXiv abstracts with facets extracted by the same judge). The atypicality z-score is `(observed - null_mean) / null_std`. The conventional cut is *median* z in the bottom 10th percentile vs the reference → "atypical combination."

**Compute.** Reference null distribution is precomputed once (~$30 of facet extraction calls — large; budget aware). Then per-output z-score is O(1).

**Feasibility blocker.** Building the null requires extracting facets on ~5k arXiv abstracts. At ~600+200 tokens × 5000 calls ≈ 4M tokens, GPT-4o cost ≈ $20 in + $50 out ≈ $30. **Within budget but only just.** Recommend down-sampling to 2k abstracts for first pass.

**Gameability.** Lab agent does not see the null and can't game it.

**Reviewer attack surface.** "Your null is from a different distribution than your agent outputs." Mitigate by reporting z relative to *prior-round* agent outputs as a secondary null.

**Recommendation.** **Secondary.** Strong because the lab agent cannot manipulate it.

## 7. Human-labeled facet uniqueness

**Definition.** Sample 100 outputs stratified by (condition, round). Two raters (Maruthi + collaborator) label whether each is "qualitatively distinct" from a random sibling within the same (condition, round). Inter-rater agreement Cohen's kappa. Per-condition uniqueness rate.

**Compute.** ~5 hours of human labor total.

**Reviewer attack surface.** "n=100 is small; raters know the condition." → Blind raters to condition (strip the condition tag from displayed records).

**Recommendation.** **Secondary, validation only.** Use to corroborate primary facet entropy. Pre-specify κ ≥ 0.6 as the IRR floor.

## 8. Bootstrap testing

**Procedure.**
1. Unit of analysis: one (seed, lab_id) cluster contributes one trajectory of `Δ_t = H_t^{SHARED} − H_t^{NO_SHARE}` across rounds.
2. For each bootstrap iteration b = 1..1000:
   - Resample clusters with replacement.
   - Recompute `Δ_K` (round-K difference of differences).
3. Report the 95% percentile CI on `Δ_K`.
4. Reject H0: `Δ_K ≤ 0` if the lower CI bound > 0.

**Pairing.** Because seeds are matched across conditions, the unit `(seed, lab_id)` is naturally paired. Cluster bootstrap respects within-cluster correlation across rounds.

**Multiple comparisons.** 4 secondary metrics × 1 primary contrast → apply Holm step-down at α=0.05.

**Recommendation.** **Required.** Pre-register B=1000, cluster=(seed, lab_id), α=0.05.

## Recommended metric stack

| Role | Metric | Notes |
|---|---|---|
| Primary | Facet entropy (Miller-Madow corrected) | Memo's pre-registered headline; bias-corrected. |
| Primary | Facet-Jaccard diversity | Memo's stated primary; easy to explain. |
| Secondary | Lineage entropy | SHARED-only characterization. |
| Secondary | Uzzi atypicality z | Lab-agent cannot game. |
| Secondary | Embedding cosine diversity | Legacy comparability; circularity-flagged. |
| Validation | Human IRR uniqueness (n=100, κ ≥ 0.6) | Corroborates primary. |
| Inference | Cluster bootstrap (B=1000) | Required for any claim. |

## Anti-circularity argument

The most likely reviewer attack is: "the lab model and the judge model share latent structure; collapse on the judge's facet labels is collapse in their shared embedding space, not genuine content collapse."

Defense, in order of strength:

1. **Held-out judge.** Lab agent = Claude-3.5-Sonnet (Anthropic). Facet extractor = GPT-4o (OpenAI). Different vendors, different training corpora. Latent-space overlap is not zero but is not 1.
2. **Frozen vocabulary.** Facet labels are drawn from a pre-pilot vocabulary, frozen before the full run. The judge cannot "drift" its vocabulary in response to lab outputs.
3. **Judge-swap ablation.** Re-extract facets on a 200-output subsample with Claude-3.5-Sonnet as the extractor. Pre-register the qualitative direction (SHARED < NO_SHARE) must survive.
4. **Three orthogonal metrics.** Facet entropy, lineage entropy, Uzzi z draw on different signals. If all three move together, the joint claim is much harder to attack as judge-bias.
5. **Human IRR validation.** If Cohen's κ ≥ 0.6 between Maruthi + collaborator on uniqueness, and human uniqueness rate tracks facet entropy direction, the judge-bias story is largely closed.

## Falsification table

| Metric | Outcome that falsifies H1 (collapse) |
|---|---|
| Facet entropy MM | `Δ_K = H_K^{SHARED} − H_K^{NO_SHARE} ≥ 0` with 95% CI crossing 0. |
| Facet Jaccard | SHARED drop − NO_SHARE drop < 15 pts. |
| Lineage entropy | SHARED lineage entropy *increases* across rounds. |
| Uzzi z | SHARED z does not become more *typical* over rounds. |
| Embedding diversity | SHARED cosine diversity stable across rounds. |
| Human IRR uniqueness | κ < 0.6, or labels orthogonal to facet-entropy direction. |

If 4 of 6 fail → headline result killed. Report honestly.

## Risky / dropped metrics

- **Perplexity of outputs.** Not informative for diversity; not measured.
- **Token-level n-gram overlap.** Highly gameable by paraphrase; dropped.
- **Self-BLEU.** Same problem; dropped.
- **Cluster count of embeddings.** Depends on arbitrary `k`; dropped in favor of mean pairwise cosine.

## Sources

- Miller (1955), *Note on the bias of information estimates*. Information Theory in Psychology. Plug-in entropy bias correction.
- Madow (1948), *On the limiting distributions of estimates based on samples from finite universes*. AMS.
- Uzzi, Mukherjee, Stringer, Jones (2013), *Atypical combinations and scientific impact*, Science 342, 468–472. https://www.science.org/doi/10.1126/science.1240474
- Shumailov et al. (2024), *The Curse of Recursion*, Nature. https://www.nature.com/articles/s41586-024-07566-y
- Padmakumar & He (2024), *Does Writing with Language Models Reduce Content Diversity?*, ICLR. https://arxiv.org/abs/2309.05196
