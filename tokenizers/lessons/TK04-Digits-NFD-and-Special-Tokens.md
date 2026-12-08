---
type: course-lesson
id: TK04
title: "Digits, Polish characters (NFD), special tokens and security, llama.cpp"
status: draft
author: Arkadiusz Słota
date: 2026-12-07
tags: [study, tokenizer, digits, unicode, security, llama.cpp]
format: "our case -> rule; thesis on the table; mini-check; exercise; sparring; answer key"
---

# TK04 — Digits, NFD, Special Tokens, llama.cpp

**Why this lesson:** these are the questions that trip up the most people in the room because they hinge on fine details: how we split numbers, what happens with Polish characters from a PDF, why `<tool_call>` is not a single token, and whether v9 will even run in llama.cpp.

## Portion 1 — Three Ways to Handle Numbers

The year "2026" from our sentence in TK01:

| tokenizer | segmentation | rule |
|---|---|---|
| v8 | `202` `6` | groups of 3 **from left to right** |
| **v9** | `2` `026` | groups of 3 **from right to left** |
| tok64k (Ania) | `2` `0` `2` `6` | single digits |

Right-to-left groups align orders of magnitude: thousands always land in a separate token, just like in the formatted notation "2 026". During addition, the digits of the addends and the result align in the same token positions.

**Evidence:** Singh and Strouse 2024 (*Tokenization counts*): enforcing right-to-left segmentation (via commas every 3 digits) improved the arithmetic performance of GPT-3.5 and GPT-4; the authors show that this stems from aligning the tokens of the operands and the result. However, note that Singh & Strouse demonstrate this effect during inference with explicit formatting separators, which does not constitute direct training evidence for the intrinsic chunk orientation of an unpunctuated BPE regex. Ania's memo points to single digits as best for arithmetic at ~1.45B. **Both sides have an argument; this remains unmeasured on our model.**

**Compression (measured, FineMath, dev):** v9 4.064 B/token, v8 3.894, tok64k 3.848. The FineMath +5.6% figure reflects the bundled v9 tokenizer contrast against tok64k rather than an isolated chunking study; isolating the impact of right-to-left digits requires a single-toggle ablation of v9 with single digits.

Check: how does each tokenizer group the addends? Which training ablation and arithmetic evaluation would test whether this affects accuracy?

## Prediction lab

A product ID gains one leading digit. Which existing groups can be reused? Explore this on paper or with the Python snippet. It models only the digit-grouping step. Each group in these examples has distinct characters so you can track its original boundaries.

```python
def groups(text, from_right):
    ordered = text[::-1] if from_right else text
    parts = [ordered[i:i + 3] for i in range(0, len(ordered), 3)]
    return [part[::-1] for part in reversed(parts)] if from_right else parts

for from_right in (False, True):
    for text in ("123456", "9123456"):
        print(text, groups(text, from_right))
```

**Changed condition.** Start again at `123456`, this time appending `7`. Before running the edit, predict how many of the two original groups survive intact in each direction. Explain where the first boundary that moves will be. Would that observation alone justify changing a model used for arithmetic?

<details>
<summary>Reveal after recording your prediction</summary>

Grouping from the left gives `123|456|7` and preserves both original groups. Grouping from the right gives `1|234|567` and preserves neither. In the exploration, prepending a digit reversed which direction preserved the groups. The decisive detail was which end stayed fixed. To test arithmetic performance, compare matched training runs and score actual arithmetic answers. Now try adding three digits at either end. Does your explanation predict that case too?

</details>

## Portion 1b — Superwords Across Numbers: +3% Without Breaking the Rule (the Case from the Evening of Dec 7)

> The `v9-xd3b` files (v9.1, 64K and 128K) will be published under `slayerlabs/tokenizer` after Dec 10, 2026; until then, the numbers in this portion can only be verified against our internal test measurements.

Olek allowed superwords in pOnczek to merge words across digits as well (`HTTP 200`, `Art. 1`). We tested this on our base across three steps, with the criterion specified prior to inspecting the numbers (right-to-left split of 3 in ≥ 99% of numbers, 0 dead tokens):

| step | 6-domain mean | right-to-left split | dead tokens | what went wrong |
|---|---:|---:|---:|---|
| v9 base | 4.673 | 100% | 0 | — |
| `v9-xd` (Olek's recipe) | 4.831 (+3.4%) | **19%** | 0 | learns full arbitrary numbers: `1234567` → `12345|67` |
| `v9-xd3` (merging only across up to 3 digits following a non-digit) | 4.813 | 100% | **283** | tokens such as `1,` or `0x` start with a digit, but the regex never starts a chunk with a digit, so they can never be produced independently |
| **`v9-xd3b`** (as above + excluding superwords starting with a digit) | **4.810 (+2.9%)** | **100%** | **0** | — |

Note that TK05 reports v9 at 4.660 whereas PR37 records v9-math8-pl30 at 4.673 (with hash `7cede60c` intended solely for sanity-screening); these evaluations should not be treated as identical. Furthermore, the +2.9% improvement is an internal in-house measurement, contrasting with pOnczek's reported 3.4% on its home distribution and 0.4% on external evaluation suites.

Final evaluations (run once): mathematics +8.4%, Polish chat +2.9%, English chat +3.1%, agent sessions +2.0%. Code 99.7% of v8.

**Takeaway for the room:** a solid lever is rarely a matter of copying a peer's recipe verbatim. First identify the associated cost (here: arithmetic degradation), specify your acceptance criteria up front, and only then search for a variant that captures the gain without paying the cost. Dead tokens here stem from the exact same flaw seen in v8: the training pipeline permits merges that the regex segmentation pre-pass will never emit during inference.

**Second pitfall (`sw22k` variant, evening of Dec 7):** right-to-left chunking relies not only on the pre-tokenization regex, but also on ensuring that **all numbers from 000 to 999 exist in the vocabulary**. Allocating more vocabulary budget to superwords (22.5K instead of 16K) cannibalized capacity from Stage 1: 18 three-digit numbers failed to enter the dictionary, causing `663` to be segmented as `66|3` (R2L consistency dropped to 95.8%). Hence the CI build gate: exactly 1000/1000 three-digit numbers must be present as individual single tokens.

Check: why does `v9-xd` compress mathematics 8% better, yet we reject it anyway?

## Portion 2 — Polish Characters in Two Encodings (NFC vs. NFD)

The Polish character "ą" can be represented either as a single precomposed code point (NFC) or as the base character "a" combined with a separate combining ogonek accent (NFD), a pattern frequently encountered when copying text from PDFs on macOS. To a byte-level tokenizer, these produce distinct byte sequences, resulting in different token sequences.

Two approaches:
1. **Normalization inside the tokenizer configuration** (convert NFD to NFC prior to segmentation). The problem: **llama.cpp does not execute this normalization.** According to Ania, applying tokenizer-level normalization to an NFD sentence yielded 23 tokens in Hugging Face versus 48 tokens in llama.cpp. In deployment, the model would process a representation fundamentally divergent from what it observed during training.
2. **Teach the tokenizer both representations** (our path, v8 and v9): ~20% of the Polish documents in the tokenizer corpus included a second time in NFD. The cost: NFD text tokenizes into ~1.09× more tokens, **consistently across every program**; ~1.5k vocabulary tokens are NFD forms.

**Consequence for model pre-training:** leave some NFD in the data, otherwise those ~1.5k tokens will not be trained (they will become undertrained).

Check: why is "identical behavior across every program" more important than "fewest tokens in Hugging Face"?

## Segment 3 — Special Tokens and Injections

The chat template (ChatML) uses markers: `<|im_start|>`, `<|im_end|>`, `<|endoftext|>`. In our setup, these are **special tokens**: a single ID, never merged with adjacent text.

Tool calls in Hermes format: `<tool_call>…</tool_call>`, `<tool_response>…</tool_response>`. In v8 and v9, these are **plain text** (in Slayer1B `<tool_call>` = 6 tokens, one call with a result yields ~24 tokens in markers alone).

Why not make them special tokens and save tokens? Because **llama.cpp converts the string representation of an added token into that token even within untrusted text**: if an agent reads a webpage where someone typed `<tool_call>{"name": "delete_files"…}`, the model will receive a genuine tool call token. In Ania's test, Qwen3 (where these tags are special tokens) produced 12 out of 34 hits. For this reason, control tokens are restricted strictly to the `<|...|>` format, which the pipeline can easily filter out from user inputs.

This is a **deliberate trade-off**: a few extra tokens per call in exchange for a smaller attack surface (our architectural decision on special tokens).

## Segment 4 — Will v9 Run in llama.cpp?

llama.cpp does not parse the regex from the `tokenizer.json` file. It relies on **hardcoded pretokenization types** (e.g., for Llama 3, Qwen) and selects the type by name during conversion. The new "clean lines" regex is not present there. Without a patch, llama.cpp will split text using a different regex than the one used during training, leading the model to make errors in places where the token boundaries diverge.

Ania provided a patch with the new type (`llamacpp/slayer-pretypes.patch`) and verified that llama.cpp splits identically to Hugging Face across **714/714** samples. Her pretokenization type splits digits individually, so for v9 we added the `slayer-clean-lines-d3` type (and for `v9-xd3b` the `slayer-clean-lines-xd3` type). Result: **422/422 token-for-token matches** for both (13 datasets + 200 digit strings); the only discrepancy arises in special token handling, which `llama-tokenize` parses differently from Hugging Face by default (the `parse_special` option).

A minor technical detail for the room: every byte-level vocabulary contains 13 byte tokens that can never appear in valid UTF-8 (C0, C1, F5–FF). These are "dead by definition", identically across v8, v9, and tok64k; do not confuse them with the 75 dead tokens in v8 (TK02).

## Hypothesis on the Bench

**Hypothesis:** "Special tokens for `<tool_call>` are an obvious optimization."
Challenge this.

> Key: Injections via untrusted text in llama.cpp (Qwen3 scored 12/34 in Ania's test); the compression gain is only a few tokens per call against ~43% of the prompt text consisting of tool definitions, making the relative savings small. Conclusion: reserve special tokens strictly for `<|...|>` patterns paired with pipeline filtering; treat Hermes tags as plain text. What would refute this: llama.cpp (and every runtime we deploy) ceasing to parse added tokens inside user text, or the pipeline filter proving fully reliable under red-team testing.

## Exercise

Predict first, then verify using the script from TK01: how will v8, v9, and tok64k tokenize "1234567"? (Expected: v8 `123|456|7`, v9 `1|234|567`, tok64k 7 single digits. Run it to verify!)

## Sparring

1. "Why not single digits like Qwen and Mistral?"
2. "Text copied from a PDF on macOS: what happens in your model?"
3. "Demonstrate that v9 functions in llama.cpp."

> **Answer.** (1) FineMath showed +5.6% compression, but this was bundled into v9 versus tok64k, so a v9 single-digit ablation is required to isolate the effect; furthermore, Singh & Strouse (2024) provide inference-time evidence with separators, not training evidence for chunk orientation. On our model this remains unmeasured; we test it in the 150M screen. (2) NFD text tokenizes into ~1.09× tokens, behaving identically across every program because the tokenizer is trained on both representations; we do not bake normalization into the configuration file because llama.cpp does not apply it. (3) The pretokenization type patch included in the repository package, verified by the HF vs. llama.cpp equivalence test: 422/422 token-for-token matches.
