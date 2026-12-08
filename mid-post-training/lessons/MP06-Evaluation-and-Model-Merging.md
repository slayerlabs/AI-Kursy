---
type: course-lesson
id: MP06
title: "Post-training evaluation and model merging: dev vs unseen, decontamination, model soup"
status: to-study
author: Arkadiusz Słota
date: 2026-12-06
tags: [learning, evaluation, decontamination, souping, merging]
format: "foundations; case with evidence -> test that catches it -> rule; hypothesis and competing explanations; mini-check; practical assignment; key"
source: "Sources.md: Tülu 3 (§2.2, §7.4, Table 14), OLMo 2 (§4.1, §4.4.2, §4.5, Table 14), Olmo 3 (§3.5.3–3.5.4), SmolLM3 (Model Merging)"
---

# MP06 — Evaluation and Model Merging

Final lesson: how to measure so that results are not artificially inflated by selection alone, and when weight averaging helps. Preceded by RL (MP05).

## Foundation 1 — Decision Split and Unseen Split

Tülu 3 splits evaluation into development (for decision-making) and unseen (e.g., MMLU → MMLU-Pro/GPQA, MATH → Deepmind Mathematics, IFEval → IFEval-OOD); unseen results were never inspected during development (§2.2). OLMo 2 makes mid-training mix decisions using 200 of the 1,319 GSM8K examples and reports the final result on the remaining 1,119 (§4.4.2).

## Foundation 2 — Decontamination Before Training, Especially at the End of Training

Tülu 3: 8-grams on prompts, with thresholds of >50% of instance tokens and >2% of eval instances (§3.2). Olmo 3 focuses decontamination on mid-training because memorization is strongest near the end of training; for DROP, more than 60,000 training examples were removed (§3.5.3).

## Foundation 3 — Weight Merging: When It Helps

- OLMo 2: averaging three anneals with different data orderings consistently matches or outperforms the best single run; e.g., GSM* 73.0 → 77.0 (§4.5, Table 14).
- Olmo 3: for 32B, merging two mid-training runs yields about +1 point; for 7B, it yielded no gain (§3.5.4).
- Tülu 3: SFT soup 60.2 does not always outperform the best single run (Table 14).
- SmolLM3: a soup of post-APO checkpoints linearly merged with the mid-training checkpoint (0.9 / 0.1) recovered long-context performance (RULER up to 128k) (full blog text).

## Case 1 — Overfitting to the Development Eval

Tülu 3 uncovered a substantial gap between IFEval and IFEval-OOD (the model overfit to IFEval) and slight overfitting to LaTeX formatting in MATH (§7.4). Without an unseen split, both would have looked like genuine progress. Test: a dev / unseen pair for every skill.

Rule: report results on the unseen split, inspected only once at the end.

## Case 2 — A Conclusion from a Short Run Flips in a Long Run

OLMo 2: the learning curves for two peak learning rates intersect only after more than 200B tokens (§4.1). A short experiment would have selected a winner that loses later. Test: for every conclusion, document the run length to which it applies.

Rule: specify a conclusion from a short run as strictly applying to a short run.

## Case 3 — "My Model Is Better" by 1 Point

In our setup: SlayLiq at step 98,000 reaches HellaSwag 0.500, whereas Slayer1B 1.12 reaches 0.490 on the same evaluation panel. At n = 10,042, the standard error of the difference between two independent scores is approximately 0.7 pp, so +1.0 pp corresponds to roughly 1.4 σ. Without a paired test evaluated on the exact same questions, it is more accurate to say it "caught up" rather than "surpassed" (team discussion, Dec 6, 2026).

Rule: when a difference is near the noise floor, report the standard error or use a paired test before claiming a model is "better."

## Case 4 — A Test That Changed Two Things at Once (Our Own, Dec 6, 2026)

Question: does processing 8 sequences concurrently per GPU (8×1) accelerate SlayLiq training relative to 1×8? The unconstrained power baseline could not be measured because instances repeatedly failed due to preemptions. Consequently, 8×1 was measured under a 600 W per-GPU cap. It yielded 192k tok/s compared to 221k for 1×8 without a power cap (~765 W). The initial conclusion that "8×1 does not accelerate throughput" was overstated. Historically, it was claimed that 8×1 achieved ~19% more per watt (344 vs 289 tok/s/W), but 344 tok/s/W implies an actual power draw of ~558 W. On an identical accounting basis, 192,000 / 600 = 320 tok/s/W vs 221,000 / 765 = 289 tok/s/W (+11% if the power cap equalled actual draw). Critically, one cannot assign efficiency to the microbatch configuration independently of the power cap. The test only distinguished "8×1 at 600 W vs 1×8 at 765 W." Furthermore, the hypothesis that "machines die due to power spikes during 8×1" only collapsed when a 1×8 run also died during the preemption storm. Test that catches this: a "what differs between arms" table filled out prior to the run.

Rule: a conclusion applies strictly to the exact contrast introduced by the test. Introducing a second simultaneous change requires framing the conclusion around the paired bundle or running a separate control arm.

Addendum (Dec 7, 2026): the next morning revealed that cloud account credits were running out. The message "vm preemption" was identical for genuine spot preemptions and balance-exhaustion terminations, so part of the "preemption storm" likely stemmed from the latter. The same principle at an infrastructure level: a single log event can have two distinct root causes, resolvable only via an independent measurement (here: cloud billing balance).

## Case 5 — A Better Table Is Not a Better Model (Our Tokenizer)

Slayer v8 encodes Polish 2–3% more efficiently than v7, and English by 11% (bytes per token). It is tempting to claim "better tokenizer = better model." Our internal "Paper 0" benchmark (10 TokSuite models, identical data) found no clear relationship between average surprisal (a proxy for compression) and accuracy (ρ = +0.16 at n = 10, which is inconclusive). Goldman et al. (ACL Findings 2024) observe a correlation, whereas Schmidt et al. (EMNLP 2024) do not. Decisive test: two identical small models, v7 vs v8, trained on the same raw text in bytes, evaluated in **bits per byte** (a tokenizer-independent metric).

Rule: an intrinsic proxy metric (compression) serves as a preliminary screen. Validating model quality requires direct evaluation on downstream models.

## Would you restart a run whose loss looks healthy?

In the SmolLM3 run, training loss looked ordinary while downstream scores lagged the trajectory expected from earlier checkpoints. The new configuration used tensor parallelism, which splits a weight matrix across devices. You have time for one cheap diagnostic before deciding whether to continue an expensive run. What would you inspect, and what observation would change your decision?

<details>
<summary>Compare your investigation with the reported incident</summary>

The team traced the problem to initialization under tensor parallelism and restarted after roughly one trillion tokens. One way to investigate that explanation cheaply is to initialize a small instance with the same sharding code, reconstruct a partitioned weight matrix, and compare the slices expected to be independently sampled. Identical slices where independent draws are expected would give a reproducible failure before a single optimizer step. Weights deliberately replicated by the architecture are a poor choice for this check.

If initialization passes, which assumption would you check next? For example, rescoring a saved reference checkpoint with the current harness can expose evaluation drift without spending another training step. Record the observed failure and the cost of continuing before recommending a restart. [The Smol Training Playbook, “Fix and Restart vs. Fix on the Fly”](https://huggingfacetb-smol-training-playbook.hf.space/)

</details>

## Hypothesis on the Bench — Your Turn

> **Hypothesis:** "Weight averaging always improves the model."

Formulate at least two competing explanations with distinct predictions (what would falsify each?). Hint: compare OLMo 2 (anneals), Olmo 3 (7B vs 32B), and Tülu 3 (SFT). Evaluation standards: "Methodological Rules" in [Hypotheses.md](../Hypotheses.md). (Then check the answer key.)

## Mini-Check (In your own words, then check the answer key)

1. How many GSM8K examples did OLMo 2 use for decision-making, and on how many did it report final results?
2. Why does Olmo 3 focus decontamination on mid-training?
3. In which scenarios did weight merging help, and in which did it fail to provide gains?
4. Calculate the standard error of the difference between two accuracies of 0.50 and 0.49 at n = 10,042 (assuming independent samples).

## Practical Assignment — Hands-on Execution

Objective: build an evaluation plan for our upcoming instruct model.

- [ ] **T1.** For three target capabilities (e.g., instruction following, mathematics, Polish-language knowledge), select a development eval and an unseen eval.
- [ ] **T2.** Specify decontamination procedures for all SFT/DPO datasets against both splits; record exact matching thresholds.
- [ ] **T3.** Calculate the statistical falsification threshold for each eval based on sample size n.
- [ ] **T4.** Specify a model merge test: average of two checkpoints vs the best single checkpoint, evaluated on the unseen split.
- [ ] **T5 (Negative test).** Describe how false progress would manifest if the unseen split leaked into the SFT training mixture.

**Pass criteria:** every capability has a paired dev/unseen benchmark, thresholds are derived from n, and the merge experiment benchmarks directly against the best individual checkpoint.

## Key (For the Instructor)

- Competing explanations: Olmo 3 7B (merging showed no gain), Tülu 3 SFT (soup does not consistently outperform the best single run); averaging helps primarily across runs on the identical data mix with different data ordering (OLMo 2) or when recovering a degraded capability (SmolLM3). Decisive experiment: evaluate soup vs the best single checkpoint alongside a control branch, select candidates on the development split, and report once on the unseen split; seeing gains exclusively on checkpoints trained on the same data mix or strictly on a degraded capability discriminates which explanation survives.
- Mini 1: 200 for decisions, 1,119 for final reporting. Mini 2: memorization is strongest near the end of training. Mini 3: helped: OLMo 2 anneals, Olmo 3 32B, RULER in SmolLM3; did not help: Olmo 3 7B, parts of Tülu 3 SFT. Mini 4: √(0.5·0.5/10042 + 0.49·0.51/10042) ≈ 0.0071, or approximately 0.7 pp.
