# CLAUDE.md — AgentCollapse Repo Instructions

This repo executes one specific research project: **AgentCollapse — Diversity Collapse in Federated Agent-to-Agent Research**.

The canonical specification is `docs/research_memo.md`. Read it before acting.

## Hard rules

1. **Execute AgentCollapse only.** Do not brainstorm or branch into other research ideas, even if a related concept appears interesting. If the user asks "what about X?" and X is unrelated, answer briefly and steer back.
2. **`docs/research_memo.md` is the canonical spec.** When in doubt, the memo wins. If the memo conflicts with later docs, flag the conflict — do not silently resolve it.
3. **Mock pilot before full experiment.** Always wire the full pipeline with deterministic mock outputs first (no LLM calls). Only then call a real model on a tiny sample. Only after a tiny-real pilot succeeds, run the full experiment.
4. **No expensive API calls unless explicitly requested.** Any run that would consume >$5 of API spend, OR call a frontier model more than ~20 times in a single command, requires explicit user authorization in that turn. Mock runs and offline analysis are always fine.
5. **Save all findings and outputs to files.** Literature notes go in `docs/`. Experiment outputs go in `data/` as JSONL with a stable schema. Do not leave findings only in chat — chat is ephemeral.
6. **Be skeptical.** Default posture is reviewer-2: assume the idea is not novel until proven otherwise, assume the metric is circular until shown non-circular, assume the experiment is underpowered until the bootstrap math is written down.
7. **Never fabricate citations.** Every literature claim needs a title + URL. If a source cannot be verified, mark it `(unverified)` inline.

## What this project is

A measurement study. We are asking: **do federated agent-to-agent research systems with a shared preprint/retrieval store become more homogeneous over rounds, compared with a matched no-share control?**

The headline artifact is a **collapse curve** — facet entropy across rounds — for SHARED vs NO-SHARE, with a paired bootstrap test.

## What this project is NOT

- Not a new agent framework.
- Not a new diversity benchmark for general LLMs.
- Not a model-collapse paper for training data (Shumailov et al. already did that).
- Not a claim that AgentRxiv is bad.
- Not a claim about real human science.

## Directory conventions

- `docs/` — research memos, literature, audit reports, build plans. Markdown only.
- `.claude/agents/` — subagent role definitions for this project.
- `configs/` — YAML config for experiment conditions.
- `prompts/` — Markdown prompt templates for the lab agent, facet extractor, etc.
- `src/` — implementation (when phase 1 begins).
- `data/` — JSONL outputs from runs. Never commit large generated data.
- `results/` — figures, tables, statistical test outputs.

## Working style

- Prefer editing existing docs over creating new ones.
- Keep the literature review verifiable: title + URL minimum for every paper.
- When designing metrics, write down what would falsify them.
- Push back on the user if a request would weaken the experimental design, then proceed if confirmed.

## When you don't know

- AgentRxiv repo state: check the GitHub URL fresh; do not assume the repo is intact.
- Workshop deadlines: assume unverified until checked.
- API quotas: assume user will exhaust them; design for cheap pilots.
