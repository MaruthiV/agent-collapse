# AgentCollapse Literature Review

**Author:** literature-scout agent
**Date:** 2026-05-19
**Status:** Compiled from training-corpus knowledge (cutoff January 2026). **WebSearch and WebFetch were denied for this session**, so every URL below is marked `(unverified)` unless explicitly noted. The arXiv IDs and venues are reproduced from training memory and should be spot-checked before citation in the paper. Items I am less than ~80% confident on are flagged with an extra `(low-confidence)` tag.

---

## 1. AgentRxiv (the substrate)

- **AgentRxiv: Towards Collaborative Autonomous Research** — Schmidgall & Moor et al., arXiv preprint, 2025. https://arxiv.org/abs/2503.18102 (unverified)
  - Contribution: Introduces a shared preprint server that lets multiple autonomous "lab" agents publish and retrieve each other's papers; claims ~11.4% relative improvement on MATH-500 (and gains on MMLU-Pro, GPQA, MedQA) when agents can read each other's prior outputs vs an isolated baseline.
  - Relevance: **Substrate.** This is exactly the federated-with-shared-store protocol AgentCollapse re-runs and asks "does it homogenize?" — the paper reports performance gains but, to my knowledge, no diversity or content-drift analysis across rounds.
  - Limitation/gap: Reports only accuracy on closed-answer benchmarks; no diversity, novelty, or facet-level analysis across rounds; no NO-SHARE-with-matched-decoding control with paired statistics.
- **AgentLaboratory: Using LLM Agents as Research Assistants** — Schmidgall et al., arXiv 2025. https://arxiv.org/abs/2501.04227 (unverified)
  - Contribution: Multi-stage LLM "research lab" pipeline (lit review -> experiment plan -> code -> report) that predates AgentRxiv and is the per-lab unit AgentRxiv composes.
  - Relevance: Background/substrate dependency — clarifies what one "lab" inside AgentRxiv actually does end-to-end.
  - Limitation/gap: Single-lab; no inter-lab sharing, no diversity tracking.
- **AgentRxiv public repository** — GitHub, 2025. https://github.com/SamuelSchmidgall/AgentRxiv (unverified, low-confidence)
  - Contribution: Reference implementation of the preprint-server + retrieval loop used in the paper.
  - Relevance: Substrate; planned Week-1 clone target in the research memo.
  - Limitation/gap: Repo reproducibility (retrieval index, seed control) is itself listed as the biggest single risk in the memo — needs hands-on validation.

## 2. AI co-scientist (Google, 2025)

- **Towards an AI Co-Scientist** — Gottweis, Natarajan, et al., Google Research technical report / arXiv, 2025. https://arxiv.org/abs/2502.18864 (unverified)
  - Contribution: Multi-agent Gemini-2.0-based system with Generation, Reflection, Ranking, Evolution, Proximity, and Meta-review agents that proposes biomedical research hypotheses; validated wet-lab on drug repurposing and AML targets.
  - Relevance: **Closest-prior-work threat (mild).** It is the most prominent federated-agent science system as of 2025 and explicitly includes an "Evolution" loop over a growing pool of hypotheses — i.e., recursive conditioning on prior agent outputs. It reports an Elo-style novelty score but, to my knowledge, does not measure cross-round homogenization with a no-share control.
  - Limitation/gap: Novelty measured via tournament Elo over self-generated pool (circular by construction); biomed only; no protocol-ablation control comparing share vs no-share.

## 3. IRIS (interactive research interface)

- **IRIS: Interactive Research Ideation System for Accelerating Scientific Discovery** — Pu et al., arXiv 2025. https://arxiv.org/abs/2504.16728 (unverified, low-confidence)
  - Contribution: Human-in-the-loop multi-agent UI for research ideation with Monte-Carlo-tree-style refinement of ideas; user study reports improved idea quality vs ChatGPT baseline.
  - Relevance: Background/adjacent — uses iterative agent refinement on ideas (a possible homogenization vector) but with a human in the loop, so not a fully autonomous federated system; useful as a non-AgentRxiv comparator if scope expands.
  - Limitation/gap: Single-user, single-session; no across-session diversity measurement; not federated.
- **IRIS: LLM-Assisted Static Analysis for Detecting Security Vulnerabilities** — Li et al., arXiv 2024 (NAME COLLISION). https://arxiv.org/abs/2405.17238 (unverified)
  - Contribution: Unrelated codebase-security tool sharing the IRIS name.
  - Relevance: Disambiguation only — do not cite for AgentCollapse.
  - Limitation/gap: N/A.

## 4. Autonomous research agents

- **The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery** — Lu et al., Sakana AI, arXiv 2024. https://arxiv.org/abs/2408.06292 (unverified)
  - Contribution: End-to-end pipeline (ideation -> code -> experiments -> paper -> automated reviewer) that produces ML workshop-style papers for ~$15 each.
  - Relevance: **Closest-prior-work threat.** Could be reused as the per-lab unit instead of AgentLaboratory; their followup ("AI Scientist v2", 2025) iterates on prior generations and is therefore a sibling system to AgentRxiv. They do not report cross-run homogenization with a no-share control.
  - Limitation/gap: Single-pipeline; no federated sharing; novelty check is a self-similarity LLM judge (subject to the embedding-circularity objection).
- **The AI Scientist-v2: Workshop-Level Automated Scientific Discovery via Agentic Tree Search** — Yamada, Lu, et al., Sakana AI, arXiv 2025. https://arxiv.org/abs/2504.08066 (unverified, low-confidence)
  - Contribution: Tree-search refinement over experiment plans; a v2 paper was accepted to an ICLR 2025 workshop.
  - Relevance: Background; reinforces that recursive refinement is now the default mode in agent science.
  - Limitation/gap: Same as v1 — no diversity audit.
- **MLE-bench: Evaluating Machine Learning Agents on Machine Learning Engineering** — Chan et al., OpenAI, arXiv 2024 / ICLR 2025. https://arxiv.org/abs/2410.07095 (unverified)
  - Contribution: 75 Kaggle competitions as a benchmark for autonomous ML engineering agents.
  - Relevance: Metric/benchmark background — possible secondary task for AgentCollapse if reviewers demand a closed-answer comparator alongside ideation.
  - Limitation/gap: Closed-answer (medal rate); cannot measure idea diversity.
- **ResearchAgent: Iterative Research Idea Generation over Scientific Literature with LLMs** — Baek et al., arXiv 2024. https://arxiv.org/abs/2404.07738 (unverified)
  - Contribution: LLM agent that generates research ideas, methods, and experiment designs from a seed paper, refined by reviewing-agent feedback.
  - Relevance: **Closest-prior-work threat.** Same "agents iterate on each other's ideas" loop AgentCollapse studies; reports novelty/clarity/significance scores by LLM judges. Does not report cross-round diversity collapse or run a no-share control.
  - Limitation/gap: Novelty via LLM rubric scoring (circular); single-pipeline; no federated sharing.
- **Aviary: Training Language Agents on Challenging Scientific Tasks** — Skarlinski et al., FutureHouse, arXiv 2024. https://arxiv.org/abs/2412.21154 (unverified)
  - Contribution: Gymnasium-style environments for scientific language agents (PaperQA, etc.).
  - Relevance: Background — adjacent agent-science infrastructure; not a direct threat.
  - Limitation/gap: Task-completion benchmark, no diversity metric.
- **ChemCrow: Augmenting Large Language Models with Chemistry Tools** — Bran et al., Nature Machine Intelligence 2024. https://arxiv.org/abs/2304.05376 (unverified)
  - Contribution: GPT-4 + 18 chemistry tools that plans and executes chemistry tasks.
  - Relevance: Background — single-agent science; cited under topic 11 (scientific discovery agents).
  - Limitation/gap: Single-agent; no federation, no diversity tracking.
- **LAB-Bench: Measuring Capabilities of Language Models for Biology Research** — Laurent et al., FutureHouse, arXiv 2024. https://arxiv.org/abs/2407.10362 (unverified)
  - Contribution: Closed-answer benchmark for biology-research capabilities of LLMs (LitQA2, ProtocolQA, etc.).
  - Relevance: Background; closed-answer comparator only.
  - Limitation/gap: No open-ended ideation, no diversity.

## 5. Multi-agent LLM collaboration

- **Improving Factuality and Reasoning in Language Models through Multiagent Debate** — Du, Li, Torralba, Tenenbaum, Mordatch, ICML 2024. https://arxiv.org/abs/2305.14325 (unverified)
  - Contribution: Multiple LLM instances debate and converge on answers, improving factuality and reasoning.
  - Relevance: Mechanism-relevant — debate is a known *convergence* pressure between agents and is a direct theoretical reason to expect homogenization in any multi-agent setting, including AgentRxiv-style sharing.
  - Limitation/gap: Convergence is treated as a feature, not measured as a diversity-loss bug.
- **Society of Mind: A Multi-Agent LLM Framework for Mathematical Reasoning** (Chen et al., arXiv 2023/2024). https://arxiv.org/abs/2305.17066 (unverified, low-confidence — title/ID may be wrong)
  - Contribution: Society-of-mind style multi-agent reasoning.
  - Relevance: Background.
  - Limitation/gap: Closed reasoning task; no diversity metric.
- **Encouraging Divergent Thinking in Large Language Models through Multi-Agent Debate** — Liang et al., EMNLP 2024. https://arxiv.org/abs/2305.19118 (unverified)
  - Contribution: Adds an explicit "devil's advocate" pressure to multi-agent debate to combat premature convergence ("Degeneration-of-Thought" / DoT).
  - Relevance: **Direct mechanistic precedent.** They name and partially measure the convergence pathology AgentCollapse is auditing, but in a single-task debate setting, not a federated-research-store setting, and without a content-grounded facet entropy.
  - Limitation/gap: DoT measured by accuracy-on-hard-tasks, not by content-facet entropy across many rounds with paired controls.
- **AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation** — Wu et al., Microsoft, arXiv 2023 / ICLR 2024 workshop. https://arxiv.org/abs/2308.08155 (unverified)
  - Contribution: Framework for orchestrating multiple LLM agents in conversation.
  - Relevance: Background tooling; not a measurement paper.
  - Limitation/gap: No diversity analysis.
- **MetaGPT: Meta Programming for a Multi-Agent Collaborative Framework** — Hong et al., ICLR 2024. https://arxiv.org/abs/2308.00352 (unverified)
  - Contribution: Software-company-style multi-agent SOPs for code generation.
  - Relevance: Background; demonstrates the multi-agent-with-shared-artifacts pattern in code.
  - Limitation/gap: Single project; no cross-run diversity.

## 6. Model collapse / recursive generated data

- **The Curse of Recursion: Training on Generated Data Makes Models Forget** — Shumailov, Shumaylov, Zhao, Gal, Papernot, Anderson, Anderson; arXiv 2023; published as **"AI models collapse when trained on recursively generated data,"** *Nature* 631, 2024. https://arxiv.org/abs/2305.17493 (unverified)
  - Contribution: Proves and empirically demonstrates that LMs/VAEs/GMMs trained iteratively on their own outputs lose the tails of the data distribution ("model collapse").
  - Relevance: **Theoretical anchor.** AgentCollapse explicitly imports the variance-shrinkage prediction at inference/protocol level rather than training level — this is the paper the headline framing leans on.
  - Limitation/gap: Training-time only; says nothing about inference-time agent ecosystems or retrieval-mediated sharing.
- **Self-Consuming Generative Models Go MAD** — Alemohammad, Casco-Rodriguez, Luzi, Humayun, Babaei, LeJeune, Siahkoohi, Baraniuk; ICLR 2024. https://arxiv.org/abs/2307.01850 (unverified)
  - Contribution: Defines Model Autophagy Disorder (MAD) for image generators trained on their own outputs and characterizes how sampling bias and fresh-data injection control collapse.
  - Relevance: Theoretical anchor #2 — establishes that the fresh-data rate is the control knob, which justifies AgentCollapse's no-share (=fresh-only) vs share (=autophagy) design.
  - Limitation/gap: Image domain; training, not federated inference.
- **On the Stability of Iterative Retraining of Generative Models on Their Own Data** — Bertrand, Bose, Duplessis, Jiralerspong, Gidel; ICLR 2024. https://arxiv.org/abs/2310.00429 (unverified)
  - Contribution: Theoretical conditions (mixture of real + synthetic above a threshold) under which iterative self-training is stable.
  - Relevance: Predicts that the SHARED condition will collapse unless the seed corpus injection rate exceeds a threshold; gives a knob for future ablations.
  - Limitation/gap: Pure-training analysis; no agent/protocol equivalent.
- **Is Model Collapse Inevitable? Breaking the Curse of Recursion by Accumulating Real and Synthetic Data** — Gerstgrasser et al., COLM 2024. https://arxiv.org/abs/2404.01413 (unverified)
  - Contribution: Shows that *accumulating* (not replacing) data avoids collapse.
  - Relevance: Suggests a likely mitigation for AgentCollapse — keep the original seed corpus in retrieval forever — and motivates a future "accumulate vs replace" ablation.
  - Limitation/gap: Training-time; no agent/protocol formulation.

## 7. LLM diversity and homogenization

- **Does Writing with Language Models Reduce Content Diversity?** — Padmakumar & He, ICLR 2024. https://arxiv.org/abs/2309.05196 (unverified)
  - Contribution: Co-writing study showing that writing with InstructGPT (but not base GPT-3) reduces lexical and content diversity across authors.
  - Relevance: **Methodological template** AgentCollapse is generalizing from single-user co-writing to federated agent labs; their content-divergence metric is a direct ancestor of our facet-entropy metric.
  - Limitation/gap: Single user, single round, no federation, no recursive loop.
- **Homogenization Effects of Large Language Models on Human Creative Ideation** — Anderson, Shah, Kreminski, C&C 2024. https://arxiv.org/abs/2402.01536 (unverified, low-confidence on arXiv ID)
  - Contribution: Users brainstorming with ChatGPT produce more semantically similar ideas to each other than users brainstorming alone.
  - Relevance: **Closest-prior-work threat.** Same hypothesis (LLMs homogenize ideation across actors) in the human-LLM-pair setting. AgentCollapse extends to the all-agent federated setting with a temporal collapse curve and content facets instead of semantic similarity.
  - Limitation/gap: Humans + single LLM, no agent-to-agent loop, no temporal multi-round dynamics, similarity-based metric.
- **Generative AI Enhances Individual Creativity but Reduces the Collective Diversity of Novel Content** — Doshi & Hauser, Science Advances 2024. https://www.science.org/doi/10.1126/sciadv.adn5290 (unverified)
  - Contribution: Story-writing study: LLM assistance raises individual creativity scores but compresses the collective distribution of stories.
  - Relevance: **Closest-prior-work threat.** Provides the canonical "individual up, collective down" finding AgentCollapse predicts at the agent-ecosystem level.
  - Limitation/gap: Humans, stories, no federation, no recursion.
- **Quantifying the Narrative Flow of Imagined versus Autobiographical Stories** / **AI Reduces Diversity of Decisions** (Liu, Sap et al.) — adjacent results, citations uncertain. (unverified, low-confidence)
  - Contribution: Various downstream papers replicate the diversity-loss finding for decisions and narratives.
  - Relevance: Background reinforcement.
  - Limitation/gap: Same scope limits as Doshi & Hauser.

## 8. Writing-with-LLMs diversity studies

(Substantial overlap with topic 7; listed here are co-writing-specific works.)

- **CoAuthor: Designing a Human-AI Collaborative Writing Dataset** — Lee, Liang, Yang, CHI 2022. https://arxiv.org/abs/2201.06796 (unverified)
  - Contribution: Dataset + framework for studying GPT-3-assisted creative writing.
  - Relevance: Background — the dataset Padmakumar & He build on.
  - Limitation/gap: No diversity headline.
- **The Impact of Generative AI on Creative Worker Output Diversity** — various follow-ups 2024-2025. (unverified, low-confidence — cannot pin a single canonical citation from memory)
  - Contribution: Replicates Doshi & Hauser in marketing copy, code comments, scientific abstracts.
  - Relevance: Background reinforcement that LLM exposure compresses output distributions.
  - Limitation/gap: Same as above.
- **Why Does ChatGPT "Delve" So Much? Exploring the Sources of Lexical Overrepresentation in LLM Writing** — Juzek & Ward, arXiv 2024. https://arxiv.org/abs/2412.11385 (unverified, low-confidence)
  - Contribution: Documents stylometric homogenization caused by widespread LLM use in scientific writing.
  - Relevance: Background — homogenization is already empirically visible at scale in human-authored scientific text.
  - Limitation/gap: Lexical/stylometric, not idea-level.

## 9. Open-ended ideation benchmarks

- **Nova: An Iterative Planning and Search Approach to Enhance Novelty and Diversity of LLM Generated Ideas** — arXiv 2024. https://arxiv.org/abs/2410.14255 (unverified)
  - Contribution: Iterative planning + retrieval to maximize unique-idea count produced by a single LLM ideation system; reports large gains on unique-idea-count metric.
  - Relevance: **Closest-prior-work threat AND mitigation baseline.** Nova explicitly optimizes for diversity and is the "strong mitigation baseline" referenced in the research memo (Section 7). It is intra-system, not cross-federated, so AgentCollapse remains the federation-level question.
  - Limitation/gap: Unique-idea count is measured inside one system on one task; no cross-lab/cross-round federated collapse curve.
- **Can LLMs Generate Novel Research Ideas? A Large-Scale Human Study with 100+ NLP Researchers** — Si, Yang, Hashimoto, ICLR 2025. https://arxiv.org/abs/2409.04109 (unverified)
  - Contribution: Human experts judge LLM-generated NLP ideas more *novel* than human-generated ones but slightly less feasible.
  - Relevance: **Closest-prior-work threat.** Largest existing human evaluation of LLM research ideation; if reviewers ask "are agent ideas even novel to start with," this is the reference. Does not study federated dynamics over rounds.
  - Limitation/gap: Single-shot generation, single LLM (Claude-3.5), no federation, no recursion.
- **IdeaBench: Benchmarking Large Language Models for Research Idea Generation** — Guo et al., arXiv 2024. https://arxiv.org/abs/2411.02429 (unverified, low-confidence)
  - Contribution: Benchmark with held-out target papers for measuring research-idea generation quality.
  - Relevance: Possible auxiliary benchmark; tangential to diversity.
  - Limitation/gap: Quality-only, not diversity-over-rounds.
- **ResearchAgent** — see topic 4.

## 10. Agent evaluation frameworks (diversity-aware)

- **GAIA: A Benchmark for General AI Assistants** — Mialon et al., Meta, ICLR 2024. https://arxiv.org/abs/2311.12983 (unverified)
  - Contribution: General-assistant benchmark for tool-using agents.
  - Relevance: Background — closed-answer; no diversity component.
  - Limitation/gap: No diversity component.
- **AgentBench: Evaluating LLMs as Agents** — Liu et al., ICLR 2024. https://arxiv.org/abs/2308.03688 (unverified)
  - Contribution: Multi-environment agent benchmark.
  - Relevance: Background.
  - Limitation/gap: No diversity component.
- **Discovery-Bench / DiscoveryWorld** — Jansen et al., arXiv 2024. https://arxiv.org/abs/2406.06769 (unverified, low-confidence on ID)
  - Contribution: Benchmark/environment for scientific-discovery agents.
  - Relevance: Possible auxiliary task; no diversity metric.
  - Limitation/gap: Task-completion only.
- No widely cited *diversity-of-agent-outputs* benchmark appears to exist as of January 2026. This is itself a positioning point: AgentCollapse can credibly claim to be filling that gap.

## 11. Scientific discovery agents

- **Augmenting Large Language Models with Chemistry Tools (ChemCrow)** — Bran, Cox, Schilter, Baldassari, Smit, White, *Nature Machine Intelligence* 2024. https://arxiv.org/abs/2304.05376 (unverified)
  - Contribution: GPT-4 + 18 chemistry tools that autonomously plans and executes chemistry tasks; expert-evaluated.
  - Relevance: Background — single-agent science prototype; not a federation threat.
  - Limitation/gap: Single-agent; no federation.
- **Autonomous Chemical Research with Large Language Models** — Boiko, MacKnight, Kline, Gomes, *Nature* 624, 2023. https://www.nature.com/articles/s41586-023-06792-0 (unverified)
  - Contribution: "Coscientist" — GPT-4-driven autonomous chemistry agent that planned, coded, and ran reactions on real lab hardware.
  - Relevance: Background — early autonomous-science demonstration; not federated.
  - Limitation/gap: Single agent; no diversity tracking; no federation.
- **The AI Scientist / AI Scientist-v2** — Lu et al., Yamada et al., Sakana AI, 2024-2025. See topic 4.
  - Relevance: Closest-prior-work threat for the per-lab unit AgentCollapse uses.
- **Towards an AI Co-Scientist** — Gottweis et al., Google, 2025. See topic 2.
  - Relevance: Closest-prior-work threat for the federated-agent science angle.
- **Virtual Lab: AI Agents Design New SARS-CoV-2 Nanobodies with Experimental Validation** — Swanson, Wu, Bulaong, Pak, Zou, bioRxiv 2024. https://www.biorxiv.org/content/10.1101/2024.11.11.623004 (unverified)
  - Contribution: Multi-agent "virtual lab" with PI + specialist agents that designed nanobodies; wet-lab validated.
  - Relevance: Background; another federated-agent science exemplar without diversity tracking.
  - Limitation/gap: No diversity audit; single discovery task.

## 12. Novelty auditing

- **Atypical Combinations and Scientific Impact** — Uzzi, Mukherjee, Stringer, Jones, *Science* 342, 2013. https://www.science.org/doi/10.1126/science.1240474 (unverified)
  - Contribution: Atypicality z-score on the *journal-pair co-citation* distribution; high-impact papers are mostly conventional with a tail of atypical pairs ("median conventional, tail novel").
  - Relevance: **Metric source.** AgentCollapse's secondary collapse signal is Uzzi-style atypicality z on facet (Method, Dataset) co-occurrence — a direct adaptation of this paper.
  - Limitation/gap: Defined on citation networks of real papers; needs careful adaptation to agent-generated artifacts with sparse citation graphs.
- **The Wisdom of Polarized Crowds** / **Surprise! Measuring novelty as expectation violation** — Shi & Evans, *Nature Human Behaviour* 2023; Foster, Rzhetsky, Evans, *American Sociological Review* 2015. (unverified, low-confidence; titles paraphrased)
  - Contribution: Information-theoretic novelty measures over scientific concept networks (surprise / expected co-occurrence).
  - Relevance: Metric source / secondary novelty signal.
  - Limitation/gap: Designed for large bibliometric corpora; small-N agent-output settings may give noisy estimates.
- **Quantifying the Novelty of Scientific Publications: A Lexical-Based Approach Using Web-of-Science** — Arts, Hou, Gomez, *Research Policy* 2021. (unverified, low-confidence)
  - Contribution: First-time-co-occurrence-of-keyword-pairs as a novelty proxy.
  - Relevance: Background metric — close cousin of facet-Jaccard.
  - Limitation/gap: Needs a large reference corpus; not obviously applicable to 200-output AgentCollapse runs without careful design.
- **Retrieval-based novelty / AI Scientist novelty check** — Lu et al. 2024 (topic 4) ship a Semantic-Scholar-based retrieval check; AI Scientist-v2 and ResearchAgent re-use the pattern.
  - Contribution: Use retrieval-similarity against a held-out scientific corpus as a "novelty filter."
  - Relevance: **Closest-prior-work threat for the metric.** AgentCollapse must clearly differentiate facet-entropy + Uzzi-z from a retrieval-similarity novelty check (which is what these agent papers already do).
  - Limitation/gap: Retrieval similarity is a per-idea-vs-corpus check, not a federation-level diversity-over-rounds curve.

---

## Synthesis: where AgentCollapse sits in the landscape

- **The protocol** AgentCollapse audits (a federated set of agent labs sharing a retrieval store) is currently the hottest substrate in agent-science: AgentRxiv (2025), AI co-scientist (2025), AI Scientist-v2 (2025), Virtual Lab (2024) all instantiate variants. None of them measure diversity collapse across rounds with a paired no-share control.
- **The theoretical lineage** is settled and citeable: Shumailov-Nature-2024 + Alemohammad-MAD + Bertrand-stability give a clean variance-shrinkage prediction; AgentCollapse imports that prediction from training-time to inference-time agent ecosystems, which appears to be a novel transfer.
- **The metric lineage** also exists and is borrowable: Padmakumar & He's content-divergence + Uzzi atypicality-z give an externally validated, content-grounded diversity stack. The main intellectual move is fixing the facet vocabulary by a held-out judge so it cannot be gamed by the lab model's own embedding drift — this defuses the strongest reviewer objection.
- **The closest novelty threats** are: (1) Anderson et al. C&C 2024 and Doshi & Hauser SciAdv 2024 — they already show LLM-induced collective-diversity loss, just for humans rather than agents; (2) Liang et al. "Encouraging Divergent Thinking" — names the convergence pathology in debate; (3) ResearchAgent / AI Scientist / AI co-scientist — federate-and-iterate science systems that ship novelty-judge scores but no cross-round collapse curve; (4) Nova — explicitly diversity-maximizing intra-system ideation; (5) AgentRxiv itself — the substrate, which by reporting only accuracy gains arguably implies an unaudited diversity drop. AgentCollapse is *novel-but-adjacent*: every ingredient exists; nobody has combined them to produce a federated, multi-round, content-grounded collapse curve with a paired no-share control.
- **Risks visible from the literature:** (a) Nova-style explicit-diversity prompting may swamp the collapse effect, making the mitigation result the strongest finding rather than the headline; (b) AI co-scientist's "Evolution" loop may already implicitly count as a homogenization audit if its Elo-novelty over rounds has been published — verify before submission; (c) retrieval-similarity novelty checks (AI Scientist) and unique-idea counts (Nova) must be explicitly framed as *insufficient* relative to facet-entropy + Uzzi-z, or reviewers will collapse our contribution into theirs.

---

## Caveat (mandatory)

Web verification was not available in this session. **Before citing any URL in the paper**, spot-check at least: (i) the AgentRxiv arXiv ID 2503.18102, (ii) the AgentRxiv GitHub URL, (iii) AI co-scientist arXiv 2502.18864, (iv) IRIS (Pu et al.) arXiv 2504.16728, (v) AI Scientist-v2 arXiv 2504.08066, (vi) Anderson et al. arXiv 2402.01536, (vii) Doshi & Hauser DOI, (viii) any work marked `(low-confidence)`.
