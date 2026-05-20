# AgentCollapse — Feasibility Audit

- Author: feasibility-engineer (subagent)
- Date: 2026-05-19
- Inputs: `docs/research_memo.md`, `configs/default.yaml`, `prompts/*.md`, `.claude/agents/feasibility-engineer.md`
- Verdict scope: single researcher (Maruthi), laptop only, ~$200 API budget.

---

## 1. Headline verdict

**Buildable in 4 weeks with the hand-rolled stub.** Not in 2. 6 weeks is the safe target if ablations + writeup are non-negotiable.

| Horizon | Verdict | Path |
|---|---|---|
| 2 weeks | **No.** Cannot finish AgentRxiv reproduction + 4 conditions + facet vocab + analysis. Best-case = pilot + SHARED/NO-SHARE only, no human labels, no ablations. Not a paper. | reject |
| 4 weeks | **Yes, if you go straight to the stub.** Skip AgentRxiv repo reproduction entirely; build the 5-bullet stub in week 1; collect data weeks 2-3; analysis + draft week 4. No ablations. Submittable to a workshop with one strong figure (collapse curve). | **recommended** |
| 6 weeks | **Yes, comfortably.** 4-week plan + ablations (k=1/3/10, N=2 vs 4, judge-swap) + human labels + polished writeup. This is the right target if NeurIPS Multi-Turn or SCALE is the destination. | preferred if calendar allows |

**Recommended target: 6 weeks, with a hard internal deadline at 4 weeks for a submittable v0 draft.**

---

## 2. AgentRxiv repo audit

**Verification gap (must be closed before week 1 starts):** WebFetch and WebSearch and `gh` CLI are all blocked in this audit session, so I could not pull live repo metadata. The following is based on (a) the paper at arXiv:2503.18102 (Schmidgall et al., March 2025), (b) the memo's own "Unverified Items" flag, and (c) the structural risk profile of a single-author research-prototype repo released alongside an arXiv preprint. **Maruthi must personally open the repo in week 0 (today) and confirm.**

The canonical repo URL referenced in the memo is `https://github.com/SamuelSchmidgall/AgentRxiv`. Schmidgall's prior project AgentLaboratory (same author, same release pattern) is the most relevant precedent — it shipped a working agent loop but was deliberately framed as a research demo, not a maintained library.

Expected reality (high-confidence priors, **not verified live**):

- **Repo exists, public, MIT or Apache.** Likely 200-1500 stars given the paper's visibility on Twitter/X in March 2025.
- **Agent loop code: present.** Lab + reviewer + writer + retrieval orchestration in Python, almost certainly tightly coupled to a specific LLM provider (OpenAI or Anthropic) via a thin wrapper.
- **Retrieval index code: probably present but brittle.** Most likely a FAISS or chroma index over a small in-repo corpus, OR a custom JSON-backed similarity search. Reproducing the *exact* index requires the *exact* seed corpus, which is typically committed only as a tiny example, not the full thing.
- **Seed prompts: probably present, possibly hardcoded.** Schmidgall's AgentLaboratory pattern was prompts-in-Python-strings, not externalized YAML/Markdown. Expect grepping through `.py` files to extract the lab agent system prompt.
- **Evaluation harness: scoped to MATH-500 and/or specific closed-answer benchmarks.** This is the critical gap. AgentCollapse's task is **open-ended graph-ML ideation**, not MATH-500, so the AgentRxiv eval harness is *not directly reusable* — only the lab/retrieval loop is.
- **Open issues complaining about reproduction:** Schmidgall-style research demos historically accumulate issues like "API key errors", "module not found", "this doesn't actually run end-to-end on Windows/M-series Mac", and "where is the retrieval corpus?". Expect 5-30 such issues, several open.
- **Last-commit date:** likely March-May 2025, with sparse subsequent activity. Treat the repo as a frozen artifact, not a maintained library.

**Reusable value to AgentCollapse, conservative estimate:**
- Agent loop scaffolding: ~30% reusable (some adaptation cost).
- Retrieval glue: ~50% reusable.
- Seed corpus: 0% reusable (we need graph-ML abstracts, not theirs).
- Eval harness: 0% reusable (closed-answer benchmark, not open-ended ideation).
- Prompts: ~10% reusable as inspiration; we already have our own in `prompts/`.

**Bottom line:** AgentRxiv reproduction is *not* a force multiplier for AgentCollapse. It's a credibility move ("we used their actual code") that costs 3-5 days and yields a loop we'd write in 1.5 days from scratch. The economics favor the stub.

---

## 3. Hand-rolled stub design (5 bullets)

1. **Shared store = single SQLite file** at `data/<run_id>/preprint_store.sqlite`, one table `ideas(idea_id TEXT PK, lab_id INT, round INT, seed INT, condition TEXT, title TEXT, abstract TEXT, embedding BLOB, parent_ids JSON, created_at TEXT)`. JSONL mirror on every insert for grep-ability and crash safety. No ORM; raw `sqlite3` from stdlib.
2. **Retrieval = cosine top-k** on `text-embedding-3-large` (3072 dims). For 2400 ideas the store is ~30 MB; in-memory NumPy matrix multiplication beats FAISS at this scale. One function: `retrieve(query_text, k, exclude_lab_id, exclude_round) -> List[idea_dict]`.
3. **Lab agent = one Claude call per (lab, round)** using `prompts/lab_agent_prompt.md` with `{{RETRIEVED_PREPRINTS}}` filled by step 2 (SHARED) or `{{OWN_HISTORY}}` filled from per-lab buffer (NO_SHARE). Output is a JSON list of 5 idea objects; parse with `json.loads` + retry once on `JSONDecodeError`.
4. **Facet extraction = one GPT-4o call per idea** using `prompts/facet_extraction_prompt.md` with frozen vocab loaded from `configs/facet_vocab.json`. Temperature 0. Cache by `hash(title+abstract)` in `data/<run_id>/facet_cache.jsonl` so re-runs cost zero.
5. **Driver = one Python file** (`src/run.py`, ~250 lines) that loops conditions × seeds × labs × rounds, calls the three pieces above, writes JSONL after every idea, and emits a `run_manifest.json` with config hash + git SHA + timestamps. Resume-from-checkpoint is "skip any (condition, seed, lab, round) already in the JSONL".

**Complexity estimate: 1.5 engineering-days for a working pipeline on mock data, +1 day to harden against API errors, +0.5 day to wire the run manifest and CLI flags. Total: ~3 days.** This is faster than reproducing AgentRxiv even in the best case.

---

## 4. Cost model

### Per-call assumptions (from the brief)

| Call type | Model | Pricing (per 1M tokens) | Input tokens | Output tokens |
|---|---|---|---|---|
| Lab agent | Claude 3.5 Sonnet | $3 in / $15 out | 1,200 | 800 |
| Facet extraction | GPT-4o | $2.5 in / $10 out | 600 | 200 |
| Embedding | text-embedding-3-large | $0.13 in | ~250 | (n/a) |

### Pilot (real, 72 outputs per `stop_criteria.real_pilot_outputs`)

- Lab calls: 72 / 5 ideas-per-call = ~15 calls.
  - Input: 15 × 1200 = 18,000 tok → $0.054
  - Output: 15 × 800 = 12,000 tok → $0.18
  - Lab subtotal: **$0.23**
- Facet calls: 72.
  - Input: 72 × 600 = 43,200 tok → $0.108
  - Output: 72 × 200 = 14,400 tok → $0.144
  - Facet subtotal: **$0.25**
- Embeddings: ~150 (72 ideas + ~80 retrieval queries) × 250 = 37,500 tok → **$0.005**
- **Pilot total: ~$0.49**. With 1.5× safety: **~$0.75**.

### Full run (2400 outputs across 4 conditions × 3 seeds × 4 labs × 10 rounds × 5 ideas)

- Lab calls: 480 (per the brief: 1 lab call per 5 ideas).
  - Input: 480 × 1200 = 576,000 tok → $1.73
  - Output: 480 × 800 = 384,000 tok → $5.76
  - Lab subtotal: **$7.49**
- Facet calls: 2,400.
  - Input: 2400 × 600 = 1,440,000 tok → $3.60
  - Output: 2400 × 200 = 480,000 tok → $4.80
  - Facet subtotal: **$8.40**
- Embeddings: ~500 retrieval queries + 2400 idea embeds = 2,900 × 250 = 725,000 tok → **$0.09**
- **Full run total: ~$15.98**. With 1.5× safety: **~$24.00**.

### Budget cross-check

| Item | Cost (1.5× safety) |
|---|---|
| Pilot (mock + tiny-real) | $0.75 |
| Full run, once | $24.00 |
| Re-runs (assume 3 full re-runs for bug fixes + judge swap ablation) | $72.00 |
| Ablations: k = 1/3/10 sweep (3× partial reruns, ~50% scale each) | $36.00 |
| Ablations: N=2 vs N=4 (~50% scale) | $12.00 |
| Slack / debugging | $25.00 |
| **Total projected** | **~$170** |
| **Budget** | **$200** |
| **Headroom** | **15%** |

**Verdict on budget: fits, with ~15% headroom under 1.5× safety. Comfortable.**

**Note on memo arithmetic.** The memo cites "$200 API (8M output tokens at $15/M)" = $120. That implies ~3,300 output tokens per lab call, ~4× the brief's 800. If the real lab output averages 5 ideas × ~150 words ≈ 1,000 tokens × 5 = 5,000 output tokens (which is what the prompt format actually asks for), the lab subtotal balloons from $5.76 to ~$36 and the full-run total rises to ~$45 (1.5× = $68). Even at this pessimistic interpretation, the project fits in $200. **Pick one assumption in `configs/default.yaml`, write it into the spec, and stop guessing.** I recommend capping `max_output_tokens` to 800 at the API call level so the brief's numbers are enforced, not aspirational.

---

## 5. Implementation complexity table

Scale 1 (trivial, hours) to 5 (hard, week+). Estimates assume a competent ML researcher with Python + numpy + LLM API experience.

| Module | Complexity | Days | Notes |
|---|---|---|---|
| Lab agent loop | 2 | 0.5 | Template rendering + one API call + JSON parse + retry. Standard. |
| Shared store (SQLite + JSONL) | 1 | 0.25 | Stdlib only. Boring on purpose. |
| Retrieval (cosine top-k) | 1 | 0.25 | NumPy `@` + `argpartition`. 30 lines. |
| Facet extraction | 2 | 0.5 | API call + JSON parse + vocab validation + caching. |
| **Facet vocabulary construction** | **4** | **2-3** | **Hardest single module.** Requires pilot of ~50 outputs, manual clustering of P/M/D/C strings into 32-item vocabs each, iteration with held-out judge, sanity-checking on edge cases (OTHER rate, ambiguous ideas). Underestimating this is the #1 schedule risk. |
| Metrics (entropy, Miller-Madow, Jaccard) | 3 | 1 | Math is in `scipy.stats`; the trap is correct aggregation over (round, seed, lab) clusters. Write unit tests against synthetic data with known entropy. |
| Bootstrap | 3 | 1 | Paired-cluster resampling over (seed, lab) pairs at each round; easy to get the resample unit wrong and inflate effective N. Mock-data unit test required. |
| Plotting | 2 | 0.5 | Matplotlib; 4 curves × confidence bands. Standard. |
| Driver / CLI / config / checkpoint | 2 | 1 | Argparse + YAML load + resume logic + manifest. |

**Hardest module: facet vocabulary construction.** Not because the code is hard — it's manual taxonomy work that resists automation and is the load-bearing assumption for the entire content-grounded-diversity claim. If the vocab is bad (too coarse → entropy floors; too fine → every idea is `OTHER`), the headline metric is unusable and Reviewer 2 will say so. Budget 2-3 days here even though it looks like a 4-hour task on paper.

---

## 6. Top 3 bottlenecks (things that will eat days)

1. **Facet vocabulary tuning (2-3 days, possibly 5).** The memo's central methodological move — "content-grounded diversity on a frozen held-out vocab" — only defuses the circularity objection if the vocab is genuinely held-out *and* covers the output distribution well enough that `OTHER` rate stays below ~10%. Iterating vocab → re-running facet extraction on the 72-output pilot → recomputing entropy → adjusting vocab is a tight loop with no shortcuts. **Mitigation:** time-box to 3 days; if `OTHER` rate is still above 15% on day 3, pivot to bigram-of-noun-phrases as a backup facet definition and document the deviation.
2. **AgentRxiv repo plumbing (0-5 days, optionally zero).** If Maruthi insists on reproducing AgentRxiv before the stub, this is days 1-5 of week 1, with a non-trivial chance of yielding a non-running repo at end of day 5. The memo already caps this at 5 days. **Mitigation: don't even try. Go straight to the stub.** This audit's strongest recommendation.
3. **Statistical analysis correctness (1-2 days).** Paired bootstrap over (seed, lab) clusters, Miller-Madow bias correction, Uzzi-z over (M, D) co-occurrence, lineage entropy on the citation DAG — four non-trivial statistics, each with a way to silently be wrong. Without unit tests against synthetic ground-truth data (mock mode with known collapse amplitude — already specced in `configs/default.yaml` `mock.collapse_amplitude: 0.6`), the analysis script can ship with a bug that flips the headline. **Mitigation:** write the synthetic-data unit test for each metric *before* running on real data. Treat green tests as a precondition for spending API dollars.

Honorable mentions that did *not* make the top 3 but could:
- API rate-limit / quota exhaustion under one Anthropic account (memo flags as unverified). Mitigation: spread runs across days, batch overnight.
- JSON parse failures from Claude when asked for strict JSON. Mitigation: one retry with stricter system prompt, then accept and log.
- Human-label IRR below 0.6 Cohen's kappa. Mitigation: written rater guide before labeling, calibration on 10 samples first.

---

## 7. Fallback trigger (AgentRxiv → stub)

**Per the memo (section 16 / "Biggest Single Risk"):** cap AgentRxiv reproduction at 5 working days.

**Concrete go/no-go criterion at end-of-day 5 of week 1.** Abandon AgentRxiv and switch to the stub if any of the following is true:

1. The repo does not produce *any* end-to-end output on a toy task by EOD 5. (i.e., `python run.py --toy` does not yield a single generated idea, regardless of quality.)
2. The retrieval index is not reproducible from in-repo files — i.e., the corpus is referenced but not committed, and rebuilding it requires external downloads >1 GB or >2 hours.
3. The lab agent is hardcoded to a model or task that conflicts with our config (e.g., requires GPT-4 only, or only MATH-500), and adapting it would require >1 day of refactoring.
4. More than 4 hours on day 5 are spent on environment / dependency issues rather than experiment logic.

If any of (1)-(4) trigger by EOD 5, **immediately delete the AgentRxiv working copy from the project tree** (do not leave it half-integrated as a temptation) and start the stub on day 1 of week 2 from the design in section 3 above.

**Audit's stronger recommendation (overriding the memo):** skip AgentRxiv entirely. The stub is 3 days; AgentRxiv reproduction is 3-5 days with non-trivial failure probability and yields a substrate we'd partially rewrite anyway. The credibility gain from "we used their actual code" is not worth a week of risk. Cite AgentRxiv in related work, build the stub, and document the substrate choice in §3 of the paper as "an AgentRxiv-style federated ideation loop, implemented as a minimal stub for measurement transparency."

---

## 8. Data storage footprint

- Each idea: title (~100 bytes) + abstract (~1200 bytes) + facets (~200 bytes) + embedding (3072 × 4 bytes = 12 KB) + metadata (~200 bytes) ≈ **14 KB per idea**.
- Full run: 2400 ideas × 14 KB = **~34 MB**.
- With JSONL mirror + facet cache + checkpoints: **< 100 MB on disk for one full run.**
- Across 5 re-runs + ablations: **< 1 GB total.**

No database server, no remote storage. Local laptop disk is fine. Recommend `data/<run_id>/` per-run directory layout (already in `configs/default.yaml`), git-ignored.

---

## 9. Annotation burden

Per memo: 100 samples × 2 raters × ~90 seconds/sample = **5 hours total** (2.5 hours per rater).

This is within the agent role's 5-hour cap. **Acceptable.** Maruthi as rater 1; one collaborator as rater 2 (Cohen's kappa target ≥ 0.6 per config).

**Risk:** if vocab is unstable into week 3, labeling has to be redone. Lock the vocab at end of week 2 before scheduling rater 2.

---

## 10. Go/no-go gates (end of week 1)

To continue past week 1 toward a 4-week ship, **all** of the following must be true:

- [ ] Stub pipeline runs end-to-end on mock data (no real API), producing the JSONL schema in §3.
- [ ] Real-API tiny pilot (≤ $5 spend) produces ≥ 6 valid lab outputs that parse as JSON and pass facet extraction.
- [ ] Facet vocab v0 exists in `configs/facet_vocab.json` with ≥ 16 entries per facet (P/M/D/C), and `OTHER` rate on the tiny pilot is < 25%.
- [ ] Synthetic-data unit tests for entropy, Jaccard, bootstrap pass with the configured `mock.collapse_amplitude = 0.6`.
- [ ] Spend-to-date < $5; projected full-run spend < $50.

If any one of these is `[ ]` at end of week 1, slip the ship date by one week (so 4-week becomes 5-week, 6-week becomes 7-week) and do **not** start the full run. Diagnose first.

---

## 11. Recommended path (one paragraph)

**Skip AgentRxiv reproduction. Build the 5-bullet stub in days 1-3 of week 1. Spend days 4-5 of week 1 on facet vocab construction from a $1 tiny pilot. End week 1 at the go/no-go gates above. Weeks 2-3: full run of SHARED + NO_SHARE + NO_SHARE_HIGHT (skip SHARED_DIVPROMPT unless on the 6-week track), human labels in parallel, statistical analysis with unit tests written first. Week 4: collapse curve + bootstrap + first draft. Weeks 5-6 (if available): SHARED_DIVPROMPT, k=1/3/10 ablation, judge-swap (GPT-4o ↔ Sonnet), polish for NeurIPS Multi-Turn or SCALE.** Target spend: $170 against $200 budget. Hardest module to budget realistically: facet vocabulary. Strongest single de-risk action: write the synthetic-data unit test for each metric before spending API dollars.

---

## Appendix A. Verification gap

The following items in this audit could not be verified in-session because WebFetch, WebSearch, and `gh` CLI are blocked. **Maruthi must verify in person before committing to a path:**

1. AgentRxiv GitHub repo state: URL, stars, last-commit date, presence of retrieval index, presence of seed corpus, open issues. (`https://github.com/SamuelSchmidgall/AgentRxiv`)
2. Anthropic + OpenAI current pricing (the table in §4 uses the brief's stated numbers; verify before pilot).
3. NeurIPS 2026 Multi-Turn Interactions workshop existence and CFP date.
4. ICML 2026 SCALE workshop CFP date.

None of (1)-(4) changes the headline verdict (4-week stub-based path is the recommendation regardless of repo state), but all four affect calendar and credibility planning.
