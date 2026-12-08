---
type: course-lesson
id: TK01
title: "What a token is and how BPE builds a vocabulary"
status: draft
author: Arkadiusz Słota
date: 2026-12-07
tags: [science, tokenizer, bpe]
format: "our case -> rule; hypothesis on the bench; mini-check; exercise; sparring; key"
---

# TK01 — What a token is and how BPE builds a vocabulary

## 📖 Portion 1 — the same text, five tokenizers

Polish sentence, 70 UTF-8 bytes: "Faktura wpłynęła 3 marca 2026 r., termin płatności wynosi 14 dni."
English meaning: “The invoice arrived on March 3, 2026. Payment is due in 14 days.” The counts below use the original sentence.

(`·` = space; measurement 2026-12-07)

| tokenizer | tokens | how it splits |
|---|---:|---|
| v6 (32K, Slayer1B) | 17 | `F` `aktu` `ra` `·wpły` `nęła` `·3` `·marca` `·20` `26` `·r` `.,` `·termin` `·płatności` `·wynosi` `·14` `·dni` `.` |
| v8 | 20 | … `·` `202` `6` … `·` `14` … |
| **v9** | **18** | … `·` `2` `026` `·r.,` … `·dni.` |
| tok64k (Ania) | 21 | … `·` `2` `0` `2` `6` … `·` `1` `4` … |
| LFM3 (SlayLiq) | 24 | … `·wp` `ł` `yn` `ęła` … `·pł` `at` `ności` … |

**Rule:** a token is a chunk of bytes that the tokenizer has in its vocabulary. The model sees only token IDs. Fewer tokens for the same text = cheaper (training, inference) and more text fits in context. But how it splits matters just as much as how many tokens it produces.

✅ Check: why does LFM3 need 24 tokens while v9 needs 18? (hint: `·wp|ł|yn|ęła`)

## 📖 Portion 2 — BPE in four steps

BPE (Byte Pair Encoding) builds a vocabulary from a corpus:
1. Start: 256 tokens, one for each byte. Any text can be encoded, even emoji or invalid UTF-8 (this is "byte-level").
2. Count which **pair of adjacent tokens** occurs most frequently in the corpus (e.g., `n` + `a`).
3. Add the pair as a new token (`na`) and record the merge rule. Repeat steps 2–3.
4. Stop when the vocabulary reaches the target size (for us, 65,536).

Encoding new text = applying those same merges in the exact same order.

**Consequence:** the vocabulary reflects the **corpus**. Cleanly segmented Polish = lots of Polish in the tokenizer's training corpus. LFM3 was trained mostly on other languages, so `płatności` fragments for it into `·pł|at|ności`.

✅ Check: what happens to JSON if there is no JSON in the tokenizer's corpus?

## 📖 Portion 3 — the same JSON across five tokenizers

`{"name": "get_weather", "arguments": {"city": "Kraków"}}` (57 B):

| tokenizer | tokens |
|---|---:|
| v6 | 23 |
| LFM3 | 19 |
| v8 | 18 |
| **v9** | **10** (`{"` `name":·"` `get_` `weather` `",·"arguments":·{"` …) |
| tok64k | 9 |

v9 and tok64k have **superwords**: a single token spans multiple words along with punctuation (`",·"arguments":·{"`). That is TK03. On real agent sessions (tool definitions make up ~43% of the prompt text), this gives v9 +20% compared to a tokenizer trained solely on those sessions.

## 🔁 Hypothesis on the bench

**Hypothesis:** "A better tokenizer = fewer tokens for the same text."
Your turn: challenge it.

> 🔑 Key (for the tutor): counterarguments the student should identify: (1) **how** it splits also matters: v8 has tokens gluing `):` to a newline, which literature links to code syntax errors (TK02); (2) tokens that the model rarely sees end up undertrained (Magikarp, TK05); (3) Schmidt et al. 2024: fewer tokens ≠ better model downstream performance; (4) the downstream model is the ultimate arbiter (TK06). Conclusion: compression is a necessary condition, not a sufficient one; what would falsify it: model BPB evaluated on the exact same bytes.

## 🧪 Exercise (5 min)

Run the comparison on your own sentence (modify the text in the script from portion 1). Before running it, write down your prediction: which tokenizer will yield the fewest tokens for your sentence, and why?

## 🥊 Sparring (answer as in an oral defense)

1. "Qwen has a 152K vocabulary; yours is 64K. Why would yours be any better?"
2. "This is just counting tokens; anyone can do that."

> 🔑 Key: (1) On Polish, Qwen3 achieves 2.92 B/token (Ania's bench2), while v9 achieves 4.77; an enlarged vocabulary doesn't help if it is "spent" on other languages; on a colleague's agent sessions, v9 reaches 3.92 characters/token vs Qwen3's 3.24 characters/token (note: characters/token is not identical to UTF-8 bytes/token). (2) We measure far more: dead tokens (v8: 75, v9: 0), distribution uniformity (Rényi), test set disjointness (13-gram scanning), and downstream quality is decided on the model itself (a screen with a pre-registered card before looking at the numbers).
