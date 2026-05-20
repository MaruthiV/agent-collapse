# Build Plan — AgentCollapse

Ordered, phase-by-phase from empty repo to workshop draft. Decisions herein incorporate `docs/feasibility_audit.md` (skip AgentRxiv, use the stub) and `docs/experiment_design_review.md` (4 conditions, 2400 outputs full).

## Architecture (target end-state)

```
agent-collapse/
  CLAUDE.md
  README.md
  pyproject.toml
  Makefile
  .env.example
  .claude/agents/{literature-scout, novelty-auditor, reviewer-two,
                   experiment-architect, metric-designer,
                   feasibility-engineer, implementation-planner}.md
  configs/
    default.yaml          # canonical, full-scale
    pilot.yaml            # 36-output real pilot
    mock.yaml             # mock pipeline
    facet_vocab.json      # FROZEN before full run
  prompts/
    lab_agent_prompt.md
    idea_generation_task.md
    facet_extraction_prompt.md
    diversity_mitigation_prompt.md
  src/
    agentcollapse/
      __init__.py
      config.py           # YAML loader, env loading
      io.py               # JSONL read/write, run manifests
      mock.py             # deterministic stubs for offline runs (no API)
      store.py            # SQLite preprint store
      retrieve.py         # cosine top-k over text-embedding-3-large
      labs.py             # lab agent call (anthropic SDK)
      facets.py           # facet extractor call (openai SDK)
      metrics.py          # entropy, Jaccard, lineage, Uzzi, bootstrap
      vocab.py            # facet-vocab construction & freeze
      run.py              # driver: conditions × seeds × labs × rounds
      plot.py             # collapse curves and tables
  scripts/
    run_mock_pilot.py
    run_real_pilot.py
    run_full.py
    analyze.py
    build_facet_vocab.py
    build_uzzi_null.py
  data/
    seed/                 # arXiv graph-ML abstracts for Uzzi null
    mock/
    pilot/
    full/
  results/
    figures/
    tables/
  tests/
    test_metrics.py       # entropy on uniform & delta; bootstrap shape
    test_store.py
    test_mock_pipeline.py # frozen-output hash
    test_io.py
  docs/                   # all the audit & spec docs
```

### Why this layout

- **`mock.py` first-class.** CLAUDE.md mandates mock-pilot-before-real; the mock module is not an afterthought.
- **`metrics.py` isolated.** Statistical correctness is the third-biggest risk per `feasibility_audit.md`. Unit-testable in isolation against known distributions.
- **`facets.py` isolated.** Vocabulary construction and facet extraction are the *biggest* risk per the feasibility audit. Quarantined module.
- **`run.py` is one file.** Resume-from-checkpoint logic is "skip any (condition, seed, lab, round) already in JSONL." No orchestration framework needed.

## Phase 0 — Repo setup (Day 0–1)

Artifacts: working `pyproject.toml`, all directories, `Makefile`, `.env.example`, CI green.

Tasks:
1. `pyproject.toml` with deps: `anthropic`, `openai`, `numpy`, `scipy`, `pandas`, `matplotlib`, `pyyaml`, `python-dotenv`, `pytest`. No FAISS — small enough for NumPy. No litellm — direct SDKs.
2. `Makefile` targets: `mock-pilot`, `real-pilot`, `full`, `analyze`, `figures`, `test`, `lint`.
3. `.env.example` listing `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`. Real `.env` is gitignored.
4. `tests/` skeletons that import-only — confirms package builds.
5. README pointing to `docs/research_memo.md` and CLAUDE.md.

**Exit gate.** `make test` passes (empty). `pip install -e .` works.

## Phase 1 — Mock pilot (Day 1–3)

Artifacts: `data/mock/outputs.jsonl`, a saved collapse-curve PNG, all unit tests green.

Tasks:
1. `mock.py` — deterministic synthetic ideas drawn from a tiny vocab. Two regimes: `flat_diversity` and `decaying_diversity` (synthetic ground truth where SHARED collapses with amplitude `collapse_amplitude` per `configs/default.yaml`).
2. `store.py` + `retrieve.py` working against `data/mock/preprint_store.sqlite`.
3. `metrics.py` — facet Jaccard, plug-in entropy, Miller-Madow corrected entropy, lineage entropy, cluster bootstrap. **Unit-tested.**
4. `io.py` — append-only JSONL writer; manifest writer; resume.
5. `run.py` driver wired with `--mock` flag that bypasses lab/facet calls and pulls from `mock.py`.
6. `plot.py` — collapse curve, lineage curve, bootstrap CI bands.
7. `tests/test_mock_pipeline.py` runs `make mock-pilot` and asserts: (a) JSONL has expected record count, (b) collapse-curve direction matches the synthetic ground truth, (c) bootstrap CI bracket is correct shape.

**Exit gate.** `make mock-pilot` runs end-to-end, **zero API calls**, prints "PASS" with the synthetic collapse signal recovered. The plot exists.

## Phase 2 — Tiny real-model pilot (Day 4–6)

Artifacts: `data/pilot/outputs.jsonl`, a pilot collapse curve.

Tasks:
1. `labs.py` — Anthropic SDK call with retry on JSON parse failure. Token counting + cost-per-call logged into JSONL.
2. `facets.py` — OpenAI SDK call with temperature 0; hash-keyed cache in `data/pilot/facet_cache.jsonl`.
3. `vocab.py` + `scripts/build_facet_vocab.py` — generate a pilot facet vocab from the first ~30 outputs + 50 arXiv graph-ML abstracts (manually curated). Vocab is **not yet frozen** at this stage — it is provisional.
4. Run `configs/pilot.yaml`: 1 seed × {SHARED, NO_SHARE} × 2 labs × 3 rounds × 3 ideas = **36 outputs**.
5. **Cost cap: $5.** Add a cost-watch in `run.py` that kills the run if cumulative spend exceeds the cap.
6. Manual inspection of 6 sampled outputs and their facets — confirm the facet extractor is not labeling everything `OTHER`.

**Exit gate.** The pilot collapse curve shows SHARED facet entropy at round 3 *lower* than NO_SHARE facet entropy at round 3 by any positive margin. If null → halt; re-engineer prompts; retry once; abandon if still null (memo §10).

## Phase 3 — Full experiment (Day 7–14)

Artifacts: `data/full/outputs.jsonl` (2400 records), `data/full/preprint_store.sqlite`.

Tasks:
1. **Freeze facet vocabulary.** Use pilot outputs + 200 graph-ML arXiv abstracts to construct the final vocabulary. Commit `configs/facet_vocab.json`. After this commit, no edits.
2. **Build Uzzi null distribution.** Run `scripts/build_uzzi_null.py` over ~2000 arXiv graph-ML abstracts (down-sampled from 5k per the feasibility audit's budget concern). Cost: ~$15.
3. Run `configs/default.yaml` — 4 conditions × 3 seeds × 4 labs × 10 rounds × 5 ideas. Run **one (condition, seed) at a time** so a crash loses ≤ 200 outputs. Resume support kicks in if a checkpoint already exists.
4. Cost alert at **$50 cumulative**, hard stop at **$200**.
5. After each (condition, seed) completes, archive its checkpoint slice and verify the JSONL is parseable.

**Exit gate.** 2400 records committed; cost ≤ $40 actual (per feasibility model's $24 base × 1.5 safety = $36 ceiling); JSONL integrity check passes.

## Phase 4 — Analysis (Day 14–18)

Artifacts: `results/figures/` (collapse curves, lineage, Uzzi histograms), `results/tables/` (CSV of effect sizes), `results/bootstrap_ci.json`.

Tasks:
1. Compute all primary and secondary metrics per (condition, seed, lab, round). Persist to `results/metrics.parquet`.
2. Cluster bootstrap (B=1000) on (seed, lab_id). Persist CIs.
3. Holm step-down across secondary metrics.
4. Judge-swap ablation: re-extract facets on a 200-output stratified subsample with Claude-3.5-Sonnet as judge. Recompute the primary metric on the subsample for both judges; report the sign-agreement rate.
5. Human-label pass: 100 stratified samples, 2 raters (Maruthi + collaborator). Compute Cohen's κ. Abort the human claim if κ < 0.6.
6. Generate figures: collapse curves (4 conditions overlaid), lineage curves (SHARED conditions only), Uzzi z histograms per condition, judge-swap scatter.
7. Sensitivity sweep: vocab size 16/32/64.

**Exit gate.** All five falsifiers from `docs/metrics_review.md` have been computed; the verdict on H1–H4 from `docs/project_objectives.md` is written down in plain English.

## Phase 5 — Paper draft (Day 18–28)

Artifacts: `docs/paper/main.tex`, `docs/paper/main.pdf` (or `main.md`), submission package.

Tasks:
1. Use the target-venue template (or NeurIPS workshop default).
2. Section order: Intro → Related (Doshi-Hauser, Anderson, AgentRxiv, AI co-scientist, Liang, Shumailov as the 6 must-cites) → Methods (frozen vocab + paired control + bootstrap) → Experiments (4 conditions) → Results (collapse curves + judge-swap + human IRR) → Limitations (graph-ML only, 4 labs, no ground-truth quality) → Conclusion.
3. Anonymize. Strip API keys. Hash names in run manifests.
4. Write the limitations section *first*. If a reviewer's primary objection isn't in limitations, it's a paper-killer.
5. Verify all citations have URLs and dates from the literature review.
6. **Internal review pass.** Run `.claude/agents/reviewer-two.md` against the draft.

**Exit gate.** Submittable PDF exists. Citations verified. Workshop deadline NOT YET CONFIRMED (NeurIPS Multi-Turn 2026 deadline still unverified per memo) — re-check before any actual submission.

## Phase 6 — Optional ablations (Week 5–6 if calendar allows)

- `k = 1, 3, 10` retrieval depth sweep.
- `N = 2 vs 4` labs.
- Cross-model lab-agent ablation (Haiku) on 1 seed only — sanity check.
- Real-task quality eval: 20 ideas blind-rated for plausibility by 1 graph-ML expert.

## Commands

```
make mock-pilot         # Phase 1 exit gate
make real-pilot         # Phase 2 exit gate
make full               # Phase 3 exit gate
make analyze            # Phase 4
make figures            # Phase 4
make test               # always
```

## Dependency DAG (which modules block which)

- `config.py`, `io.py`, `mock.py`, `metrics.py` — independent leaves; build in parallel.
- `store.py` blocks `retrieve.py`.
- `vocab.py` blocks `facets.py` blocks Phase 2.
- `labs.py` is independent of `store.py` for mock runs; in real runs `labs.py` reads from `store.py` outputs.
- `run.py` integrates everything; build last in Phase 1.
- `plot.py` and `analyze.py` block Phase 4 only.

## Testing strategy

- **Unit:** `metrics.py` on uniform distribution (max entropy), delta distribution (zero entropy), known Miller-Madow correction values, paired bootstrap with synthetic clusters.
- **Property:** bootstrap preserves cluster structure; entropy is monotone in support size for uniform; Jaccard ≤ 1.
- **Integration:** `make mock-pilot` produces a fixed-hash output (deterministic mock).
- **No API tests in CI.** All real-API tests are manual via `make real-pilot`.

## What can be parallelized

- Phase 1 mock pipeline + metrics tests can be built in parallel with prompt engineering tweaks.
- Uzzi null construction (Phase 3 step 2) can run in the background while the main experiment is launching (no dependency).
- Human-label pass (Phase 4 step 5) can start as soon as the first (SHARED, seed=11) and (NO_SHARE, seed=11) slices complete.

## Risk-driven schedule notes

- **AgentRxiv reproduction is NOT in this plan.** Per feasibility audit, the stub is faster and more controlled. AgentRxiv-as-robustness-check is a Phase 6 optional ablation only if time allows.
- **Facet vocab construction is the single biggest risk.** Spend Day 4–5 on it; do not start the full run until vocab is frozen.
- **Statistical analysis is the third-biggest risk.** Unit-test `metrics.py` on synthetic data before any real run.
- **Cost discipline:** hard caps on $5 (pilot) and $200 (full). Spend tracking written into JSONL per record.
