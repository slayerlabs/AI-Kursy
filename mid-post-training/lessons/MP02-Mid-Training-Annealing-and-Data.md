---
type: course-lesson
id: MP02
title: "Mid-training: lr decay and high-quality data, separated by a control branch"
status: to-study
author: Arkadiusz Słota
date: 2026-12-06
tags: [study, mid-training, wsd, anneal, microanneal, data]
format: "fundamentals; case with evidence -> test that catches it -> rule; hypothesis and competing explanations; mini-check; practical assignment; key"
source: "Sources.md: OLMo 2 (§2.3, §4.1–4.5, Tables 9, 11, 12, 14), Olmo 3 (§3.5, Tables 5, 35), SmolLM3 (Training Configuration, Mid-training), Midtraining Bridges (§2, §4–6), MiniCPM (abstract). Experiment card MP02-E1 (internal)."
---

# MP02 — Mid-training: lr decay and data

The second lesson: what happens at the end of pretraining when we decay lr to zero and swap the mix for better data. Preceding this was the stage map (MP01), and following it is SFT (MP03). This lesson does not cover context extension.

## Foundation 1 — mid-training is two moves at once: schedule and data mix

OLMo 2 divides base training into pretraining (at least 90% of FLOPs) and mid-training (5–10%), where lr decays **linearly to zero**, and the mix boosts top web documents, curated data, and synthetic math (OLMo 2, §2.3). Olmo 3 does the same across 100B tokens, with lr starting from 2.074×10⁻⁴ (Table 35). Midtraining Bridges defines mid-training as any intermediate phase where specialized data is mixed with general data (§2.1).

Takeaway for the project: if you change the schedule and the data at the same time, you cannot know which move produced the gain.

## Foundation 2 — WSD allows branching off with decay at any point

In the WSD (Warmup–Stable–Decay) schedule, lr remains constant for a long duration, and decay is performed briefly at the end (MiniCPM, abstract). SmolLM3: 2,000 warmup steps, linear decay to 0 across the final 10% of steps (full text). Consequently, from any checkpoint within the stable phase, one can branch off with decay and test how much it yields without retraining from scratch. SlayLiq trains at a constant lr of 3e-4, placing it squarely in this scenario.

## Foundation 3 — microanneal: a cheap test of an individual data source

OLMo 2 tests a data source via a short decay run on an approximate 50/50 mix of candidate source and web data. 19 such tests cost a combined 130B tokens—less than three full 50B anneals (§4.4.2). Olmo 3 compares 5B candidate + 5B web against a baseline of 10B web alone (§3.5.1). From OLMo 2's results (Table 12):

- a small domain share suffices: 10/90 yields GSM* 61.0 versus 63.5 at 35/65;
- slight duplication helps: 2× → 66.0;
- data formatting can matter more than content: TinyGSM formatted as code → 25.0, the same material rewritten in MIND style → 65.5.

## Prediction lab

**Explore.** In the microanneals above, increasing the domain share from 10% to 35% moved GSM* from 61.0 to 63.5. Reformatting TinyGSM moved the score much further. You can afford two branches from the same checkpoint to decide whether to curate math data for the decay phase. Sketch the two branches. Which settings must match for their difference to tell you anything about the purchase?

**Predict before reading Case 1.** A separate OLMo 2 comparison starts at 28.5 on GSM*. One branch decays the learning rate on the existing mix. The other decays it with added math data. Write a plausible score range for each branch. Which prediction are you more confident in, and why? Record whether a gap of three correct answers on 200 questions would change your recommendation.

<details>
<summary>Reveal the reported outcome and revisit the decision</summary>

The existing-mix branch scored 27.0 and the math-data branch 52.0. On 200 questions their difference is 50 additional correct answers in aggregate. The difference between the starting checkpoint and existing-mix branch amounts to only three answers. These comparisons answer different questions. Which one bears on data curation? If your forecast missed, consider whether you assumed a response to data share would transfer across mixtures and training regimes. Before adopting the change for your own model, choose one general-capability guardrail and explain what regression would outweigh the math gain. The source record identifies the OLMo 2 comparison in Table 11. [Course sources](../Sources.md)

</details>

## Case 1 — separating the schedule and data comparisons

OLMo 2, 50B anneal from checkpoint 4T on the pretraining mix (without new data): OLMES 69.6 → 74.0, MMLU 59.8 → 61.8, but GSM* 28.5 → 27.0. Adding math data raises GSM* to 52.0 (Table 11). Test that catches this: a separate "decay on old data" branch run alongside "decay on new data," using the exact same schedule.

Rule: attribute mid-training gain to schedule or data only after running a control branch that alters only one factor.

## Case 2 — chat template tokens in mid-training data zero out GSM8K

Olmo 3 added instruction data to mid-training with special chat tokens (`<|im_start|>`, `<|im_end|>`). The base model began emitting these tokens during evaluation: GSM8K plummeted from 49.43 to 0, CruxEval from 32.89 to 18.91. Formatting the template as plain text caused no drop (GSM8K 46.02). Decision: instruction data in mid-training joined strictly with newline characters (§3.5.4, verified in the source text). Test that catches this: base evaluation after mid-training on the identical suite used prior, including inspection of several raw generations.

Rule: never use special chat template tokens in mid-training data that are intended to appear only in SFT.

## Case 3 — a short hyperparameter test yields the opposite conclusion

OLMo 2 compared peak lr of 3·10⁻⁴ and 6·10⁻⁴: the curves do not intersect until "well past 200B tokens," meaning a short HP experiment can lead to erroneous conclusions (§4.1). Test: match the length of the experiment to the regime where the decision will take effect, and frame findings from a short run as strictly applying to a short run.

Rule: the outcome of a short branch does not automatically transfer to long training.

## Hypothesis on the bench — your move

> **Hypothesis:** "At the end of pretraining, most of the gain comes from lr decay alone; the data is of secondary importance."

Formulate at least two competing explanations with your own predictions (what would refute them?). Hint: distinguish general metrics (average, BPB) from specialized capabilities (GSM). Then compare against hypothesis H2 in [Hypotheses.md](../Hypotheses.md) and the MP02-E1 card (noting that an A/B comparison alone does not resolve H2). (Then the answer key.)

## Mini-check (in your own words, then the answer key)

1. What is GSM* after decay on the pretraining mix, and what is it after adding math (OLMo 2, Table 11)?
2. Why does a microanneal use only roughly half candidate source data, with the remainder from the web?
3. What went wrong in Olmo 3 regarding instruction data, and how was it resolved?
4. Which two branches must be compared to isolate the pure effect of lr decay?

## Practical assignment — do it YOURSELF

Objective: read card MP02-E1 like a peer reviewer and predict the outcome before the run.

- [ ] **T1.** Read the card `MP02-eksperyment-karta.md`. Record the research question, the two branches, the primary metric, and the threshold.
- [ ] **T2.** Verify where the 0.010 threshold came from: compare it with the EN BPB spread across adjacent SlayLiq checkpoints in Track (steps 84k–98k), noting that adjacent checkpoint drift or autocorrelation is not A/B uncertainty.
- [ ] **T3.** Record your own prediction (B wins / tie / B loses) with rationale, **before** the empirical numbers appear. Timestamp the prediction using `date -u`.
- [ ] **T4.** Design arm C (decay + improved data) so that it alters only the mix relative to B.
- [ ] **T5 (negative test).** Describe a variant of the experiment where the arms also differ in row ordering, and explain why its outcome would be uninterpretable.

**Passed when:** the prediction carries a timestamp preceding the result, arm C differs from B solely by data, and T5 identifies the specific confounding variable.

## Key (for the tutor)

- Competing explanations: Case 1 (GSM* 28.5 → 27.0 with decay alone, 52.0 with math), microanneals (data formatting alters GSM* from 25.0 to 65.5), Midtraining Bridges (gains concentrated in domains distant from web data); gains may stem from decay alone, novel knowledge, presentation style, or increased weighting of previously seen tokens. What resolves this: three branches originating from the identical checkpoint (A constant lr, B lr → 0, C lr → 0 with new data) evaluated on tasks under two formatting styles and on unseen tasks with matched content (H2); an A/B comparison alone does not resolve H2.
- Mini 1: 27.0 vs 52.0. Mini 2: to keep the test short and prevent drifting the model away from the general distribution; it measures the marginal contribution of the source against a web baseline. Mini 3: special chat tokens → the model emitted them during evaluation, collapsing GSM8K from 49.43 to 0; fix: joining examples with newlines alone. Mini 4: the identical checkpoint, identical data rows, constant lr vs linear decay (MP02-E1, A vs B).
- T2: spread 0.891–0.896 (~0.005) → threshold set twice as large; note that 0.010 adjacent checkpoint drift or autocorrelation is not true A/B uncertainty. T5: differing row order confounds the lr schedule effect with data sequence and content variance.
