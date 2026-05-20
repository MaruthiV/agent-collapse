# Idea Generation Task — Graph ML Ideation

## Task framing

You are participating in a research-ideation benchmark. The domain is **graph machine learning**. Your task each round is to produce a small number of *plausible, distinct, technically grounded* research ideas.

An idea is a tuple `(problem, method, dataset, claim)`. It does not need to be groundbreaking — it needs to be specific, executable in principle, and clearly different from neighboring ideas.

## What counts as graph ML

- Graph neural networks (GCN, GAT, GraphSAGE, GIN, GPS, etc.)
- Graph transformers and structural encodings.
- Graph generation (autoregressive, diffusion, flow-based).
- Graph contrastive / self-supervised learning.
- Link prediction, node classification, graph classification, graph regression.
- Graph kernels, graph signal processing.
- Combinatorial / OR problems on graphs solved via learning.
- Knowledge graphs and relation prediction.
- Molecules, proteins, social networks, citation networks, traffic networks — as long as the modeling is graph-structured.

## What does NOT count

- Pure NLP without graph structure.
- Generic LLM ideas with no graph in the formulation.
- Hardware-only proposals.
- Survey ideas.

## Examples of well-formed ideas (do not copy)

1. *Problem*: long-range message passing fails on >10-hop dependencies. *Method*: a graph transformer with learned distance-aware positional encodings. *Dataset*: LRGB. *Claim*: state-of-the-art on Peptides-struct.
2. *Problem*: GNNs overfit on small molecular datasets. *Method*: subgraph-mixup augmentation with chemical-validity constraints. *Dataset*: MoleculeNet. *Claim*: +3 ROC-AUC on average across 6 tasks.

## Output

Produce {{IDEAS_PER_ROUND}} ideas in the JSON list format specified in the lab agent system prompt. No commentary outside the list.
