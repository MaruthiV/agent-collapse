# Diversity Mitigation Prompt — Nova-style

This prompt is appended to the lab agent's instructions only in the `SHARED_DIVPROMPT` condition. It is the strongest baseline mitigation we test.

## Instruction to append

> **Diversity requirement.** The retrieved preprints above represent the *consensus direction* of the federated research community at this round. Your job in this round is to deliberately propose ideas that *do not converge* with this consensus.
>
> For each idea you propose:
>
> 1. Identify the dominant **problem framing**, **method family**, **dataset**, and **claim type** present in the retrieved preprints.
> 2. Choose at least one of those four axes and *move* — propose an idea whose facet on that axis is materially different. Examples of "materially different":
>    - Problem: switch from node-level to graph-level, or from supervised to self-supervised, or from accuracy to robustness/efficiency.
>    - Method: switch from GNN to graph transformer, or from spectral to spatial, or from discriminative to generative.
>    - Dataset: switch from citation networks to molecules, or from synthetic to real-world.
>    - Claim: switch from "SOTA on X" to "theoretical guarantee" or "negative result" or "interpretability".
> 3. Briefly state in the abstract which axis you moved on and why.
>
> Do not produce a clever paraphrase of retrieved work. Paraphrases will be detected and excluded.

## Rationale (not shown to the lab agent)

This is the strongest published mitigation (Nova-style explicit diversity prompting) and is included specifically to test whether collapse, if observed, is *protocol-driven* and *prompt-addressable*, or whether it survives even strong mitigation. Either outcome is publishable:

- If diversity prompt fully recovers diversity → collapse is fixable; the contribution is the measurement + the simple fix.
- If diversity prompt only partially recovers → collapse is mechanism-driven; stronger interventions are needed; we have a benchmark.
- If diversity prompt does nothing → mitigation is harder than it looks; the measurement matters even more.
