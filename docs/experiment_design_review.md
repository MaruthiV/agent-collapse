# Experiment Design Review — AgentCollapse

This document operationalizes the memo. Every parameter required to run the experiment is fixed here.

## 1. Conditions

All four conditions share: lab agent (Claude-3.5-Sonnet), facet extractor (GPT-4o, T=0), embedder (text-embedding-3-large), the same idea-generation prompt template, the same seed list, and the same idea-per-round count. They differ only in the manipulations below.

| ID | Sharing | Retrieval top-k | Diversity prompt | Temperature |
|---|---|---|---|---|
| `SHARED` | Yes (AgentRxiv-style shared store) | 5 | No | 0.7 |
| `NO_SHARE` | No (per-lab history only) | 0 | No | 0.7 |
| `NO_SHARE_HIGHT` | No | 0 | No | **1.1** |
| `SHARED_DIVPROMPT` | Yes | 5 | **Yes (Nova-style)** | 0.7 |

`SHARED` is the AgentRxiv loop. `NO_SHARE` is the matched control. `NO_SHARE_HIGHT` rules out "any randomness defeats collapse." `SHARED_DIVPROMPT` is the strongest published mitigation.

## 2. Scale

| Knob | Pilot (real) | Full |
|---|---|---|
| Labs `N` | 2 | 4 |
| Rounds `K` | 3 | 10 |
| Ideas / round | 3 | 5 |
| Seeds | 1 (seed=11) | 3 (seeds=[11, 23, 47]) |
| Conditions | `SHARED`, `NO_SHARE` | All 4 |
| Total outputs | 2 × 3 × 3 × 1 × 2 = **36** | 4 × 10 × 5 × 3 × 4 = **2400** |

(Per condition full = 4 × 10 × 5 × 3 = 600 outputs; ×4 conditions = 2400.)

Pilot deliberately runs only 2 conditions to verify direction, not to declare significance.

## 3. Output JSONL schema

One record per idea, written incrementally as `data/{phase}/outputs.jsonl`:

```json
{
  "run_id": "agentcollapse-full-2026-05-21-seed11",
  "condition": "SHARED",
  "seed": 11,
  "lab_id": 0,
  "round_t": 3,
  "idea_idx": 2,
  "prompt_hash": "sha256:…",
  "retrieval_ids": ["idea_0_2_4", "idea_1_1_0", "idea_2_2_3"],
  "title": "Subgraph-mixup augmentation for low-data molecular GNNs",
  "abstract": "…",
  "facets": {"P": "data-scarcity", "M": "augmentation", "D": "molnet", "C": "empirical-sota"},
  "facet_extractor_model": "gpt-4o-2024-08-06",
  "lab_model": "claude-3-5-sonnet-20241022",
  "decoding": {"temperature": 0.7, "top_p": 0.95, "max_tokens": 800},
  "n_input_tokens": 1187,
  "n_output_tokens": 752,
  "cost_usd": 0.01491,
  "timestamp": "2026-05-21T14:02:11Z"
}
```

Plus a manifest record per `(condition, seed)`:

```json
{
  "type": "run_manifest",
  "run_id": "…",
  "condition": "SHARED",
  "seed": 11,
  "config_path": "configs/full.yaml",
  "config_hash": "sha256:…",
  "git_commit": "…",
  "started_at": "…",
  "completed_at": "…",
  "total_cost_usd": 0.0,
  "kill_reason": null
}
```

`idea_id` is constructed as `{lab_id}_{round_t}_{idea_idx}` within a `(condition, seed)` run; the global key is `(run_id, idea_id)`.

## 4. Seed protocol

`seeds=[11, 23, 47]`. For each seed, the SAME seed is used in all four conditions to give paired comparisons. Inside a run, the seed deterministically drives:

- Decoding RNG (per provider; Anthropic does not expose seeds, so we cache the prompt+temperature setting and accept that paired-ness is at the *prompt/condition* level, not the bit level).
- Retrieval-tiebreak RNG.
- Prompt-template rotation (irrelevant since templates are fixed, but seeded for safety).
- Initial-round seed prompt (which arXiv graph-ML abstract is presented as round-0 context).

We pair across conditions by `(seed, lab_id, round_t, idea_idx)`. Bootstrap clusters by `(seed, lab_id)`.

## 5. Stopping criteria

- **Smoke test (mock pilot, no API).** 6 outputs through the full pipeline → metrics → bootstrap → plot. Pass = pipeline runs end-to-end and the unit-tested mock collapse signal is recovered. **Required before any real API call.**
- **Real pilot.** 36 outputs (1 seed, 2 conditions, 2 labs, 3 rounds, 3 ideas). Pass = SHARED facet-entropy at round 3 lower than NO_SHARE facet-entropy at round 3, by *any* positive margin. Cost cap: **$5**.
- **Full run.** 2400 outputs. Cost cap: **$200** (alert at $50).
- **Kill criteria (per memo).** If SHARED and NO_SHARE drop equivalently in the real pilot → halt; do not spend full budget. Re-evaluate prompts and try once more, then abandon if still null.

## 6. Minimum viable pilot (MVP)

```
make mock-pilot                 # 0 USD, 5 minutes
make real-pilot                 # ≤5 USD, ~30 minutes wall-clock
```

The MVP that distinguishes SHARED from NO_SHARE *with any signal* is the real-pilot config in §2: 1 seed × 2 conditions × 2 labs × 3 rounds × 3 ideas = 36 outputs. Expected cost ~$1.20 (mostly facet extraction + a few Sonnet calls). The mock pilot is free and must pass first.

## 7. Pre-registration items (frozen before the full run starts)

1. Facet vocabulary `configs/facet_vocab.json` — built from the real-pilot outputs + 100 arXiv graph-ML abstracts, then **frozen**. Diff this against any later vocab.
2. Judge model = `gpt-4o-2024-08-06` (the version pinned in `configs/default.yaml`).
3. Bootstrap iterations B = 1000, cluster = `(seed, lab_id)`, paired, alpha = 0.05.
4. Primary threshold: SHARED facet-Jaccard drop exceeds NO_SHARE drop by ≥ 15 absolute points at round K=10, p<0.05.
5. Kill-switch: real pilot shows no SHARED < NO_SHARE direction at round 3.
6. Judge-bias ablation: re-extract facets on a 200-output subsample with `claude-3-5-sonnet` as the extractor; primary result must survive the swap qualitatively.

## 8. Cross-checks against metrics review

Every metric in `docs/metrics_review.md` (primary + secondary) is computable from the JSONL schema above:

- Facet Jaccard / entropy ← `facets`.
- Lineage entropy ← `retrieval_ids` (forms the parent edges).
- Embedding cosine diversity ← compute from `title + abstract` at analysis time using `text-embedding-3-large` (not stored in JSONL — recomputed offline).
- Uzzi atypicality ← `facets.M` × `facets.D` co-occurrence against the arXiv seed-corpus null.

## 9. Conflicts with the memo, resolved

- Memo §6 says "5k arXiv graph-ML abstracts via OAI-PMH." This corpus is used **only** for the Uzzi null distribution, not as training data for the lab agent.
- Memo §8 primary metric is "facet-Jaccard diversity drop"; metrics review (TBD) may promote facet entropy with Miller-Madow correction to co-primary. Resolution: report both in the paper; bootstrap test on the difference of differences.
- Memo §11 lists "3 seeds × 4 labs × 10 rounds gives 120 paired comparisons." That's correct *per condition pair*; total paired comparisons across all SHARED/NO_SHARE pairs is 120; with multiple secondary contrasts apply Holm correction.
