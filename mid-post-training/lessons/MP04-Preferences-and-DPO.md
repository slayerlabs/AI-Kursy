---
type: course-lesson
id: MP04
title: "Preferences: DPO and Variants, Pair Contrast, and Response Length as a Confounder"
status: to-study
author: Arkadiusz Słota
date: 2026-12-06
tags: [learning, dpo, preferences, delta-learning, length]
format: "fundamentals; case with evidence -> test that catches it -> rule; hypothesis and competing explanations; mini-check; practical task; key"
source: "Sources.md: DPO (abstract), Tülu 3 (§5, Tables 15, 17, 18, 20), Olmo 3 (§4.3, §5.3.1, Tables 22, 48), OLMo 2 (Table 16), SmolLM3 (APO)"
---

# MP04 — Preferences (DPO)

Fourth lesson: learning which of two responses is better. Preceded by SFT (MP03), followed by RL (MP05).

## Fundamental 1 — DPO: Classification Loss Instead of a Reward Model and PPO

DPO solves the RLHF problem without a separate reward model and without sampling during training: a simple loss on triplets (prompt, chosen/better, rejected/worse) is sufficient (DPO, abstract). The parameter β determines how far the model can deviate from the reference model (typically the post-SFT starting point).

## Fundamental 2 — Variants: Length Normalization and APO

Tülu 3 compared variants on UltraFeedback (SFT baseline 55.7): only length-normalized DPO beat the baseline (57.3 at LR 5×10⁻⁷, β = 5, 1 epoch); SimPO 51.8–52.9, vanilla DPO 55.2, PPO 54.5–55.5 (Table 18). Final Tülu 3 configuration: LR 5×10⁻⁷ (8B), β = 5, length 2,048, 1 epoch (Table 20). SmolLM3 selected APO, a DPO variant with a more stable objective (full text). Olmo 3 also uses length-normalized DPO (Table 48).

## Fundamental 3 — Pair Contrast Matters, Not the Quality of the "Better" Response

Olmo 3 constructs pairs from responses of Qwen3 32B (better/chosen) and Qwen3 0.6B (worse/rejected) — "delta learning": what matters is the quality difference. Further SFT on the better responses alone "outright hurts", while DPO on the pairs yields a gain (§4.3). In the Instruct version, "modernizing" the model pool did not help because all responses were "too good" (§5.3.1). SmolLM3 did the same: a larger model as the "better" response, a smaller model as the "worse" response.

## Case 1 — DPO Delivers the Largest Jump, Even at 1B

OLMo 2: average across SFT → DPO → RLVR is 1B 36.9 → 40.6 → 42.7; 7B 51.4 → 55.9 → 56.5 (Table 16). Olmo 3 (7B): SFT 70.1; SFT+DPO 72.7; SFT+RLVR 71.9; SFT+DPO+RLVR 74.1 (Table 22) — DPO is also a better starting point for RL than SFT alone. Test: the same evaluation after every stage.

Rule: Before adding RL, measure how much DPO provides from the same starting point.

## Case 2 — The Model Learns Longer Responses Instead of Better Ones

Olmo 3 Instruct caps the length difference between the better and worse response at 100 tokens in chat and multi-turn subsets; length-controlled DPO provides a better and more stable starting point for RL (§5.3.1). The optimal dataset size for AlpacaEval and ZebraLogic is around 75k–100k pairs, and more hurts, so they treat dataset size as a hyperparameter. Test: length distribution of better and worse responses before training, and average response length of the model after training.

Rule: Control the length difference in preference data, and verify after training that responses have not lengthened without qualitative improvements.

## Case 3 — More Pairs from the Same Prompts Do Not Help

Tülu 3: duplicating prompts (64k → 383k pairs across 64k unique prompts) yields no gain, and DROP, GSM8K, and AlpacaEval drop slightly. What helps is more **unique** prompts and adding on-policy data (from the model's own SFT checkpoint) (§5.3, Table 17).

Rule: Count unique prompts, not pairs.

## Hypothesis on the Bench — Your Turn

> **Hypothesis:** "DPO requires the highest quality responses possible as the 'better' ones; the better the teacher, the better the result."

Formulate at least two competing explanations with your own predictions (what would falsify them?). Hint: what happened when all responses were "too good" in Olmo 3? Post-DPO stage context: hypothesis H3 in [Hypotheses.md](../Hypotheses.md). (Then the answer key.)

## Mini-Check (In your own words, then the answer key)

1. Which DPO variant was the only one to beat the SFT baseline in the Tülu 3 comparison, and with what hyperparameters?
2. What is "delta learning" and why does SFT on only the better responses hurt?
3. How does Olmo 3 limit the impact of response length?
4. Why did 383k pairs from 64k prompts fail to help?

## Practical Task — You Do This YOURSELF

Objective: Design a small DPO run for our post-SFT model.

- [ ] **T1.** Propose a source of pairs: a larger model (better) and a smaller model or our SFT model (worse). Record how you know the contrast is large.
- [ ] **T2.** Plan length control: difference threshold and method for post-training verification.
- [ ] **T3.** Set dataset size as a hyperparameter: two sizes to compare.
- [ ] **T4.** Record the primary and control metrics (e.g., accuracy on Polish-language tasks and average response length).
- [ ] **T5 (Negative test).** Describe a dataset of pairs where the "better" response is always longer, and predict what the model will learn.

**Passed when:** The plan contains a source of contrast, a length threshold, two dataset sizes, and a pre-run prediction.

## Key (For the Teacher)

- Competing explanations: delta learning (quality difference matters more than absolute quality), "too good" pools do not help, SFT on the better responses alone hurts (Olmo 3, §4.3, §5.3.1); gains may also stem merely from response length. What decides: holding the "better" response fixed, vary only the quality of the "worse" response (small vs. large contrast), controlling for length difference; if the gain scales with contrast rather than absolute quality and does not vanish once lengths are balanced, delta learning wins.
- Mini 1: Length-normalized DPO, 57.3 at LR 5×10⁻⁷, β = 5, 1 epoch. Mini 2: Pairs with a large quality gap (large vs. small model); SFT on better responses provides no signal on "what to avoid." Mini 3: Length difference ≤100 tokens in chat and multi-turn subsets. Mini 4: No new prompts, only duplicates.
