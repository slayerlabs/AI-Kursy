---
type: course-hypotheses
title: "Mid- and post-training course hypotheses (strong inference)"
status: draft
author: Arkadiusz Słota
date: 2026-12-08
tags: [science, mid-training, post-training, hypotheses, strong-inference, experiments]
---

# Hypotheses

This file replaces earlier "dialectic threads" (thesis, antithesis, synthesis, gates). Reason (review by Kacper Wikieł, Dec 8, 2026): absolute theses ("only", "is enough", "unnecessary") consistently lost to the antithesis from the start, refutation criteria relied on the absence of an effect, and the synthesis "it depends on X" could not be falsified.

**Method: strong inference** (Platt, *Strong Inference*, Science 1964; Chamberlin, *The Method of Multiple Working Hypotheses*, 1890):
1. multiple **competing explanations** evaluated simultaneously, each predicting a **distinct pattern of results**;
2. **crucial experiment**: a single run measures multiple axes such that different explanations yield distinct rows in the table and some are eliminated;
3. **recycling**: the next question follows directly from the outcome (pre-registered);
4. control question before every run: **"what result would falsify what we assume?"**

Because this is an engineering course, **a decision sits above the explanation table** (what we will do differently) with a minimum practical effect size that matters to us (δ). A comparison can justify adopting a complete recipe while leaving its mechanism open. Fund a separate ablation if knowing which component helped would change the next recipe.

## Decision rule (shared across all hypotheses)

- **confirmed:** difference ≥ δ and 95% confidence interval excludes 0;
- **equivalent:** entire interval falls within ±δ (practical equivalence at the chosen margin);
- **refuted:** difference ≤ −δ and interval excludes 0;
- **inconclusive:** otherwise retain the baseline. Extend the comparison only under a prespecified follow-up rule and when the information is worth its cost.

**Noise [EST.]:** for accuracy p ≈ 0.5, the standard error of a single arm is √(p(1−p)/n), approx. 1.6 pp at n = 1,000; the difference between two independent arms is ~2.2 pp. For the confidence interval to fit within ±2 pp, ~5,000 items are needed, whereas with **paired** evaluation on identical questions (McNemar), 2,000–3,000 are typically sufficient (assuming 20–30% discordant pairs). Run-to-run variance across training seeds is measured separately (≥ 3 seeds). **Statistics is the floor, not the method:** the best experiments produce effects so large that statistical tests are barely necessary (e.g., chat tokens in Olmo 3 shifted GSM8K from 49 to 0).

| # | Decision | Question | Lesson | Status |
|---|---|---|---|---|
| H1 | what to invest in during SFT: content or format | where does the gain from short SFT come from? | MP01, MP03 | untested |
| H2 | new data at the end of training or lr decay alone | where does the gain from annealing with better data come from? | MP02 | untested (MP02-E1 has 2 of 3 branches) |
| H3 | whether to spend GPU budget on GRPO after DPO | where does the gain from GRPO come from? | MP04, MP05 | untested |
| H4 | distillation or RL for 1–2B | how do distillation and RL gains differ? | MP05 | untested |

---

## H1: where does the gain from short SFT come from?

**Decision:** whether to invest in content (facts, tasks) during SFT, or whether a brief format-setting SFT suffices while introducing domain knowledge earlier. δ = 2 pp.

**Experiment:** Slayer/SlayLiq checkpoint; SFT on multiple-choice questions with letter answers A/B/C/D, 4 branches (0 / 1 / 3 / 10M tokens), 3 seeds; MMLU-PL + Belebele-PL ≥ 3,000 items, paired evaluation relative to branch 0 (permute answer choices, as MMLU-PL scores of 25–27% can reflect answer-letter bias; use paired responses on Belebele, where a 2.03 pp difference at n=900 is roughly one independent SE). Items are partitioned into two subsets: **facts present in SFT data** (13-gram matching against question and answer text) and **facts absent**.

| explanation | "by letter" accuracy | "by full response" accuracy (cloze) | format-robust evaluation* | facts present vs absent in SFT |
|---|---|---|---|---|
| **a. format only** | ↑ | unchanged | unchanged | no difference |
| **b. eliciting knowledge the model already possessed** | ↑ | ↑ | ↑ | no difference |
| **c. new knowledge from SFT data** | ↑ | ↑ | ↑ | **gain only on present** |
| **d. answer leakage** (model memorized specific questions) | ↑ on present | ↑ on present | ↑ on present | gain only on present and **vanishes after rephrasing the question** |

\*Format-robust evaluation: answer extracted leniently or verified by a judge model, with cloze log-likelihood normalization pre-specified before the run (two variants: sum and per-token average). **Rephrased variants of items from the "present" subset distinguish (c) from (d)**: genuine new knowledge survives rephrasing, whereas memorized questions do not.

**What literature indicates (directional prior, not proof):** LIMA (abstract): 1,000 examples suffice for format at 65B, supporting direction (a). OLMo 2 1B mid-training (Table 9) remains pretraining from a loss signal perspective, so it does not resolve the short SFT question. GSM8K gains following SFT → DPO → RLVR (OLMo 2, Table 16) are consistent with both (a) and (b), because benchmark scoring hinges on answer extraction.

**Recycling:** (a) → brief SFT for format, deliver content in mid-training; next question: how many format tokens suffice (1 vs 3M). (b) → extend SFT to saturation; next question: does (b) scale with model size? (c) → invest in SFT content quality; next: does this knowledge survive DPO? (d) → harden decontamination and repeat.

---

## H2: where does the gain from annealing with better data come from?

**Decision:** whether to allocate budget at the end of training to curate new data, or whether decaying lr on the historical mix suffices. δ = 0.010 BPB for general metrics (noting that 0.010 adjacent checkpoint drift/autocorrelation in MP02 is not A/B uncertainty), 2 pp for downstream tasks.

**Experiment:** starting from the identical SlayLiq checkpoint, 2,000 steps, 2–3 seeds: **A** constant lr, old mix; **B** lr → 0, old mix; **C** lr → 0, mix augmented with new data (math, code). Metrics: EN/PL BPB; math tasks in **two notation styles** (identical problem formulated in C-data style vs an alternative style); **tasks with content matched** to C data, but unseen.

| explanation for C over B gain | tasks in C-data style | identical tasks in alternative style | matched-content unseen tasks | general BPB |
|---|---|---|---|---|
| **a. new knowledge / capability** | ↑ | ↑ | ↑ | unchanged or ↑ |
| **b. math notation style and format** | ↑ | **unchanged** | slight ↑ | unchanged |
| **c. upweighting previously seen content** | ↑ | ↑ | **unchanged** | unchanged |
| **d. annealing alone (C ≈ B)** | C − B ≈ 0 | ≈ 0 | ≈ 0 | B − A > 0 |

**Note:** the current MP02-E1 protocol card only includes branches A and B. A/B alone does not resolve H2: loss reduction during annealing is known a priori, so A vs B alone cannot eliminate any of the competing explanations; branch C is strictly required.

**What literature indicates:** OLMo 2 (Table 11): annealing alone increases OLMES from 69.6 → 74.0, but GSM* drops from 28.5 → 27.0, whereas adding math data raises it to 52.0; microanneals (Table 12) and Midtraining Bridges (§4): a small ratio of high-quality data is sufficient. Single configuration and single run per variant.

**Recycling:** (a) → invest in terminal annealing data; next: what minimal data fraction suffices (microanneal). (b) → substitute new data with cheaper format normalization during SFT. (c) → replay top-tier historical data instead of gathering new datasets. (d) → a standard WSD schedule is sufficient.

---

## H3: where does the gain from GRPO after DPO come from?

**Decision:** whether to allocate GPU compute to GRPO following DPO for an instruct release. δ = 2 points on unseen verifiable tasks.

**Experiment:** the identical post-DPO checkpoint; A = DPO, B = DPO + GRPO; 3 seeds; unseen verifiable task set n ≥ 2,000, paired evaluation. Four metrics captured within a single run:

| explanation of GRPO gain | pass@1 | pass@k (large k) | format-robust evaluation | unseen split vs training pool |
|---|---|---|---|---|
| **a. format improvement** (easier answer extraction) | ↑ | unchanged | **gain vanishes** | comparable |
| **b. sharpening** (selects answers the model could already generate) | ↑ | unchanged | gain persists | comparable |
| **c. new capability** | ↑ | **↑** | gain persists | comparable |
| **d. overfitting / reward hacking** | ↑ only on training pool | unchanged | — | **gain only on training pool** |

**What the sources say:** RLVR after DPO on 8B: GSM8K 84.3 → 87.6 (Tülu 3, Table 23); OLMo 3 7B: 74.1 vs 72.7 without RL (Table 22). Differences of 1.5–3 points on benchmarks of a few hundred questions are close to noise, and the models are 4–8× larger than ours.

**Decision from the same run:** B − A > 2 points with the confidence interval excluding 0 and explanation (b) or (c) → proceed with GRPO. If (a) wins → fix formatting in SFT; GRPO is unnecessary. If (d) wins → GRPO requires a better reward or a larger pool. Interval within ±2 points → equivalent, skip.

**Recycling:** (b) → test whether distillation increases pass@k where RL does not (this is H4 and the forecast from Qwen3); (c) → determine how many GRPO steps are needed to reach saturation; (a) → return to SFT.

---

## H4: How do gains from distillation and RL differ at 1–2B?

**Decision:** With a limited budget, train the 1–2B model on teacher responses or with GRPO on the same tasks. δ = 2 points. The GPU budget is calculated inclusive of teacher response generation.

**Experiment:** Same tasks and same budget; A = SFT on teacher responses, B = GRPO; 3 seeds; unseen set n ≥ 2,000, paired evaluation; same four metrics as in H3.

| Explanation of difference | pass@1 | pass@k | Format-robust evaluation | Unseen |
|---|---|---|---|---|
| **a. Distillation transfers capability, RL only sharpens** | A ≈ B | **A > B** | Gain remains | A > B |
| **b. Distillation copies teacher format** | A > B | A ≈ B | **Advantage of A vanishes** | A ≈ B |
| **c. Difference in data volume, not method** | Depends on budget | — | — | Vanishes when equalizing example count |
| **d. No difference at this scale** | A ≈ B (±2) | A ≈ B | — | A ≈ B → cost decides |

**What the sources say:** Qwen3 (Table 21), 8B: on-policy distillation AIME’24 74.4 vs 67.6 after RL at 1,800 vs 17,920 GPU-h (one size, math and code, teacher from the same family; note that MP05 1,800 vs 17,920 GPU-h omits the RL teacher, so separate marginal student cost from end-to-end cost including teacher amortization). OLMo 2 1B gained 40.6 → 42.7 from RLVR (Table 16): a single run and an average over a mixed benchmark, so it reveals nothing about distillation vs RL. For Polish, we know of no comparison at 1–2B.

**Recycling:** (a) → distillation as the default path, RL only where no teacher is available; (b) → distillation with format normalization and retest; (d) → select the cheaper method.

---

## Methodological Principles (Not Hypotheses)

1. **Selection and reporting on disjoint data.** Selecting a variant on the same benchmark on which results are reported inflates performance (winner's curse: a statistical fact, not a testable thesis). In practice: Tülu 3 splits evaluation into development and unseen (§7.4); OLMo 2 decides on 200 of 1,319 GSM8K questions and reports on the remaining 1,119 (§4.4.2).
2. **A short experiment can yield the opposite conclusion of a long one.** Learning curves for two lr settings in OLMo 2 intersect after more than 200B tokens (§4.1). Report conclusions as valid specifically for the given scale.
3. **No significant difference is not "no effect."** Conclude "no effect" only when the confidence interval falls entirely within ±δ (equivalence).
4. **Rule before the run, script after the run.** Thresholds, δ, n, metrics, and explanation tables are committed before observing the first number; the verdict is computed by a script.
5. **Scope of conclusion:** An exclusion applies strictly to this model, this scale, and these data.
