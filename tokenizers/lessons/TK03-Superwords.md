---
type: course-lesson
id: TK03
title: "Superwords: tokens spanning beyond words, their gain, cost, and saturation"
status: draft
author: Arkadiusz Słota
date: 2026-12-07
tags: [science, tokenizer, superbpe, superword]
format: "our case -> rule; thesis on the table; mini-check; exercise; sparring; key"
---

# TK03 — Superwords

**Purpose of this lesson:** superwords are the main reason why v9 and tok64k beat v8 on JSON and agent sessions. You need to be able to explain how they are learned, how much they yield, what they cost, and why "more" stopped helping.

## 📖 Portion 1 — what a superword is

In standard BPE, the regex splits text into words (with a single leading space), so no single token can span across two words. A **superword** is a token that spans multiple words along with spaces and punctuation.

From TK01, the tool JSON under v9:
`{"` · `name":·"` · `get_` · `weather` · `",·"arguments":·{"` · `city` · `":·"` · `Krak` · `ów` · `"}}` → **10 tokens** (v8: 18).

Superwords in our setup, by the numbers (tokens with an internal space, vocabulary audit):

| tokenizer | tokens with an internal space |
|---|---:|
| v9 (16K superword budget) | 10,228 |
| v9-sw24k | 12,793 |
| v9-sw32k | 13,336 |

✅ Check: why do JSON and tool definitions gain the most from superwords?

## 📖 Portion 2 — how they are learned (two stages)

The recipe shared by SuperBPE (Liu et al. 2025) and Ania's method:
1. **Stage 1:** standard BPE on words (regex splits into words), up to a partial vocabulary size (in our case, 48,896 base tokens + 256 structural tokens).
2. **Stage 2:** relax the regex: merges are allowed across spaces and punctuation, **but never across newlines, indentation, or digits** (this is "within-line", Ania's variant), adding the remainder of the vocabulary (16,384 superwords).

Why "within-line": superwords spanning newlines would recreate the problem from TK02 (gluing the end of a line to the next one). Ania points to Apertus: superwords built on a regex that glues punctuation **slashed MBPP from 0.058 to 0.004**, whereas on a clean regex they were neutral (memo figure, an unverified secondary source we have not directly inspected). Superwords across punctuation on a clean split (our variant) have not yet been evaluated on a model. This is the primary hypothesis of the screen.

✅ Check: what would happen to code if superwords could cross newline boundaries?

## 📖 Portion 3 — how much they yield (without superwords vs with them)

Ania's numbers on her bench2 suite (B/token, higher = better):

| variant | PL | Term | code | agent |
|---|---:|---:|---:|---:|
| clean0: clean split, **without** superwords | 4.42 | 4.51 | 3.49 | 3.29 |
| cleanw8: + 8K superwords strictly from words (like Apertus) | 4.59 | 5.07 | 3.53 | 3.40 |
| **cleanl16: + 16K within-line superwords** | 4.77 | 5.33 | 4.05 | 4.87 |

**Conclusion:** the clean split alone costs compression (code −16% compared to v8), whereas within-line superwords recover it, and on agent traces they yield a massive leap (3.29 → 4.87).

Model-level evidence exists in the literature: SuperBPE at 8B, with the same 200K vocabulary and the same compute budget, yielded **+4.0 pp on average across 30 tasks (MMLU +8.2)** and 27% less inference compute. That is not our model, but it indicates the direction.

## 📖 Portion 4 — saturation: why more stopped helping

Today we measured (dev = our set, criterion prespecified before observing numbers):

| variant | 4-domain geom. mean | change |
|---|---:|---:|
| v9 (16K) | 4.784 | — |
| sw24k | 4.789 | +0.1% |
| sw32k | 4.789 | +0.1% |
| s2all (stage 2 run on the full sample instead of every 4th doc) | 4.791 | +0.15% |

My forecast before seeing numbers: agent +3–6%. It turned out to be +0.4%. **The forecast failed, and we record it as such.**

Why: an additional +8K budget added only 543 tokens with an internal space. Frequent multi-word phrases are finite; the extra slots end up consumed by rare merges. The competing hypothesis ("stage 2 sample was too small") yielded +0.15%, which is also below the 0.5% threshold. This aligns with BoundlessBPE (Schmidt et al. 2025): token distributions are heavily skewed toward frequent whole words, so expanding vocabulary size yields diminishing returns.

## 📖 Portion 5 — the cost of superwords: prompt boundaries
Superwords carry one hidden cost. When a prompt breaks off mid-phrase, the tokenizer segments it differently than it would the exact same text in its entirety (because it cannot see the subsequent text that the superword would have spanned). The model observed complete phrases during training, so at the prompt boundary it receives a "non-canonical" split.

Ania measured the percentage of word-truncated prompts that tokenize differently than in full text (PL / EN / code / agent): tok64k 12 / 19 / 27 / **59%**, v8 11 / 19 / 28 / 46%. The effect is strongest in agent traces, where superwords are most prevalent. By comparison, Llama 3 without superwords: PL 0.7%, code 20%.

**Implications:** during generation, it is beneficial to begin the completion at a boundary familiar to the model (e.g., a newline or a control token), or to employ "token healing" (backing up the final prompt token). This remains to be validated empirically with Slayer v9 in practice.

## 🔁 Hypothesis Under Review

**Hypothesis:** "Superwords are pure upside: fewer tokens, identical content."
Challenge this.

> 🔑 Key: (1) prompt boundary: up to 59% of agent prompts segment differently than in full text; (2) superwords consume slots that would otherwise go to base tokens, and infrequent superwords risk under-training (Magikarp); (3) across punctuation under a glueing regex, they degraded MBPP (though figures cited from Apertus via Ania's memo represent unverified secondary evidence; an indentation consistency proxy does not constitute model evidence against a +0.32 B/token prompt cost); (4) saturation: within a 64K vocabulary, adding further superwords yields diminishing returns. Conclusion: in-line superwords over clean token boundaries provide substantial compression gains (agent traces), offset by prompt boundary distortion; downstream model quality remains an open empirical question (screen). What would falsify this: v9 failing to outperform v8 in agent/JSON BPB at the 150M parameter scale. Note that deterministic file compression remains subject to document sampling uncertainty; enforcing a zero-margin PL ≥ v9 decision rule inherently favors the incumbent over alternatives, necessitating paired document bootstrap estimation and a prespecified practical tolerance margin.

## 🧪 Task

Compare v9 against v9-sw32k using the variant selection script (geometric mean across domains + guardrail conditions; recall that when compounding ratios, +10% and -9.09% cancel out, since $1.10 \times 0.90 = 0.99$), and prior to inspecting the output, write down your predicted percentage gain for sw32k on agent traces. Compare against your forecast.

## 🥊 Sparring

1. "Why didn't you allocate 32K superwords if agent traces benefit so much?"
2. "Superwords are merely an artificial trick designed to game compression benchmarks."
3. "What happens when a user cuts off a prompt mid-phrase?"

> 🔑 (1) Measured: +0.1% on average, while Polish slipped below v9 (failing the PL ≥ v9 guardrail); saturation: only +543 space-prefixed tokens gained for an extra +8K vocabulary budget. (2) SuperBPE reported downstream model gains (+4.0 pp at 8B scale, matched vocabulary and compute budget), and we evaluate this via a screening protocol with predefined scorecards prior to unblinding metrics. (3) It tokenizes non-canonically relative to training distribution (up to 59% of agent prompts in tok64k); we mitigate this by anchoring boundaries on newlines or using token healing, subject to empirical validation in practice.
