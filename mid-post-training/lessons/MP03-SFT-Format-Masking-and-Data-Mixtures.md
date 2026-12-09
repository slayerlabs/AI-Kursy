---
type: course-lesson
id: MP03
title: "SFT: Conversation Template, Loss Only on Responses, Mixture, and Decontamination"
status: to-study
author: Arkadiusz Słota
date: 2026-12-06
tags: [learning, sft, instructions, decontamination, mixture]
format: "fundamentals; case with evidence -> test that catches it -> rule; hypothesis and competing explanations; mini-check; practical assignment; key"
source: "Sources.md: Tülu 3 (§3.2, §4.1–4.3, Tables 7, 10, 11, 14), Olmo 3 (§4.2, Table 47), SmolLM3 (Supervised Finetuning), LIMA (abstract), OLMo 2 (§5)"
---

# MP03 — SFT

Third lesson: fine-tuning on instruction–response pairs. Preceded by mid-training (MP02), followed by preferences (MP04). This lesson does not cover on-policy distillation (MP05).

## Foundation 1 — SFT trains the model to predict the demonstration response, so where you compute loss matters

During SFT the whole conversation (system prompt, user turns, tool outputs and assistant replies) is fed to the model, but the loss, the training signal, is computed only on the tokens the model will itself generate at inference: the assistant replies, including its tool calls. This is **loss masking**. The other tokens still serve as context the model reads, but the model's predictions of those tokens are excluded from the loss. The reason is that user turns and tool outputs are input the model never produces. Training on them would teach the model to predict text it does not write, such as the user's next question or the content of a tool result, and would dilute the signal from the replies we actually want to shape. SmolLM3 masks loss on user turns and tool outputs (full blog text). Tülu 3 also describes the aggregation method: instead of an average over tokens, it uses a **sum**, because with padding, gradient accumulation, and distributed training, averaging alters sample weighting; summed loss with an LR of 5e-6 performed best (§4.3.2). The paper does not specify the exact prompt masking location in Tülu 3 (Sources.md, Gaps).

## Foundation 2 — The mixture determines what the model knows after SFT

Tülu 3 uses 939,344 prompts from over a dozen sources (Table 7). Ablations on 8B (Table 10):

| Removed component | What drops |
|---|---|
| WildChat | average 60.1 → 58.9, AlpacaEval 12.4 → 7.5 |
| safety data | Safety 93.1 → 74.7, remainder virtually unchanged |
| Persona (constraint instructions) | IFEval 72.8 → 53.6 |

Every component corresponds to a specific capability, and its absence shows up on a specific eval. At the other end of the spectrum stands LIMA: 1,000 high-quality examples suffice to teach format (abstract).

## Foundation 3 — SFT hyperparameters are small and short

Tülu 3 (8B): LR 5×10⁻⁶, linear schedule, batch size 128, sequence length 4,096, 2 epochs; training longer than 2 epochs did not help (Table 11, §4.3.2). OLMo 2 required “significantly higher learning rates” than the Llama 3.1 recipe (§5). Olmo 3 Think SFT: 2 epochs “to avoid overfitting”, LR 5.0×10⁻⁵, 45.4B tokens, and the final checkpoint is a linear merge of two runs with different LRs (§4.2, Table 47). LR must be tuned via a sweep for your own model, not blindly copied.

## Case 1 — Results depend on the random seed more than it seems

Tülu 3, 8B: the same recipe with different seeds yields an average of 59.8–60.1, and the best “soup” at 60.2 does not always beat the best single run (Table 14). A difference of around 0.3 points therefore falls within seed variance. Test that catches it: at least two seeds for the variant intended to win.

Rule: compare the difference between SFT variants against seed variance, not against zero.

## Case 2 — The instruction set contains benchmark questions

Tülu 3 decontaminates using 8-gram prompt matching. A test instance is contaminated when more than 50% of its tokens match; they consider a training set contaminated when it covers more than 2% of instances in any evaluation. 11.3% of examples were removed from NuminaMath-TIR (§3.2, Table 8). Test: decontaminate before training, logging how many examples were removed from each dataset.

Rule: every SFT dataset undergoes decontamination against all evals, and the number of removed examples is recorded in the model card.

## Case 3 — A/B/C/D format as a pre-training admixture is not the same as SFT (our measurement)

Slayer1B 1.10, Part 1, received in its mixture CosmosQA, CommonsenseQA, and QASC with letter answers (“Answer: X”, in English): approx. 5M unique tokens, shown approx. 4 times (team estimate). The model card for `SlayerLab/Slayer1B-1.10` reports (1.09 → after Part 1 → after Part 2 without this data):

| Eval | n | 1.09 | after Part 1 | after Part 2 |
|---|---:|---:|---:|---:|
| MMLU-PL (answer letter) | 14,042 | 25.00 | 26.99 | 25.25 |
| Belebele-PL (letter, permuted) | 900 | 24.78 | 26.81 | 24.78 |

On this training trajectory, letter accuracy rose by about 2 percentage points and later returned close to 25%. Note, however, that on Belebele-PL, a 2.03 pp shift at n=900 is only about one independent standard error, meaning robust conclusions require paired response analysis; similarly, on MMLU-PL, moving from 25% to 27% could easily reflect answer-letter bias unless choices are systematically permuted. Furthermore, observing reversion in a single sequential training trajectory is confounded by other concurrent data changes between training phases. In packages c01–c16 of the SlayLiq corpus, such blocks account for ~5M tokens out of 85.6B (0.006%), with ~0.5M in Polish (team estimate from a sample). Test that catches it: evaluate letter accuracy across subsequent checkpoints, paired tests, and choice permutations, rather than relying on a single checkpoint. Contrast with the literature: brief fine-tuning on 32k multiple-choice questions with letters (SciQ, SWAG) teaches intermediate OLMo-1B checkpoints to output the letter, and performance scales from 10k to 50k examples without plateauing (“Fine-Tune on the Format First”, GEM 2025, https://aclanthology.org/2025.gem-1.46.pdf; read: abstract, §5 and §6.3).

Rule: verify formatting capability across subsequent training stages; a transient increase alone cannot establish that the model learned the format, and small shifts near chance must be checked against paired standard errors, choice permutation, and trajectory confounds.

## Would you buy more multiple-choice training data?

You have the checkpoints from Case 3 and enough compute to rescore them. Before opening the results, predict what would happen under each explanation: the model learned the answer-letter convention, or it became better at selecting the correct answer text. Choose the comparison that would change your next data purchase.

Score the same questions in three ways. First use the original letter prompt. Then rotate the options, updating the answer key for each rotation. Finally, omit the options from the prompt and score each candidate completion separately by log probability per character. Keep the question IDs paired across checkpoints. Inspect examples where the scoring methods disagree.

<details>
<summary>Discuss after recording your predictions</summary>

A gain that moves with the correct letter points to position bias. A gain that survives rotation but disappears when scoring answer text is consistent with learning the response format. Improvement under both formulations warrants a test on fresh questions before buying more data. Cloze scoring changes what context the model sees, so disagreement alone cannot identify a unique cause.

Hugging Face used cloze scoring in small pretraining ablations because letter-choice accuracy could stay near chance early in training. The three-way comparison above is a proposed diagnostic for our checkpoints. [The Smol Training Playbook, ablation evaluations](https://huggingfacetb-smol-training-playbook.hf.space/)

</details>

## Hypothesis on the bench — Your move

> **Hypothesis:** “For SFT, the more data, the better, so let’s throw in everything we have.”

Formulate at least two competing explanations with your own predictions (what would refute them?). Hint: look at LIMA, at decontamination, and at what an individual mixture component does in Table 10. Then compare with hypothesis H1 in [Hypotheses.md](../Hypotheses.md). (Then the answer key.)

## Mini-check (in your own words, then the answer key)

1. Why does Tülu 3 use summed loss instead of mean loss?
2. Which component of the Tülu 3 mixture is responsible for IFEval, and by how much does the score drop without it?
3. What thresholds define contamination in Tülu 3's decontamination process?
4. Why might a 0.3-point difference between two SFT recipes be meaningless?

## Practical assignment — perform it YOURSELF

Goal: Design a small SFT run for our model, with format control and contamination checks.

- [ ] **T1.** Choose an SFT goal (e.g., answering with letters A/B/C/D, hypothesis H1 in [Hypotheses.md](../Hypotheses.md)) and record the primary and control metrics.
- [ ] **T2.** Design three data variants (1 / 3 / 10M tokens) and describe how you will verify contamination against MMLU-PL and Belebele-PL.
- [ ] **T3.** Record which tokens you compute loss on and how you will verify this in code (e.g., printing the mask alongside the text for a single example).
- [ ] **T4.** Record your outcome prediction before the run (letter accuracy and cloze accuracy).
- [ ] **T5 (negative test).** Show an example where computing loss on the prompt as well teaches the model to repeat the question.

**Passed when:** variants differ only in token count, the mask is verified on a printed example, and the prediction is dated prior to the result.

## Key (for the tutor)

- Competing explanations: LIMA (1,000 examples teach format), contamination increases with every unfiltered dataset (NuminaMath-TIR −11.3%), components have targeted effects (Table 10), more data degrades TruthfulQA (Tülu 3, §4.2); gains from larger volume could be new domain knowledge, superficial format learning, or evaluation data leakage. Note that apparent gains or reversions in multiple-choice accuracy near chance (e.g., 25% to 27%) can be confounded: on Belebele (n=900), 2.03 pp is ~1 independent SE (requiring paired response evaluation), MMLU-PL shifts can reflect answer-letter bias without permuted choices, and recovery/reversion along a single trajectory is confounded by concurrent data changes. What resolves it: SFT branches of 0/1/3/10M tokens evaluated with format-robust metrics, paired tests, choice permutations, splitting facts present vs. absent in data, and paraphrased test questions (H1).
- Mini 1: Per-token averaging distorts example weighting under sequence padding, gradient accumulation, and distributed training.
- Mini 2: Persona IF, 72.8 → 53.6.
- Mini 3: >50% of test instance tokens matching an 8-gram; training dataset contaminated if covering >2% of any eval's instances.
- Mini 4: Seed variance spans 59.8–60.1.
