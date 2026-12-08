---
type: course-lesson
id: TK02
title: "Split Regex: Where Merging Is Allowed, and Where It Isn't"
status: draft
author: Arkadiusz Słota
date: 2026-12-07
tags: [learning, tokenizer, regex, pre-tokenization]
format: "our case -> rule; claim on the bench; mini-check; task; sparring; key"
---

# TK02 — Split Regex: Where Merging Is Allowed, and Where It Isn't

## 📖 Portion 1 — Before BPE Merges Anything, the Text Is Cut by a Regex

Before BPE, the tokenizer slices text into chunks (pre-tokenization) according to a regular expression. **BPE never merges across a chunk boundary.** The regex therefore dictates which tokens can possibly come into existence in the first place.

Consider the same code snippet, `def f(x):⏎····return x + 1⏎` (`⏎` = newline, `·` = space):

| tokenizer | how it slices the end of the first line and indentation |
|---|---|
| v6 | `):` · `⏎···` (newline glued to indentation) |
| v8 | `):⏎` (colon glued to newline) · `···` |
| **v9** | `):` · `⏎` · `···` (newline isolated) |
| tok64k | `):` · `⏎` · `···` |

**The "clean split" rule** (v9, tok64k): a newline character never merges with punctuation or indentation.

✅ Check: how many "punctuation + newline" tokens do v8 and v9 have? (Our vocabulary audit: v8 **589**, v9 **0**, tok64k 4; "newline + indentation": v6 **44**, v8 **26**, v9 **0**)

## 📖 Portion 2 — Why This Matters for Code

When `):⏎` is a single token, a model that intends to terminate the line must "know in advance" that a newline follows the colon, rather than making that decision independently. Furthermore, `⏎···` conflates the "end of line" decision with the "what indentation depth" decision into a single symbol.

Literature evidence (compiled in a memo referenced by Ania; note that these MBPP and `IndentationError` figures are unverified secondary evidence rather than primary sources we have personally vetted, so treat them as an indicative direction rather than an established certainty):
- removing solely the attachment of `\n` to punctuation raised MBPP from 0.086 to 0.230 at identical BPB (~1B);
- merging `\n` with indentation yielded 86% of generations terminating in `IndentationError`.

This is why we measure the rate of `IndentationError` in our screening suite (card TOK-AB-01). With 30M models we are unlikely to observe a distinct signal, but something may emerge at 150M.

## 📖 Portion 3 — Where the 75 Dead Tokens in v8 Came From

v8 was built in two stages: standard tokens first, followed by superwords. The superword stage **received a different split rule than the runtime encoder**: it merged words across apostrophes (`·don't`, `I'm`, `·It's`). Meanwhile, the v8 regex during encoding **consistently splits before `'`**. As a result, such a token can never be produced from raw text: it occupies a slot in the vocabulary and in the embedding table, yet the model can never encounter it.

How to detect this: for every token, encode its own text string. If the output is not that single token itself, it is dead. (v8: 75, v9: **0**; in v9 this check serves as an automated build gate.)

**The identical flaw resurfaces in new disguises:** v8 and two cases from the evening of 2026-12-07.

| variant | dead tokens | what training merged, but encoding splits |
|---|---:|---|
| v8 | 75 | `·don't`; regex splits before `'` |
| `v9-xd3` | 283 | `1,` `0x`; regex never initiates a chunk with a digit |
| `v9-xd3b-128k` | 2 | `²Ä`; `²` also classifies as a "number" (`\p{N}`), whereas the training filter only checked digits 0–9 |

The pattern: **every pre-tokenization rule in the training stage must be identical to the rule used during encoding**, down to Unicode character classes. This is why "0 unreachable tokens" is verified after every tokenizer build, even following minor adjustments.

✅ Check: why is an unreachable dead token a net loss even if the model still trains and runs properly?

## 📖 Portion 4 — The Cost of a Clean Split: Newlines in Prompts (2026-12-08)

A clean split comes at a price. Across 2,575 Polish prompts from WildChat, a competing-hypotheses evaluation demonstrated that **flattening the formatting** (converting newlines and trailing line spaces into a single space) improves compression for v9.1 by **+0.32 B/token**, whereas for v8 the gain is only **+0.04 B/token**. Emojis and Markdown markers do not differentiate the tokenizers. Note that an indentation consistency proxy does not constitute model evidence against this +0.32 B/token prompt cost.

Mechanism: v8 merges punctuation with subsequent newlines (`)\n`, ` {\n`, `.\n`, `:\n`, totalling ~11,000 such tokens across these prompts), whereas v9.1 **consistently isolates the newline** (the defining behavior of the "clean split"). Within prompts containing newlines, whitespace-only tokens constitute 12.6% of all tokens in v9.1, compared to 6.9% in v8.
This is not an argument against a clean split, but rather a **cost on the other side of the scale**: that same isolation yields more consistent indentation in code (TokEval: 0.32 vs 0.16; note that memo figures on indentation consistency serve only as a proxy metric and do not provide model-level evidence against a +0.32 B/token prompt cost). Whether it is worth relaxing (e.g., end-of-line punctuation with `\n`) will be determined by downstream 150M model evaluations (indentation errors, MBPP; treat memo MBPP/IndentationError figures as unverified secondary evidence), not raw compression.

✅ Check: why is the result "v9.1 loses out on prompts due to newlines" insufficient on its own to warrant changing the regex?

## 🔁 Hypothesis on Trial

**Hypothesis:** "The regex is merely an implementation detail. The vocabulary is all that matters."
Refute this.

> 🔑 Key: The regex determines which tokens can be formed in the first place (BPE does not cross chunk boundaries) and dictates how the model breaks down decisions (e.g., emitting a newline separately from an indentation level). Our evidence: 589 vs 0 punctuation+`\n` tokens (v8 vs v9); 75 dead tokens resulting from an inconsistent stage-split regex pipeline. Schmidt et al. 2024: pretokenization significantly impacts downstream model performance. What would falsify this: no difference in code BPB or `IndentationError` rates between v8 and v9 at the 150M scale (card TOK-AB-01; note that the historical 150M plan omitted v9, whereas the revised protocol includes v7/v8/v9/v9.1 evaluated across matched seeds and documents, reporting paired uncertainty).

## 🧪 Task

Predict before running: how many tokens will v8 yield versus v9 for `if x:\n    return y\n`? Then verify using the script from TK01 (chunk 1).

## 🥊 Sparring

1. "Your clean split increases the token count in code. What is the point?"
2. "How do you know those 75 dead tokens are actually a problem, given that v8 worked fine?"

> 🔑 Key: (1) Yes, the clean split on its own carries a compression penalty (in Ania's clean0 run: code −16% compared to v8); within-line superwords recover this deficit (v9 code reaches 98.1% of v8 at 64K, and +5% at 128K); in exchange, the model does not conflate the decision of "end of line" with "indentation level." (2) A dead token represents an embedding table row that the model never trains; during inference, it does not break generation directly, but it wastes allocated vocabulary capacity. Glitch tokens (Magikarp 2024) represent a closely related failure mode stemming from rarely observed tokens.
