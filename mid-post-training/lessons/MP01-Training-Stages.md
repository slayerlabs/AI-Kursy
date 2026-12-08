---
type: course-lesson
id: MP01
title: "Map of Post-Pretraining Stages: What Each Stage Changes and How to Measure It"
status: to-study
author: Arkadiusz Słota
date: 2026-12-06
tags: [learning, mid-training, sft, dpo, rl, map]
format: "fundamenty; przypadek z dowodem -> test, który go łapie -> reguła; hipoteza i konkurencyjne wyjaśnienia; mini-sprawdzenie; zadanie praktyczne; klucz"
source: "Sources.md: OLMo 2 (Tables 9, 16), Tülu 3 (§2.3), LIMA (abstract), Qwen3 (§4, Table 21)"
---

# MP01 — Map of Post-Pretraining Stages

First lesson: what stages a model undergoes between pretraining and an instruct version, what each stage is for, and which metric verifies whether it worked. Details of the stages are in MP02 (mid-training), MP03 (SFT), MP04 (preferences), MP05 (RL), and MP06 (evaluation and merging). This lesson does not teach architecture or pretraining.

## Foundation 1 — Stages differ by signal type, not just sequence

Public recipes (OLMo 2 + Tülu 3, Olmo 3, SmolLM3, Qwen3) share the same backbone:

| Stage | Signal | Data Scale (example) | What it changes |
|---|---|---|---|
| Mid-training | next token on an improved mix, lr decays to zero | 50–300B tokens (OLMo 2), 100B (Olmo 3) | base metrics, especially math and code |
| SFT | next token strictly on assistant responses | 939,344 prompts (Tülu 3) | conversational format, instruction following |
| Preferences (DPO) | which of two responses is better | 354,192 pairs (Tülu 3) | response quality and style |
| RL with verifiable reward | reward from automated verification | 29,946 prompts (Tülu 3 RLVR) | correctness where verifiable |

Source for numbers: `Sources.md` (Tülu 3 Tables 7, 15, 22; OLMo 2 Table 13; Olmo 3 Table 5).

## Foundation 2 — Each stage has its own metric and specific risk

- Measure mid-training with base evals (BPB, HellaSwag, ARC, GSM8K) before and after. Risk: confounding the lr decay effect with the data effect (MP02).
- Measure SFT with instruction-following benchmarks and check whether base evals have degraded. Risk: contamination and chat template artifacts (MP03).
- Measure DPO via response comparisons; risk: the model learns verbosity instead of quality (MP04).
- Measure RL via accuracy on unseen tasks, not training reward; risk: reward hacking (MP05).

## Foundation 3 — The contribution of each stage can be measured, even at 1B scale

OLMo 2 reports results after each stage, including for the 1B model (Tables 9 and 16):

| OLMo 2 1B | Average |
|---|---:|
| after pretraining (4T tokens) | 31.9 |
| + mid-training (50B tokens) | 43.7 |
| SFT | 36.9 |
| + DPO | 40.6 |
| + RLVR | 42.7 |

Note: Tables 9 and 16 measure **different benchmark suites** (base vs. instruction-following), so 43.7 and 36.9 are not directly comparable. Only compare consecutive rows within the exact same table.

## Case 1 — "Mid-training is just minor fine-tuning"

Intuition: primary pretraining (4 trillion tokens) does all the heavy lifting; a short phase at the end changes little. OLMo 2 1B data indicates otherwise: 50B tokens of mid-training (~1.25% of the total budget) boosts GSM8K from 3.3 to 43.8, and MMLU from 26.9 to 44.3 (Table 9, verified in primary text). The test that catches this: evaluating the identical test suite on checkpoints before and after the stage.

Rule: evaluate a stage by metric deltas on the identical benchmark suite, not by its share of the token budget.

## Case 2 — Comparing numbers across different tables

Temptation: "After mid-training it was 43.7, after SFT it was 36.9, so SFT degraded the model." Pitfall: Table 9 contains base evals, whereas Table 16 contains instruction evals. The test that catches this: log the specific eval suite and evaluation axis alongside every metric (MP06).

Rule: compare two numbers only if they originate from the exact same eval suite and identical evaluation procedure; never pool or cross-compare disparate metric suites and samples.

## Hypothesis on the Bench — Your Turn

> **Hypothesis:** "A model acquires knowledge exclusively during pretraining; everything that follows merely teaches response formatting."

Formulate at least two competing explanations with concrete predictions (what evidence would refute them?). Hint: consider the data scale of mid-training and what occurs with GSM8K. Then compare with hypothesis H1 in [Hypotheses.md](../Hypotheses.md). (Check key afterward the answer key.)

## Mini-Check (In your own words, then check the answer key)

1. Which stage has the greatest impact on GSM8K for OLMo 2 1B according to Table 9, and by how many points?
2. Why is it invalid to compare the 43.7 average (Table 9) with 36.9 (Table 16)?
3. What is the fundamental difference in training signal between SFT and DPO?
4. How do you distinguish genuine post-RL capability gains from training reward exploitation?

## Practical Task — Complete on Your Own

Objective: Build a stage map for our model (Slayer1B or SlayLiq 1.7B).

- [ ] **T1.** For each of the four stages, document: objective, data type, one primary metric, and one guardrail metric (what must not regress).
- [ ] **T2.** For mid-training, design a control branch that isolates the lr schedule effect from the data mix effect (reference MP02-E1).
- [ ] **T3.** Identify which of our Track evals (`eval/bpb_*`, `hellaswag_*`, `arc_c_acc`...) are base evals, and which benchmarks are missing to properly evaluate an instruct version.
- [ ] **T4 (Negative test).** Take two numbers from different evaluation suites and write down why directly comparing them constitutes a methodological error.

**Pass criteria:** The map covers four stages with primary and guardrail metrics; the mid-training control branch toggles strictly one variable at a time; and the list of missing instruct benchmarks includes at least two concrete items.

## Key (For the instructor, do not reveal before student attempts)

- Competing explanations: Mid-training with 50B tokens improves GSM8K from 3.3 to 43.8 and MMLU from 26.9 to 44.3 (OLMo 2 1B, Table 9); RLVR significantly improves math performance (Tülu 3, Table 23); gains following brief SFT can stem from format adherence, latent knowledge elicitation, genuine acquisition of novel facts, or benchmark leakage/contamination. How to resolve: Run a short SFT A/B/C/D sweep (0/1/3/10M tokens) using per-letter logprob metrics, cloze evaluations, format-invariant scoring, and separate tracking for facts present vs. absent in SFT training data (H1). Note that A/B comparisons alone do not fully resolve H2, and recovery observed along a single training trajectory remains confounded by concurrent data changes.
- Mini 1: Mid-training, +40.5 points on GSM8K. Mini 2: Different eval suites (base evals vs. instruction-following benchmarks); metric suites and distinct sample sets must not be pooled or equated. Mini 3: SFT optimizes the log-likelihood of target demonstration tokens; DPO optimizes pairwise preference margins between preferred and dispreferred completions. Mini 4: Zero-shot accuracy increases above measurement noise on an unseen evaluation split, rather than just inflating training reward.
- T2: Two branches branched from the exact same pretraining checkpoint: holding data identical while varying only the lr schedule (or holding schedule constant while varying data). Note that observed adjacent-checkpoint drift or autocorrelation (e.g. ~0.010) reflects within-run temporal stability, not standard error across independent A/B training runs.
- T3: Missing components include instruction-following evals (e.g., IFEval-style checks for Polish), multi-turn conversation quality assessments, and Polish verifiable reasoning benchmarks with automated checking.
