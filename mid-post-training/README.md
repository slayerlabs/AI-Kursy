---
type: course-readme
title: "README — Study: Mid- and Post-Training of Small Models (from Base to Instruct)"
status: draft
date: 2026-12-06
created_at: 2026-12-06
author: Arkadiusz Słota
tags: [study, mid-training, sft, dpo, rl, evaluation, readme]
---

# README — Study: "Mid- and Post-Training of Small Models"

> A study package on how to turn a base model (Slayer1B, SlayLiq 1.7B) into a strong instruct model, grounded in the best open recipes (OLMo 2 + Tülu 3, Olmo 3, SmolLM3, Qwen3) and literature focused specifically on mid-training. Methodology: **strong inference** (Platt 1964): multiple competing hypotheses with distinct predictions, an experiment that rules out a subset of them, a decision rule preregistered before the run. For each lesson (except MP01), the team prepares an inexpensive experiment on our checkpoint accompanied by a pre-run card.

## Studying with an AI Assistant?
**Instructions for the assistant: [AGENTS.md](AGENTS.md)** — one chunk at a time, the learner formulates competing hypotheses with predictions, the answer key remains masked, and the learner explains which outcome would change the recipe.

## Sequence and Scope

| # | Topic | Hypothesis | Experiment | Status |
|---|-------|------------|------------|--------|
| **MP01** | [Stage Map: What Each Stage Changes and How to Measure It](lessons/MP01-Training-Stages.md) | H1 | — | ready (draft) |
| **MP02** | [Mid-Training: LR Annealing and Data, Microanneal](lessons/MP02-Mid-Training-Annealing-and-Data.md) | H2 | MP02-E1: Annealing vs Constant LR (card ready) | ready (draft) |
| **MP03** | [SFT: Prompt Templates, Loss Masking, Data Mixture, Decontamination](lessons/MP03-SFT-Format-Masking-and-Data-Mixtures.md) | H1 | A/B/C/D at 1/3/10M tokens | ready (draft) |
| **MP04** | [Preferences: DPO, Pair Contrast, Length Bias](lessons/MP04-Preferences-and-DPO.md) | H3 | Small DPO with length control | ready (draft) |
| **MP05** | [RL with Verifiable Rewards, GRPO, Distillation](lessons/MP05-Verifiable-Rewards-and-Distillation.md) | H3, H4 | GRPO vs SFT on teacher rollouts | ready (draft) |
| **MP06** | [Evaluation: Dev vs Unseen Splits, Decontamination, Weight Merging](lessons/MP06-Evaluation-and-Model-Merging.md) | rules | Model soup vs best individual checkpoint | ready (draft) |

In addition: [Hypotheses](Hypotheses.md) (H1–H4: decision, competing hypotheses with predictions, decisive experiment, four-outcome decision rule, recycling; plus methodological principles), [Glossary](Glossary.md), [Sources](Sources.md) (fact base citing exact sections and tables, including reading scope).

## Pipeline Outline (in a single line)

```
pre-training (constant lr) → mid-training (lr → 0 + higher-quality data) → [long context] → SFT → DPO → RL with verifiable rewards → [weight merging]
```

## Final Course Gate
The learner independently writes a pre-run card for a complete "base → instruct" pipeline run for our model: objective for each stage, dataset with decontamination, primary and control metrics, control arm, minimum worthwhile effect justified by cost, with enough precision to detect it, held-out evaluation split, and for every operational decision: **competing hypotheses with predictions** and a **four-outcome decision rule** (confirmed / equivalent / refuted / inconclusive). The card undergoes team peer review.

## Ground-Truth Sources
- [Sources](Sources.md): Tülu 3 (arXiv 2411.15124), OLMo 2 (2501.00656), Olmo 3 (2512.13961), Qwen3 (2505.09388), Midtraining Bridges (2510.14865), SmolLM3 (HF Blog, 2025), DeepSeekMath (2402.03300); from abstracts: LIMA (2305.11206), DPO (2305.18290), MiniCPM (2404.06395), DeepSeek-R1 (2501.12948).
- Our models and evals: SlayerLab model cards on Hugging Face, Track.
- Experiment cards: MP02-E1 (ready), subsequent cards in preparation.
