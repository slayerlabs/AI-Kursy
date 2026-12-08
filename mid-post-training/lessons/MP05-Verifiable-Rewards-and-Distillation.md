---
type: course-lesson
id: MP05
title: "RL with Verifiable Reward (RLVR, GRPO) and Distillation for Small Models"
status: to-study
author: Arkadiusz Słota
date: 2026-12-06
tags: [learning, rl, rlvr, grpo, distillation, reward]
format: "foundations; case with evidence -> test that catches it -> rule; hypothesis and competing explanations; mini-check; practical assignment; key"
source: "Sources.md: Tülu 3 (§6, Tables 21–23, B.4), DeepSeekMath (§4.1–4.2), Olmo 3 (§4.4–4.5, Table 49), OLMo 2 (Tables 16, 18), Qwen3 (§4.2, §4.5, Table 21), DeepSeek-R1 (abstract)"
---

# MP05 — RL with Verifiable Reward and Distillation

Fifth lesson: learning from self-generated rollouts when correctness can be verified automatically, and an alternative approach for small models. Preceded by preferences (MP04), followed by evaluation and merging (MP06).

## 📖 Foundation 1 — RLVR: reward from a verifier instead of a reward model

Tülu 3: reward v(x, y) = α on a correct answer, 0 otherwise, α = 10, PPO algorithm with KL penalty. Data: GSM8K train 7,473, MATH train 7,500, constraint-following instructions 14,973 (§6, Table 22). Olmo 3 adds verifiers: math (normalization + SymPy, 0/1), code (unit tests), instructions (1 only when all constraints are met), chat (LM judge) (§4.4.1).

## 📖 Foundation 2 — GRPO: no critic model, advantage relative to a group

GRPO samples a group G of responses to the same prompt and uses the mean reward of the group as the baseline instead of training a separate value model; advantage = (r − mean) / std (DeepSeekMath, §4.1). DeepSeekMath: LR 1e-6, KL 0.04, group size 64 (§4.2). Olmo 3 (OlmoRL) modifies GRPO: drops the KL loss, computes advantage without dividing by standard deviation (A = r − mean), discards groups with identical rewards (zero gradient), applies clip-higher 0.272; 7B: LR 1.0×10⁻⁶, group size 8, 1,400 steps (§4.4.1, Table 49). OLMo 2 used GRPO for 1B and 32B (§5).

## 📖 Foundation 3 — Distillation as an alternative for small models

Qwen3 trains 0.6B–14B models via distillation from a large teacher: first teacher responses (off-policy), then the student generates outputs and its logits are matched to the teacher via KL divergence (on-policy) (§4.5). For 8B, starting from the identical checkpoint: RL yields AIME’24 67.6 at 17,920 GPU-hours, while on-policy distillation achieves 74.4 at 1,800 GPU-hours (Table 21). Note that this 1,800 vs 17,920 GPU-hour comparison captures only marginal student compute and omits the RL teacher; marginal student training cost must be separated from end-to-end expenditure including teacher amortization. DeepSeek-R1 likewise demonstrates that reasoning patterns from large models can be distilled into smaller architectures (abstract).

## 🎣 Case 1 — The model satisfies the constraint without making sense

Tülu 3: with a low β = 0.01 on constraint-following instructions, the model generates nonsensical completions that satisfy the literal constraint, e.g., repeating the exact same word 25 times; lowering β generally degrades downstream averages (§6.2.1, B.4). Test: manual inspection of raw generations with the highest rewards alongside an out-of-domain control benchmark.

Rule: an RL reward function must verify what you truly care about; after training, inspect the top-reward rollouts directly.

## 🎣 Case 2 — RL on one domain degrades another

Olmo 3: applying RL exclusively on IFEval improves IFEval performance at the expense of AlpacaEval; a domain mixture preserves both; the mixture achieves lower training reward within each individual domain, but does not yield lower final evaluation scores (§4.5). Test: evaluate non-RL domain benchmarks before and after training.

Rule: training reward is not a metric of success; what counts is performance on unseen tasks and avoiding regressions outside the target domain.

## 🎣 Case 3 — Starting from DPO outperforms starting from SFT at matched reward

Tülu 3: RL initialized from a DPO checkpoint produces superior test scores compared to starting from SFT, even though both reach the same reward during training (§6.2.1, B.4). Olmo 3: SFT+RLVR reaches 71.9 versus SFT+DPO+RLVR reaching 74.1 (Table 22).

Rule: choose your RL initialization checkpoint based on downstream evaluation performance, not on how rapidly training reward increases.

## 🔁 Hypothesis on the Bench — Your Turn

> **Hypothesis:** "A 1–2B model is too small for RL; distillation is always superior."

✍️ Formulate at least two competing explanations with testable predictions (what evidence would refute them?). Hint: what parameter scale is evaluated in Qwen3, and what results did OLMo 2 achieve with a 1B model? Then compare your answers with hypotheses H3 and H4 in [Hypotheses.md](../Hypotheses.md). (Check the 🔑 afterwards.)

## ✅ Mini-Check (in your own words, then consult 🔑)

1. How does GRPO differ from PPO in the way it computes advantage?
2. What three modifications does OlmoRL introduce relative to canonical GRPO?
3. How many GPU-hours did RL require versus on-policy distillation for Qwen3-8B, what were the respective scores, and what does this comparison omit?
4. What diagnostic signs indicate that a model is gaming its reward function?

## 🧪 Practical Assignment — Hands-on Exercise

Objective: design a small-scale RL vs. distillation experiment on our model.

- [ ] **T1.** Select a task with automated deterministic verification in Polish (e.g., word problems with integer answers) and implement the verifier.
- [ ] **T2.** Partition the prompts into training and unseen test sets (compute the refutation threshold based on the sample size of unseen tasks).
- [ ] **T3.** Design two experimental arms with matched GPU budgets: GRPO vs. SFT trained on teacher generations.
- [ ] **T4.** Specify an out-of-task control evaluation (e.g., HellaSwag-PL) that must not show a regression.
- [ ] **T5 (Negative test).** Design an adversarial reward function that can be gamed through formatting tricks alone, and define how your evaluation pipeline will catch it.

**✅ Passed when:** the verifier is fully deterministic, unseen evaluation tasks are locked prior to training, and compute budgets across arms are strictly matched.

## 🔑 Instructor Key

- Competing explanations: the Qwen3 comparison is conducted exclusively at 8B scale and restricted to math/code domains; OLMo 2 1B demonstrated measurable improvements from RLVR (40.6 → 42.7, Table 16); distillation assumes access to a high-capability teacher in the target language; a distillation advantage may reflect transferred general reasoning, superficial mimicry of the teacher's formatting style, or differences in token volume. Resolving test: matched tasks under an identical GPU budget, Arm A = SFT on teacher rollouts, Arm B = GRPO; evaluate pass@1, pass@k, format-invariant extraction, and generalization to unseen splits (H4, metrics aligned with H3).
- Mini 1: GRPO replaces the learned critic/value model by setting the baseline to the mean reward across sampled group completions. Mini 2: eliminates the explicit KL loss penalty, computes advantage without standard deviation normalization (A = r − mean), and discards rollout groups with zero reward variance (also: clip-higher parameter, active sampling, token-level loss). Mini 3: RL required 17,920 h → AIME’24 67.6; distillation required 1,800 h → 74.4; the 1,800 vs 17,920 GPU-h figure reflects solely marginal student training and omits the teacher's RL training cost, so marginal student cost must be distinguished from full end-to-end cost including teacher amortization. Mini 4: training reward climbs steadily while accuracy on held-out tasks and general control benchmarks stagnates or drops; manual inspection reveals degenerate, nonsensical outputs that technically satisfy reward heuristics.
