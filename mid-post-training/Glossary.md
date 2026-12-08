---
type: course-glossary
title: "Mid- and Post-Training Course Glossary"
status: draft
author: Arkadiusz Słota
date: 2026-12-06
---

# Glossary

| Term | Meaning in the course |
|---|---|
| mid-training, midtraining | Phase between main pretraining and post-training: lr decays to zero, data mix boosts high-quality data (MP02) |
| learning-rate decay, annealing | Lowering lr to zero at the end of training |
| anneal | Short run with lr decay, typically on a new data mix |
| microanneal | Very short anneal testing a single data source against a web baseline |
| Warmup–Stable–Decay | lr schedule: warmup, long constant lr, short decay |
| control arm | Variant differing from the tested variant by only one factor |
| supervised fine-tuning | Fine-tuning on instruction–response pairs |
| loss masking | Computing loss only on assistant response tokens |
| sum loss | Sum of token losses instead of mean (Tülu 3) |
| chat template | Conversation format with roles and special tokens |
| decontamination | Removing examples overlapping with evals from training data |
| preference tuning | Training which of two responses is better |
| Direct Preference Optimization | Loss on chosen/rejected pairs without a reward model and without RL |
| length-normalized DPO | DPO with log-probabilities divided by response length |
| Anchored Preference Optimization | DPO variant with a more stable objective (SmolLM3) |
| delta learning | Pairs with a large quality gap (large vs small model) |
| reference model | Model from which DPO/RL should not deviate too far (typically initialization checkpoint) |
| beta | Weight of the penalty for diverging from the reference model |
| RL with verifiable rewards | RL with rewards from automated correctness checks |
| verifier | Function verifying response correctness |
| Group Relative Policy Optimization | PPO variant without a value model; advantage computed relative to group mean |
| advantage | How much better a response's reward is compared to a reference point |
| reward hacking | Model collects reward without solving the task |
| off-policy distillation | Training on static teacher responses |
| on-policy distillation | Student generates, its logits are matched to the teacher |
| model merging, model soup | Averaging weights of multiple checkpoints |
| unseen / held-out evaluation | Eval kept blind during development decisions, inspected once at the end |
| paired test | Comparison of two models on the exact same items (e.g., McNemar) |
| competing hypothesis | One of several explanations for the same result, each with a different prediction (Hypotheses.md) |
| crucial experiment | Run designed such that distinct explanations yield distinct outcomes, ruling some out |
| equivalence margin (δ) | Smallest effect of practical interest; "no effect" only when the entire interval falls within ±δ |
| inconclusive result | Interval neither rules out 0 nor fits inside ±δ → more seeds or items needed |
| preregistration | Documenting thresholds, δ, n, metrics, and explanatory scorecard before the first run (pre-run card) |
