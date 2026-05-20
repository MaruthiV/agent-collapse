# Novelty Audit — AgentCollapse

**Verdict-first.** Brutally honest read of where AgentCollapse sits relative to closest published work.

## 1. Brutal verdict

**Novelty is MEDIUM, not strong.** Two recent papers already establish "LLMs reduce collective diversity in creative ideation" in the human+AI setting (Doshi & Hauser, *Science Advances* 2024; Anderson, Shah, Kreminski, C&C 2024). Multi-agent convergence is also already named (Liang et al., *Degeneration-of-Thought*, EMNLP 2024). The phenomenon-of-collective-homogenization is **not new**; the *setting* (fully-autonomous federated agent ecosystem with a shared preprint store, multi-round retrieval feedback, no human in the loop) is what is new, and only **if framed carefully**.

The single biggest hostile reading: *"You took Doshi-Hauser's collective-diversity-loss finding, removed the humans, ran AgentRxiv instead, and got the same result. That's an application, not a contribution."* This is the framing the paper must defeat.

## 2. Strongest non-novelty argument (steelman)

The closest published work, **Doshi & Hauser (2024)**, runs a randomized experiment with 293 human writers, half of whom receive AI ideation help. They find AI-assisted stories are individually more creative but **the collective set of stories is more similar to one another** — measured by embedding cosine similarity, which is mechanistically the *same* signal AgentCollapse calls "embedding diversity." **Their headline is functionally the AgentCollapse headline, in a different population.**

**Anderson, Shah, Kreminski (2024)** independently report the same direction in 36 participants using ChatGPT as a creativity support tool: "different users tended to produce less semantically distinct ideas with ChatGPT than with an alternative creativity support tool." Two independent papers, same finding, both pre-2026. Combined, they make the claim *"LLMs in the loop homogenize collective outputs"* a known result.

**Liang et al. (EMNLP 2024)** name the multi-agent version: *Degeneration-of-Thought* in multi-agent debate. They identify that LLM agents lose the ability to generate novel thoughts after iteration. That mechanism is exactly the one AgentCollapse predicts will operate under AgentRxiv-style federation.

**Shumailov et al. (Nature 2024)** prove the recursive-training version. *Recursion produces variance shrinkage* is the general theorem; AgentCollapse is one inference-time instance.

A skeptical reviewer can therefore say: known result × known mechanism × known phenomenon, applied to a slightly different protocol. No new theory, no new metric category, no new dataset of human consequence.

## 3. What survives the attack — the narrow novelty claim

The following four claims are defensible after the attack, in descending strength:

1. **Novel object of measurement.** No published study measures cross-round content-diversity collapse in a *fully autonomous, multi-lab, federated retrieval system*. Doshi-Hauser is single-session human+AI. Anderson is single-session human+AI. Liang is debate on a closed task, not open-ended ideation with a growing shared corpus. AI co-scientist (Gottweis et al., 2025) has a growing hypothesis pool but reports only intra-tournament Elo, not cross-round entropy with a matched no-share control. **AgentCollapse measures something no one has measured yet.**

2. **Novel methodological move: held-out frozen vocabulary.** The combination of (a) cross-vendor lab/judge models, (b) facet vocabulary frozen before the full run, (c) three orthogonal collapse signals (facet entropy + lineage entropy + Uzzi atypicality), and (d) cluster bootstrap on (seed, lab_id) — is not present together in any prior diversity paper we found. This is a methods contribution for diversity measurement in agent systems and is the right level for a workshop paper.

3. **Novel control structure.** The paired SHARED vs NO_SHARE design with identical seeds, identical decoding, identical prompts is the cleanest causal isolation of the *sharing protocol effect* — separating it from decoding randomness and from any model-specific drift. Doshi-Hauser's control is "no AI," which conflates "no AI" with "no shared substrate." AgentCollapse's control is "same AI, no sharing," which is sharper.

4. **Novel target: AgentRxiv as an audited system.** Auditing a specific, published, named agent system (AgentRxiv, Schmidgall & Moor 2025) is a concrete contribution distinct from establishing a general phenomenon. The paper that *audits* X is a different paper from the paper that *discovers* X-like things in general.

Numbers 1, 2, and 3 are the **methodological** contributions. Number 4 is the **applied** contribution. Together they support a workshop paper. They do not support a main-track-NeurIPS pitch.

## 4. Recommended public framing

**One-sentence pitch (use in abstract and intro):**

> "We present the first content-grounded measurement of diversity collapse in a fully autonomous federated multi-agent research system, isolating the sharing-protocol effect from decoding randomness via paired conditions and validating it against a frozen, held-out facet vocabulary."

**Claims the paper MUST make:**
- This extends collective-diversity-loss findings from human-LLM single-session ideation (Doshi-Hauser 2024; Anderson et al. 2024) to fully-autonomous federated agent ecosystems.
- This is a measurement contribution and a methodological contribution, not a theoretical one.
- The result, if it holds, says the *protocol* (not the model) is a lever.

**Claims the paper MUST AVOID:**
- "Diversity collapse in agent systems has never been studied." (Liang 2023 already named DoT in multi-agent settings.)
- "We discover collective homogenization from LLMs." (Doshi-Hauser already did, in humans.)
- "This is a new form of model collapse." (Shumailov's collapse is variance shrinkage under recursive training; ours is inference-time content homogenization. Different mechanism; do not conflate.)
- "Real federated science will collapse." (Massive overclaim from a 4-lab graph-ML ideation toy.)
- "Diversity metrics for agent systems did not exist." (Nova, AI co-scientist, and ResearchAgent all have one.)

## 5. Closest prior works, ranked

### 5.1 Doshi & Hauser (2024) — **highest threat**
- *Generative AI enhances individual creativity but reduces the collective diversity of novel content*, Science Advances 10(28):eadn5290.
- URL: https://www.science.org/doi/10.1126/sciadv.adn5290
- What it does: shows AI-assisted human writers produce stories that are individually more creative but collectively more similar to each other.
- Why it threatens: this **is** the headline result of AgentCollapse, in a different population.
- What AgentCollapse adds: removes the human; replaces single-session with multi-round retrieval feedback; isolates the protocol effect (their control is "no AI"; ours is "same AI, no sharing"); uses a frozen vocabulary to defang the embedding-similarity circularity their critics have raised.

### 5.2 Anderson, Shah, Kreminski (2024) — high threat
- *Homogenization Effects of Large Language Models on Human Creative Ideation*, Creativity & Cognition 2024.
- URL: https://arxiv.org/abs/2402.01536
- What it does: 36-participant user study finds ChatGPT users produce less semantically distinct ideas than users of an alternative creativity support tool.
- Why it threatens: independently corroborates Doshi-Hauser in a different population and task.
- What AgentCollapse adds: same as 5.1 — fully autonomous, multi-round, federated, content-grounded vocabulary instead of pairwise embedding similarity.

### 5.3 AgentRxiv (Schmidgall & Moor, 2025) — substrate, mild threat
- *AgentRxiv: Towards Collaborative Autonomous Research*, arXiv 2503.18102.
- URL: https://arxiv.org/abs/2503.18102; project page: https://agentrxiv.github.io/
- What it does: shared-preprint-server protocol gives federated lab agents an 11.4% relative gain on MATH-500 (single-lab+retrieval) and 13.7% (multi-lab sharing).
- Why it threatens: reviewer can argue diversity loss is "obvious flip side they didn't report" — they could plausibly run the AgentCollapse analysis themselves as a v2.
- What AgentCollapse adds: this IS the analysis. AgentRxiv reported gains, never measured diversity. We audit them on the dimension they ignored.

### 5.4 Towards an AI Co-Scientist (Gottweis et al., 2025) — medium threat
- *Towards an AI Co-Scientist*, arXiv 2502.18864 / DeepMind.
- URL: https://arxiv.org/abs/2502.18864
- What it does: Gemini-2.0-based multi-agent (Generation, Reflection, Ranking, Evolution, Proximity, Meta-review) that proposes biomedical hypotheses, scored by intra-system Elo tournament.
- Why it threatens: They explicitly try to measure novelty of generated hypotheses inside an evolving agent system — adjacent terrain.
- What AgentCollapse adds: their novelty signal is intra-tournament Elo (circular by construction — the system ranks its own outputs). We use a held-out frozen vocabulary and a no-share control. We measure cross-round collapse; they do not.

### 5.5 Nova (2024) — medium threat
- *Nova: An Iterative Planning and Search Approach to Enhance Novelty and Diversity of LLM Generated Ideas*, arXiv 2410.14255.
- URL: https://arxiv.org/abs/2410.14255
- What it does: explicitly optimizes for unique-idea count inside one ideation system.
- Why it threatens: reviewers will ask why our facet entropy improves over Nova's unique-idea-count.
- What AgentCollapse adds: Nova measures unique ideas within a single system; we measure entropy across a federated system over rounds with a matched control. Nova is also our **mitigation baseline** (`SHARED_DIVPROMPT` condition) — we benefit from positioning it as both a comparator and a mitigation reference.

### 5.6 Liang et al. (2024) — medium threat (conceptual)
- *Encouraging Divergent Thinking in LLMs through Multi-Agent Debate*, EMNLP 2024 / arXiv 2305.19118.
- URL: https://arxiv.org/abs/2305.19118
- What it does: names the *Degeneration-of-Thought (DoT)* problem in multi-agent debate — LLMs lose novelty after iteration.
- Why it threatens: the phenomenon name is already taken; the paper writes the obvious cite.
- What AgentCollapse adds: DoT is described in multi-agent debate on a closed task; we measure it in federated open-ended ideation with a growing shared retrieval corpus and provide a quantitative collapse curve, not a qualitative concept.

### 5.7 Shumailov et al. (2024) — distant prior
- *The Curse of Recursion: Training on Generated Data Makes Models Forget*, Nature 2024 / arXiv 2305.17493.
- URL: https://www.nature.com/articles/s41586-024-07566-y; https://arxiv.org/abs/2305.17493
- What it does: theoretical + empirical proof that recursive training on generated data shrinks variance.
- Why it threatens: provides the prior under which a reviewer says "of course agents collapse."
- What AgentCollapse adds: ours is inference-time, no retraining, no model parameter updates. Mechanism is distinct. We will cite the connection but not claim equivalence.

## 6. Recommended posture toward each threat

- **Doshi-Hauser, Anderson** — cite as direct intellectual ancestry. Explicitly state we extend their finding to the fully-autonomous federated setting. Do not pretend we found it first.
- **AgentRxiv** — frame as the audited system. Be respectful; the contribution is "first audit," not "AgentRxiv is bad."
- **AI co-scientist** — cite as adjacent system with a different novelty operationalization; criticize their novelty metric (tournament Elo) as circular.
- **Nova** — cite as both prior diversity work and the mitigation baseline.
- **Liang** — cite the DoT concept; differentiate by task (open-ended ideation vs debate-to-convergence).
- **Shumailov** — cite as the theoretical inspiration; differentiate sharply on training-time vs inference-time.

## 7. Bottom line

The novelty case is **defensible but not strong**. The paper must lead with what is *genuinely* new — the federated, multi-round, content-grounded, paired-control measurement — and explicitly position itself downstream of Doshi-Hauser and Anderson, not in competition with them. If reviewers feel the contribution is incremental, the venue choice (workshop, not main track) and the audit framing ("first audit of AgentRxiv on the dimension it ignored") absorb most of that hit.

If novelty audit revealed an *exact* duplicate (an "AgentRxiv diversity audit" already on arXiv), the project should be reframed. **We did not find one.** Closest is Doshi-Hauser, which is human+AI not all-agent. The gap is real but narrow.
