# Closest Prior Work — AgentCollapse

Top published works that overlap with AgentCollapse, ordered by how much they shrink the contribution. Each entry: what they already do, what AgentCollapse still adds, and a verdict (Strong / Medium / Weak) on AgentCollapse's novelty *given that paper*.

## 1. Doshi & Hauser (2024) — *Science Advances*

- **Title.** Generative AI enhances individual creativity but reduces the collective diversity of novel content.
- **Venue.** Science Advances 10(28):eadn5290. https://www.science.org/doi/10.1126/sciadv.adn5290
- **Already does.** Randomized experiment with 293 human writers and 600 evaluators. Half the writers get AI ideation seeds. AI-assisted stories rated as more creative individually but found to be *more semantically similar to each other* — i.e., collective diversity drops.
- **AgentCollapse adds.** Removes the human entirely; replaces single-session co-writing with multi-round retrieval feedback; uses a paired *same-AI, no-sharing* control rather than a *no-AI* control; uses a held-out frozen vocabulary instead of raw embedding similarity (defends against the "embedding circularity" critique that has been levied against this paper).
- **Novelty given this paper.** **Medium.** Phenomenon overlap is high. Setting and method are different.

## 2. Anderson, Shah, Kreminski (2024) — Creativity & Cognition

- **Title.** Homogenization Effects of Large Language Models on Human Creative Ideation.
- **Venue.** Proceedings of the 16th C&C, ACM 2024. https://arxiv.org/abs/2402.01536
- **Already does.** 36-participant comparative user study. Users of ChatGPT produced *less semantically distinct ideas across users* than users of an alternative creativity support tool. Independently corroborates Doshi-Hauser in a different population and task.
- **AgentCollapse adds.** Same delta as §1. Fully autonomous agents, multi-round, federated retrieval, paired control, frozen vocabulary.
- **Novelty given this paper.** **Medium.** This is the secondary intellectual ancestor; cite directly.

## 3. AgentRxiv (Schmidgall & Moor, 2025) — arXiv

- **Title.** AgentRxiv: Towards Collaborative Autonomous Research.
- **Venue.** arXiv 2503.18102, March 2025. https://arxiv.org/abs/2503.18102; project page https://agentrxiv.github.io/
- **Already does.** Defines the shared-preprint-server federated agent protocol. Reports 11.4% relative gain on MATH-500 (with prior research access) and 13.7% with multi-lab sharing, plus 3.3% mean gain on other benchmarks.
- **AgentCollapse adds.** Audits this exact protocol on diversity — the dimension the original paper does not report. AgentRxiv is the system; AgentCollapse is the measurement *of* the system.
- **Novelty given this paper.** **Strong.** Their paper is the substrate, not a competing measurement. They left this analysis unreported.

## 4. AI Co-Scientist (Gottweis et al., 2025) — arXiv / DeepMind

- **Title.** Towards an AI Co-Scientist.
- **Venue.** arXiv 2502.18864, February 2025. https://arxiv.org/abs/2502.18864
- **Already does.** Gemini-2.0-based multi-agent system (Generation, Reflection, Ranking, Evolution, Proximity, Meta-review) for biomedical hypothesis generation. Uses an Elo tournament inside the system to rank hypotheses by novelty/promise. Has an Evolution loop that recursively conditions on the growing hypothesis pool.
- **AgentCollapse adds.** Their novelty metric is intra-system Elo — circular by construction (the system ranks its own outputs). AgentCollapse uses a *held-out cross-vendor judge* on a *frozen vocabulary* with a *matched no-share control* — three things their setup lacks. We measure cross-round collapse; they do not.
- **Novelty given this paper.** **Medium.** Adjacent system with adjacent metric. We differ on metric quality and on having a control.

## 5. Nova (2024) — arXiv

- **Title.** Nova: An Iterative Planning and Search Approach to Enhance Novelty and Diversity of LLM Generated Ideas.
- **Venue.** arXiv 2410.14255. https://arxiv.org/abs/2410.14255
- **Already does.** Optimizes for unique-idea count *inside* a single LLM ideation system. Reports unique-idea curves.
- **AgentCollapse adds.** Cross-lab federated setting (multi-agent, not single-system); diversity *measurement* across rounds rather than unique-idea-count *optimization*; matched no-share control. Nova is also our `SHARED_DIVPROMPT` mitigation baseline.
- **Novelty given this paper.** **Strong (different question).** Nova asks "how to maximize unique ideas in one system." We ask "does federation cause collapse, and does diversity prompting recover?" Different question, but Nova's metric is the obvious reviewer comparator.

## 6. Liang et al. (2024) — EMNLP

- **Title.** Encouraging Divergent Thinking in LLMs through Multi-Agent Debate.
- **Venue.** EMNLP 2024 / arXiv 2305.19118. https://arxiv.org/abs/2305.19118
- **Already does.** Defines the *Degeneration-of-Thought* (DoT) problem — LLMs in multi-agent debate lose ability to generate novel thoughts after iteration. Proposes a tit-for-tat debate framework.
- **AgentCollapse adds.** DoT is concept-level in debate on closed tasks. AgentCollapse quantifies an analogous phenomenon in *federated open-ended ideation with a growing shared retrieval corpus* and produces a collapse *curve* rather than a concept.
- **Novelty given this paper.** **Strong on metric, weak on concept.** The concept of multi-agent convergence is already named.

## 7. Shumailov et al. (2024) — *Nature*

- **Title.** The Curse of Recursion: Training on Generated Data Makes Models Forget.
- **Venue.** Nature 2024 / arXiv 2305.17493. https://www.nature.com/articles/s41586-024-07566-y; https://arxiv.org/abs/2305.17493
- **Already does.** Proves theoretically and empirically that recursive training on generated data produces variance shrinkage.
- **AgentCollapse adds.** Inference-time, no parameter updates, retrieval-based recursion, agent-protocol-level intervention. Different mechanism, same family.
- **Novelty given this paper.** **Strong on mechanism, weak on phenomenon framing.** We get tagged "model collapse for agents" whether we want it or not — must explicitly differentiate.

## 8. Padmakumar & He (2024) — ICLR

- **Title.** Does Writing with Language Models Reduce Content Diversity?
- **Venue.** ICLR 2024 / arXiv 2309.05196. https://arxiv.org/abs/2309.05196
- **Already does.** Single-user co-writing diversity drop. Predecessor to Doshi-Hauser.
- **AgentCollapse adds.** Same delta as §1 §2.
- **Novelty given this paper.** **Medium.** Cite as the earliest precedent.

## 9. ResearchAgent (Baek et al., 2024) — arXiv

- **Title.** ResearchAgent: Iterative Research Idea Generation over Scientific Literature with LLMs.
- **Venue.** arXiv 2404.07738. https://arxiv.org/abs/2404.07738
- **Already does.** Iterative agent ideation with reviewing-agent feedback. Uses LLM-rubric novelty scores.
- **AgentCollapse adds.** Federated multi-lab loop; cross-vendor judge; cross-round entropy curve with matched no-share control.
- **Novelty given this paper.** **Strong.** Single pipeline, single LLM, no federation, no diversity audit.

## 10. The AI Scientist (Lu et al., Sakana 2024) and v2 (Yamada et al., 2025) — arXiv

- **Title (v1).** The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery. https://arxiv.org/abs/2408.06292
- **Title (v2).** The AI Scientist-v2: Workshop-Level Automated Scientific Discovery via Agentic Tree Search. https://arxiv.org/abs/2504.08066 *(spot-check ID before citing — flagged low-confidence by literature scout)*
- **Already does.** End-to-end ideation → experiment → paper pipeline. v2 iterates on prior outputs.
- **AgentCollapse adds.** No federation in either; no diversity audit; no matched control. They are sibling pipelines, not direct competitors.
- **Novelty given this paper.** **Strong.** Different question entirely.

## Aggregate novelty assessment

Across §1–§10:
- **Phenomenon novelty:** weak. LLM-driven collective homogenization is published (Doshi-Hauser, Anderson, Padmakumar-He).
- **Setting novelty:** strong. Fully autonomous, multi-lab, federated retrieval, multi-round — no published work covers this combination.
- **Method novelty:** medium. Frozen vocabulary + cross-vendor judge + three orthogonal metrics + cluster bootstrap is a defensible new combination, even if each piece exists.
- **Target novelty:** strong. Auditing AgentRxiv specifically is novel because it is a recent, named system without a prior audit.

**Net: medium-strong novelty for a workshop paper, medium-weak for a main-track submission. Workshop is the right level.**
