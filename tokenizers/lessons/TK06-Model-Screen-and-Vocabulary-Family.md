---
type: course-lesson
id: TK06
title: "On-Model Testing (BPB, Byte-Parity, Random Seeds) and the 64K/128K Vocab Family"
status: draft
author: Arkadiusz Słota
date: 2026-12-07
tags: [science, tokenizer, bpb, screening, family]
format: "our case -> rule; thesis on trial; mini-check; task; sparring; key"
---

# TK06 — On-Model Testing and the Vocabulary Family

**Why this lesson matters:** Compression is a promissory note; the model is the proof. You must be able to explain how to compare models trained with different tokenizers fairly and why vocabulary size is an architectural commitment that binds an entire model family for years.

## Segment 1 — Why We Do Not Compare Per-Token Loss

Cross-entropy loss is computed **per token**. A tokenizer that fragments text into finer-grained units has a higher frequency of trivial, highly predictable subwords (e.g., diacritics split from base letters), which yields an artificially **lower per-token loss**, even when the underlying language model is strictly worse.

Example from your A/B screen (`SlayerLab/TokenizerTest-32m-A/B`): Arm B segments more aggressively and achieves a lower bits-per-token score (4.395 vs. 4.668), yet produces a strictly **worse bits-per-byte** result.

**BPB (Bits Per Byte)** = $\frac{\sum -\log_2 p(\text{token}_i)}{\text{total UTF-8 bytes of target text}}$. Because the evaluation bytes remain identical across every tokenizer, BPB provides a strictly normalized, cross-vocabulary benchmark metric.

Check: Why does a "lower loss" fail to imply a "better model" when comparing different tokenizers?

## Segment 2 — The Protocol for Fair Comparison (TOK-AB-01 Spec)

1. **Strict Byte-Parity Across All Arms** (the same 11.77 GB of training text for every arm; the order in which each arm sees it is not shared, see the caveats in Segment 3b). Tokenizers with higher compression process fewer sequence steps, translating to lower total training FLOPs; these efficiency differences **must be reported separately**. A naive equal-FLOP comparison is biased when each arm decays its learning rate to the end of its own schedule (see Key Takeaway 2 below).
2. **Identical Model Architecture, Recipe, and Seeds.** Stage 1a: the Glint baseline adapted from your preliminary run (15 layers, $d=384$, 6 heads, SwiGLU FFN with multiplier 2.667, QK-norm, value residual, tied input/output embedding, context length 1024, Muon optimizer). Each arm utilizes a vocabulary size of 64K, rendering embedding parameter counts identical across arms. Counted with the exact run flags, the model has **~27M non-embedding / ~52M total parameters (embedding 48.6%)**: 51,744,782 in total, of which the $65\,536 \times 384$ embedding matrix is 25,165,824 and the rest 26,578,958. Throughout the course, "30M screen" is only a label for this stage; it refers roughly to the non-embedding size, not the total.
3. **BPB Evaluated on Fixed Held-Out Validation Bytes**, completely disjoint from pre-training corpora (TK05), partitioned across PL, EN, code, and agent domains.
4. **Three Seeds per Arm.** Empirical variance is estimated from the standard deviation across the three runs of the baseline tokenizer (v8). Note that a sample standard deviation derived from three seeds retains only two degrees of freedom ($df = 2$). A domain win was operationally defined as an improvement satisfying $\Delta \text{BPB} > \max(2 \times \text{SD}_{\text{seeds}}, 0.5\%)$.
5. **Pre-Registered Decision Rules Before Inference**, including: a tie across all domains triggers candidate selection via compression efficiency and dictionary hygiene alone, without advancing the candidate to the ~1B parameter evaluation stage. Note that this threshold logic represents an operational screening rule rather than formal statistical inference.

Arms: v7 (`3bfc3ad8`), v8 (`42fd6800`), v9 (`7cede60c`), and tok64k (`a50a17c0`). Totaling 12 runs on an 8× RTX 4090 cluster, starting 15:56Z 07.12, completing at ~01:00Z. Note that evaluating tok64k against v8 constitutes a bundled contrast that conflates multiple design interventions simultaneously.

Your earlier single-seed run (38.9M parameters): Arm A outperformed Arm B by 0.37% BPB on general validation and 0.94% on held-out set W, with the performance delta stabilizing past ~4 billion bytes. However, with $n=1$ seed, true signal could not be disentangled from run-to-run noise; a multi-seed protocol addresses this limitation.

With three independent normal seed observations, the baseline SD has two degrees of freedom. Its 95% interval for the population SD is approximately 0.52 to 6.28 times the observed SD. This describes uncertainty in SD, not a confidence interval on the threshold or the v9.1–v9 effect.

The follow-up, TOK-AB-02 version 1.1, is frozen and reviewed but not yet run (2026-12-09). It fixes seven weaknesses of TOK-AB-01: a BPB evaluator biased against weaker compression (18.8% more context cuts for v8), separate training orders per arm, a confounded equal-FLOP comparison, unseparated and partly overlapping validation data, a split error budget, leaking generation prompts, and a single scale. Arms: v9.1, its single-feature control PR #37 and v8, plus a conditional fourth arm (the compression-round winner, or "v9.1 without stage 2" if that round ends in STOP and the card moves to version 1.2). [Follow-up card TOK-AB-02](../cards/TOK-AB-02.md)

## Segment 3 — What Scale Is Sufficient?

- **10M Is Insufficient:** With a 64K vocabulary and hidden size $d=256$, the embedding layer alone consumes 16.8M parameters, resulting in an architecture dominated almost entirely by lookup tables rather than contextual transformer depth.
- **Empirical Literature:** Schmidt et al. (2024) evaluate 54 models at the 350M scale (alongside 1.3B and 2.4B runs). Lotz et al. (2025) demonstrate that 350M models predict rank-ordered tokenizer differences visible at 2.7B, showing that in multilingual regimes, relative ordering remains largely stable. However, transferring findings from 350M $\to$ 2.7B does not empirically validate extrapolation down to the 30M screen (~27M non-embedding / ~52M total parameters), where the embedding table is 48.6% of the entire model.
- **Code Signals Are Suppressed at Small Scales:** Benefits derived from clean syntactic splitting (e.g., pass@k on MBPP, Python indentation consistency) remain mostly latent until models scale to ~1B parameters. Consequently, Stage 1a decisions are strictly governed by PL and EN BPB, with code and agent domains tracked descriptively. Stage 1b (150M) and eventual ~1B evaluations require positive signal at earlier gates.

## Segment 3b — 30M Screening Results (07–08.12.2026, 3 Seeds, Script-Evaluated TOK-AB-01 Card Rules)

| BPB vs. v8 (lower = better) | PL | Term | Code | Agent | Training Steps | Historical nomination? |
|---|---:|---:|---:|---:|---:|---|
| **v9.1 (`v9-xd3b`)** | −0.11% tie | **−0.59% win** | −0.09% | −0.59% | **77,840 (−5.4%)** | **yes** |
| v7 | +0.10% tie | **−0.94% win** | +1.16% | −0.63% | 86,440 (+5.0%) | yes |
| v9 | +0.16% tie | −0.38% tie | +0.31% | −1.09% | 79,590 (−3.3%) | no (all ties) |
| tok64k | **+1.24% loss** | +0.03% tie | +1.66% | −0.09% | 81,190 (−1.4%) | no |

In Stage 1a, advancement was governed solely by PL and EN validation gates (Code and Agent were tracked without formal decision weight). Under these heuristics, v9.1 was nominated as it avoided underperforming v8 across all monitored domains while minimizing training steps.

Important methodological caveats apply to these screening results:
- **Statistical Significance vs. Heuristic Decision:** The margin between v9.1 on EN (−0.59%) and v9 on EN (−0.38%) is 0.21 percentage points. Given the standard deviation estimated with only $df = 2$, neither model reliably ranks above the other.
- **Multiple Comparisons:** Eight unadjusted pairwise comparisons were evaluated simultaneously across the table. Furthermore, Arm F (v9.1) was introduced post-hoc outside the original four-arm, 12-run TOK-AB-01 matrix. Its nomination must therefore be classified as exploratory rather than confirmatory.
- **Confounded Ablation:** Candidate v9.1 bundles multiple modifications simultaneously (including `math8`, `pl30`, and `xd3b`). Because these variables were not varied independently via single-toggle ablations, the effect of numeric superwords cannot be isolated from these screening results.
- **150M Scale Up Protocol:** Historical planning documents omitted v9 from downstream evaluations; an early revision proposed v7, v8, v9 and v9.1 with unpaired tests. The frozen TOK-AB-02 v1.1 replaces it: v9.1, PR #37 and v8 with one shared document order for all arms (see the card).
- **Seeds are not paired across tokenizers.** A common seed does not give a common batch order. The training sampler computes the number of windows from each arm's own token count (`nwin = (n - 1 - off) // block`) and permutes them, so each tokenizer sees the text in a different order; besides, a window under one tokenization is different text from a window under another. Seed-paired comparisons across arms are therefore invalid and only unpaired (Welch) tests apply, which is what the Holm table below uses. (Found by an independent critic review.)
- **The pre-registered rule ignored code and agent.** Code and agent make up 36% of the training data, yet the rule decided on PL and EN only, and the card's table dropped the flags that the screen's own script raised for those domains. v7 was flagged worse on code (+1.16%; every v7 seed, 0.7735 / 0.7748 / 0.7749 BPB, was worse than the worst v8 seed, 0.7680). v9 (`7cede60c`) was flagged better on agent (−1.09%; every v9 seed, 1.1661 / 1.1585 / 1.1643 BPB, was better than the best v8 seed, 1.1688). Under a rule over all four trained domains, v7 and v9 would swap places: v9 would be nominated and v7 would not. This is a limitation of the pre-registered rule, not a new verdict. (Found by an independent critic review.)

### The same screen with multiplicity correction

The table above applies the card's threshold rule to each comparison separately. Recomputed over all 15 runs (5 tokenizers × 3 seeds, identical bytes) with Welch 95% confidence intervals and Holm correction over the 8 comparisons against v8:

| BPB vs. v8 | PL: difference [95% CI] | PL: p_Holm | EN: difference [95% CI] | EN: p_Holm |
|---|---:|---:|---:|---:|
| v9.1 (`1088a860`) | −0.11% [−0.51; +0.29] | 1.00 | −0.59% [−1.07; −0.11] | 0.16 |
| v9 (`7cede60c`) | +0.16% [−0.30; +0.63] | 1.00 | −0.38% [−0.92; +0.15] | 0.48 |
| v7 | +0.10% [−0.32; +0.52] | 1.00 | −0.94% [−1.49; −0.39] | 0.12 |
| tok64k | **+1.24% [+0.84; +1.64]** | **0.01** | +0.03% [−0.44; +0.50] | 1.00 |

Only one finding survives the correction: **tok64k is worse than v8 on Polish**. Every other difference, including the EN "wins" of v9.1 and v7, is inconclusive at this scale.

![30M screen: BPB difference vs. v8 with Holm-adjusted p-values](../img/screen-30m-holm.png)

*Chart (labels in Polish). Each row is one tokenizer and language (PL or EN). The horizontal axis is the BPB difference against v8 in percent; lower is better. Dots are mean differences over 3 seeds and whiskers are Welch 95% confidence intervals. The grey band marks the card's ±0.5% threshold. Grey markers are inconclusive after Holm correction ("nierozstrzygnięte"); the single red marker (tok64k, PL) is the only significant result ("gorszy, broni się": worse, and the result holds). The asterisk marks v9.1 as added after the screen started, so its result is exploratory. The footer gives training steps at equal bytes: v8 82,310 and v9.1 77,840 (−5.4%).*

Key Takeaways:
1. **Compression $\neq$ Generalization Quality.** While tok64k posted the strongest Polish text compression on the development corpus, the resulting model exhibited the **worst** Polish BPB (+1.24% regression). A vocabulary that packs bytes more densely does not necessarily construct an inductive bias that is easier for a language model to optimize.
2. **Equal bytes do not mean equal compute.** A tokenizer that compresses better takes fewer steps on the same text (v9 takes 8.6% fewer steps than v7). A tie in BPB with fewer steps is therefore a compute saving. The card includes an auxiliary metric, BPB at matched FLOPs, but in this screen it **does not confirm the result**. Each arm decays its learning rate to the end of its own schedule (same bytes, different step counts). At $s^* = 77{,}840$ steps, v9.1's final step, v9.1 is fully decayed while v8 is only at 94.6% of its 82,310-step schedule, so v8's loss there is artificially high. The entire growth of v9.1's advantage at equal FLOPs (EN −0.59% → −0.75%, PL −0.11% → −0.27%) comes from v8's value changing, not v9.1's. This comparison favours the arm with the fewest steps. A fair equal-FLOP comparison needs v8 trained with a schedule ending at 77,840 steps. (Found by an independent critic review.)
3. **Read rules from the card, not from memory.** Two errors in the initial interpretation (after 2 seeds), both publicly corrected within 25 minutes: (a) the threshold must be computed from the variance of each domain separately (on the agent domain, 2·SD ≈ 1.1%, so −0.70% is a tie); (b) in stage 1a, **only PL and EN** are decisive. From then on, the verdict is computed by the evaluation script using the test card rules.
4. **"Right at the threshold" is not a result.** After 2 seeds, v9 had −0.50% on EN against a 0.5% threshold; after 3 seeds it was −0.38%, which constitutes a tie. If a "win" had been declared back then, it would have had to be retracted. Hence the "inconclusive" result in the decision rule (more seeds or scale, not interpretation).

Check: why is "v9 has a tie in BPB" still an argument in favor of v9?

## Chunk 4 — vocabulary family: why 128K for 1B → 4B → larger

Training cost per byte (Ania's formula): (2·N + 2·d·V) FLOPs per token / bytes per token. N = non-embedding parameters, d = hidden width, V = vocabulary size. Bytes per token from Ania's bench2: 64K = 4.73, 128K = 5.14 (geometric mean). [EST.]

| model (width) | 64K embeddings | 128K embeddings | cost per byte: 128K vs 64K |
|---|---:|---:|---:|
| 1B (2048) | 134M | 268M | **+4.1%** |
| 4B (3072) | 201M | 403M | **−3.2%** |
| 11B (4096) | 268M | 537M | **−5.6%** |

Measured (our dev): v9-128K averages **+10%** bytes/token compared to v9-64K; code is 3.92 vs v8's 3.72 (**+5%**), meaning the sole weakness of v9 vanishes at 128K.

**Why use one tokenizer for the entire family:**
- **draft / speculative decoding:** a small model proposes several tokens, a large model verifies them; requires **the exact same tokenizer** (a nested vocabulary is not sufficient, because the larger model chunks the same text into longer tokens);
- **logit distillation:** requires shared token IDs;
- **shared data and pipelines**, model scaling without a vocabulary transplant (Remek: a transplant is doable, but I wouldn't recommend it).

Current state: SlayLiq (LFM3, 125K) and Slayer (v6/v8) do not share a vocabulary. LFM3 is ruled out as a family tokenizer: Polish is 3.33 B/token vs 6.12 in Ania's 128K, which is **1.84× more tokens**.

## Hypothesis on the Bench

**Hypothesis:** "Let's just pick the tokenizer that yields the best result on our 1B model, and call it a day."
Challenge this.

> Key: (1) the optimum for 1B (64K) is not the optimum for 4B and larger (128K is cheaper per byte starting from ~4B); (2) changing the tokenizer later = vocabulary transplant or training from scratch; (3) speculative drafting and distillation require the same tokenizer across the entire family; (4) the 30M/150M screening resolves the tokenization segmentation method, not the vocabulary size, because a small model always favors a small vocabulary. Conclusion: choose the method from the screen, determine the size from the family compute budget; make the decision before launching the 4B model. What would falsify this: if the cost per byte at 4B were higher for 128K than 64K in actual throughput benchmarks.

## Exercise

Calculate the cost per byte yourself using the formula for a 3.5B model (d = 3072, N ≈ 3.3B) at 64K and 128K. Predict the sign of the difference before calculating.

## Sparring

1. "Your 30M screening is a toy. What is it supposed to prove?"
2. "Why aren't you comparing loss like everyone else?"
3. "Why 128K for the 1B model if it incurs a cost penalty?"
4. "Can the current Slayer1B serve as a speculative draft model for the new 4B?"

> **Answer.** (1) Stage 1a is historical protocol intended to resolve PL and EN (BPB, 3 seeds, identical byte data) and is directly comparable 1:1 with the earlier A/B test; it does not resolve code, and we state that explicitly; 150M and ~1B runs are triggered only after a clear signal. Note that in the 30M screen (a label: ~27M non-embedding / ~52M total parameters), 65,536 × 384 = 25.2M embedding parameters are 48.6% of the 51.7M total, meaning small-scale results must distinguish the historical screening rule from broader architectural inference, and Lotz transfer findings (350M to 2.7B) do not validate this scale. (2) Loss per token depends on how granularly the tokenizer segments text (your test: B achieves lower bits per token, but worse bits per byte); we compare BPB over identical raw bytes. (3) Because 1B is one member of a larger family: 1B pays ~4%, 4B gains ~3%, 11B gains ~6%, and speculative drafting as well as distillation require a shared tokenizer. (4) No: it uses the v6 32K tokenizer; a speculative draft model would have to be a new 1B model trained on the shared family tokenizer, for instance distilled from the 4B model.
