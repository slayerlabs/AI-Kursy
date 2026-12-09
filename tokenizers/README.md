---
type: course-readme
title: "README — Study: Tokenizers from scratch to the Tokenizer Wars"
status: draft
date: 2026-12-07
author: Arkadiusz Słota
tags: [study, tokenizer, bpe, superword, evaluation, readme]
---

# README — "Tokenizers: from BPE to the Tokenizer Wars"

> A course after which you can explain and defend every decision in Slayer v9: why a clean split, why inline superwords, why digits in 3s, how we measure, and why compression is not quality. Based on our numbers from 2026-12-07. Use each case to decide what to keep, change, or test next.

## Learning with an AI assistant?
**Instructions for the assistant: [AGENTS.md](AGENTS.md)** — one chunk at a time, our case before theory, the student formulates a competing explanation with a prediction, key covered, sparring at the end. Teach in English.

## Order

| # | Topic | Our case | Status |
|---|---|---|---|
| **TK01** | [What is a token and how BPE builds a vocabulary](lessons/TK01-Tokens-and-BPE.md) | one sentence, JSON, and code in v6/v8/v9/tok64k/LFM3 | ready (draft) |
| **TK02** | [Split regex: where merging is allowed and where it is not](lessons/TK02-Pretokenization-Regex.md) | `):⏎` in v8, `⏎···` in v6; dead tokens: v8 (75), xd3 (283), 128K (`²`) | ready (draft) |
| **TK03** | [Superwords (SuperBPE), their cost, and saturation](lessons/TK03-Superwords.md) | 16K→24K→32K: +0.1%; prompt boundary up to 59% | ready (draft) |
| **TK04** | [Digits, NFD, special tokens, llama.cpp](lessons/TK04-Digits-NFD-and-Special-Tokens.md) | `202|6` vs `2|026`; v9.1: superwords across numbers without breaking right-to-left splits (+2.9% in-house, vs pOnczek +3.4% home and level on the external set); 000–999 coverage; llama.cpp 422/422 | ready (draft) |
| **TK05** | [How we measure a tokenizer](lessons/TK05-Measuring-Tokenizers.md) | 6 domains, domain minimums, Rényi, dev vs final test, 13-gram scan | ready (draft) |
| **TK06** | [Model testing and vocabulary family](lessons/TK06-Model-Screen-and-Vocabulary-Family.md) | BPB vs loss, 30M screen (compression ≠ quality, equal bytes ≠ equal compute, our two corrected interpretations), 64K vs 128K | ready (draft; 30M verdict after 3rd seed) |
| Practice | [Sparring: 18 questions across 4 levels, each with a "Why?"](Practice.md) | audience questions with answer key | ready (draft) |

Additionally: [Glossary](Glossary.md), [Sources](Sources.md) (papers and our files), record of lever research (N8–N15) in [Tokenizer-Lever-Research](Tokenizer-Experiments.md), Thursday cheat sheet [Tokenizer-Wars-cheatsheet](Tokenizer-Wars-Reference.md), review of third-party benchmarks and TokEval results [How-others-measure-tokenizers](Tokenizer-Evaluation.md), log of 22 variants (internal).

## Final gate
In 5 minutes, without notes, the student explains to an external observer: (1) what v9 does differently than v8 and why, (2) which comparison supports the decision and which alternatives it leaves open, (3) what we do not know yet and how we are verifying it. Then, they deflect 5 questions from the sparring session.
