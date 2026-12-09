---
type: course-lesson
id: TK05
title: "How we evaluate a tokenizer without fooling ourselves"
status: draft
author: Arkadiusz Słota
date: 2026-12-07
tags: [science, tokenizer, evaluation, methodology]
format: "our case -> rule; thesis on the table; mini-check; exercise; sparring; key"
---

# TK05 — How we evaluate a tokenizer

**Why this lesson matters:** every metric reported in TK01–TK04 is only as credible as the evaluation methodology behind it. The most common pushback in peer reviews is: "you overfit to your benchmark." This lesson documents our measurement framework: what we measure, on which corpora, in what sequence, and how we handle empirical discrepancies when predictions fail.

## Segment 1 — primary metric: bytes per token

**B/token** = total UTF-8 bytes of text / total token count (excluding the initial BOS token). A higher value indicates fewer tokens needed to encode the same raw text.

We evaluate strictly **per domain**: domain total UTF-8 bytes / domain total tokens (not the unweighted mean of per-file ratios, which would assign equal influence to short and long documents). Dev split domains (active since 2026-12-07 16:05Z): Polish, English, code (10 languages), agent workloads (tool invocations, JSON schemas, diff patches), **mathematics, and chat dialogues** (real-world user turns). Note that characters per token (such as 3.92 vs. 3.24) reflects script-level graphemes, which differs fundamentally from UTF-8 bytes per token.

For composite rankings, we report the **geometric mean** across domain aggregates:
$$\text{GM} = \left(\prod_{i=1}^{k} \text{B/token}_i\right)^{1/k}$$
This formulation penalizes domain degradation symmetrically across relative scale changes (a +10% gain and a -9.09% drop cancel out to a ratio of 1.0; note that a +10% boost followed by a -10% decline yields $1.1 \times 0.9 = 0.99$).

| | PL | Term | code | agent | math | chat | geometric mean |
|---|---:|---:|---:|---:|---:|---:|---:|
| v8 | 4.991 | 5.222 | 3.721 | 4.351 | 3.894 | 4.774 | 4.457 |
| **v9** | 5.252 | 5.552 | 3.652 | 4.921 | 4.064 | 4.806 | 4.660 |
| tok64k | 5.379 | 5.284 | 3.664 | 4.758 | 3.848 | 4.663 | 4.552 |

*(Note on artifact traceability: the v9 row in this dev v2 table, 4.660 B/token, is `7cede60c` (`v9-cleanl16d3`), the same tokenizer as arm C (v9) of the 30M screen. The 4.673 B/token "v9" baseline in TK04, N13 and PR #37 is a different tokenizer: `1136fd93` (`v9-math8-pl30`). Do not treat the two numbers as one artifact. Although tokenization on static files is deterministic, document sampling uncertainty remains across corpus draws; applying a zero-margin threshold $\text{PL} \ge \text{v9}$ inherently favors the incumbent baseline, so candidate selection must rely on paired document bootstrap confidence intervals and prespecified practical equivalence margins. In mathematical text, while bundled contrasts between v9 and tok64k showed a +5.6% difference on FineMath, isolating the contribution of numeric token merges requires single-digit ablation experiments; furthermore, separator-based inference studies such as Singh & Strouse cannot be taken as training-time evidence for digit-chunking orientation.)*

Mini-check: Why do we use the geometric mean instead of the arithmetic mean across domains?

### Reading the measurement records

| Record | What can be identified |
|---|---|
| Six-domain development table above (dev v2) | The row labelled v9 is `7cede60c` (`v9-cleanl16d3`), averaging 4.660 UTF-8 bytes/token. |
| N13, TK04 and PR #37 | The 4.673 bytes/token baseline labelled v9 is a different tokenizer: PR #37 = `1136fd93` (`v9-math8-pl30`). |
| TOK-AB-01 | The v9 screen arm (arm C) is `7cede60c`, the same tokenizer as the 4.660 row. |
| Rényi efficiency | Every value depends on α and the dataset, so always state both. 0.478 (Segment 2 below) and 0.4779 (N11) are α = 2.5 on our dev v1, for v9 = `7cede60c`. 0.468 → 0.509 is α = 2.5 on dev v2, where 0.509 is v9.1. The TokEval table values (for example 0.635 for v9, 0.615 for tok64k, 0.497 for v8) are α = 2 on TokEval data, where v9 = `1136fd93`. Compare values only within one α and one dataset. |
| Agent sessions | The 3.92 vs 3.24 comparison counts characters per token. A Polish letter such as `ą` is one character and two UTF-8 bytes. |

### How noisy is a compression difference?

Tokenizing a fixed file is deterministic, but the choice of files is a sample. A block bootstrap on dev v2 (blocks of 100 lines, 2,000 resamples) gives within-sample intervals of ±0.05–0.5% on bytes/token, so differences below about 0.3% are unresolved: v8 vs v9.1 on code is +0.28% [−0.06; +0.61]. The larger uncertainty is the data source itself (home advantage). pOnczek v2 vs v9.1 is −1.89% [−2.02; −1.74] on our dev set, but on the external frozen set the two are level (10-domain mean 4.61 vs 4.61 after normalising MBPP's `\r\n` line endings). A tight interval on one dataset does not tell you how the gap transfers to another.


## Segment 2 — intrinsic and structural diagnostics (compression can be engineered)

Compression gains can be artificially inflated by tailoring vocabulary merges to specific repetitive patterns at the expense of syntax boundaries and representation entropy. We track structural and distribution-level diagnostics alongside raw B/token:

| Metric | Defect captured | v8 | v9 |
|---|---|---:|---:|
| **Round-trip integrity** (`decode(encode(x)) == x` byte-for-byte) | Character dropping / decoding corruption | PASS | PASS |
| **Dead tokens** (token fails to reproduce itself via standard encode) | Wasted vocabulary capacity (TK02) | 75 | 0 |
| **Domain worst-case ratio** ($\min_i [\text{domain}_i / \text{v8}_i]$) | Unbalanced gains sacrificing a single domain | 1.000 | 0.982 (code) |
| **Rényi efficiency** ($\alpha = 2.5$, dev v1) | Highly skewed token distributions (Zouhar et al., 2023) | 0.453 | 0.478 |
| **Unused tokens on dev split** | Over-allocated vocabulary capacity | 26.9% | 26.0% |
| Punctuation+`\n`, `\n`+indent, longest merge | Unsanitary cross-boundary merges (TK02) | 589 / 26 / 41 B | 0 / 0 / 32 B |

Intrinsic metrics serve to screen out pathological merges, but they cannot replace downstream model evaluations when ranking closely matched candidates. For example, TokEval AST parse preservation scores degraded on v9 (0.442) and v9.1 (0.425) relative to v8 (0.516). Conversely, on TokEval (α = 2, TokEval data) tok64k achieved a Rényi efficiency of 0.615 compared to 0.497 for v8, despite displaying worse Polish BPB performance. Never pool metric suites or sample sets indiscriminately. Furthermore, downstream code metrics such as MBPP execution, `IndentationError` rates, and Apertus benchmark figures found in internal memos remain unverified secondary evidence; structural indentation consistency is an operational heuristic, not conclusive proof that model task performance offsets an observed +0.32 B/token prompt overhead.

Architectural rule (2026-12-07): "We optimize for tokenizer structural competence across general workloads, independent of who runs the evaluation." In practice, candidate elimination is driven by **worst-case domain degradation**, not aggregate averages alone.

## Segment 3 — evaluation splits: development versus sealed test holdouts

- **Dev suite** (active iteration and checkpoint screening): internal curated sets (FLORES PL/EN, `bench_agent`, 10 code languages) + mathematics (FineMath shard 40) + chat transcripts (WildChat shards 11–13).
- **Originally designated holdouts:** bench2, external agent traces (test_ood), Arek’s held-out corpus, FineMath shard 50 and WildChat shard 10. Track exposure separately for each file and candidate.

If a candidate outranks the field on dev but deteriorates on sealed suites, the merges have overfit the development distribution. Transparent disclosure: preliminary cuts of bench2 were inspected during the initial evaluation of the first two v9 prototypes prior to freezing our protocol, and N15 Wolne Lektury texts were previously exposed in public test sets; repeatedly scoring winner iterations against the same test assets effectively converts them into dev corpora.

**Home-court bias: tokenizers routinely show superior compression on familiar data distributions.** Empirical records from 2026-12-08 demonstrate this shift:
- On our in-house development benchmark, candidate v9.1 exhibited a +2.9% overall compression advantage, and +3.4% specifically over pOnczek, while trailing tok64k on Polish by only 1.6%. On **external, unadapted benchmarks** (KLEJ, WikiText, HumanEval, MBPP, GSM8K, BFCL), after normalising MBPP's Windows line endings, the lead over pOnczek disappeared (10-domain mean 4.61 for both v9.1 and pOnczek v2), pOnczek v2 was ~2% ahead outside Polish, and on Polish tok64k stayed 0.8% ahead of v9.1, a difference the bootstrap resolves. Details and the known weaknesses of that set: Tokenizer-Wars-Reference, section 2b.
- Similarly, a parity-aware BPE variant designed to equalize Polish and English token lengths on FLORES achieved a +1.6% efficiency bump on FLORES; when assessed on an independent held-out parallel corpus, that compression delta collapsed to zero.

Protocol mandate: Maintain an **independent, externally maintained test suite** that was neither collected, preprocessed, nor tuned by the tokenizer development team. Lock it with cryptographic checksums and evaluate it once on the designated production nominee.

## Segment 4 — corpus leakage detection and overlap screening

When evaluation texts leak into tokenizer pre-training corpora, the BPE merge tree memorizes exact subword sequences, producing artificially deflated token counts that fail to generalize to real-world inference.
1. **File-level separation:** Verification that evaluation sets originate from distinct data shards not referenced in the pre-training manifests of v8, v9, or tok64k.
2. **13-gram overlap filtering:** Evaluation documents are partitioned into non-overlapping 200-word windows; a segment is flagged as contaminated if $\ge 50\%$ of its constituent 13-word sequences are present in the training corpus. Any document exhibiting $\ge 10\%$ cumulative 13-gram contamination is excised from the evaluation suite.
An example from today (model validation test, GitHub code): **229 of 1,436** segments contaminated (shared files and licenses); after filtering, **5**. Polish 11 → 0, English 7 → 1.

**Instrument check:** before you compare your tokenizer with someone else's result, reproduce their number. On a colleague's sessions, our script yielded exactly their 2.89 and 3.08 for v6, confirming that rendering and calculation are identical.

## Segment 5 — criteria before numbers and handling forecast misses

We wrote the selection criteria for v9 into the script **before** looking at the variant results: geometric mean; 0 dead tokens; code ≥ 98% of v8; PL ≥ v9 (note that an unyielding zero-margin PL ≥ v9 rule inherently favors the incumbent over close candidates, whereas a paired document bootstrap and a prespecified practical tolerance provide a more principled decision boundary); (dev2) no domain < 99% of v9. Thanks to this, "variant pl2 wins by 0.1%, but code is 97.96%" triggers an immediate **rejection**, not a debate.

Forecasts are also recorded before seeing numbers. Today three missed (superwords, PL sources, agent 20%), and that is actionable **information**: at 64K, the method has reached saturation. Hiding missed forecasts means learning the wrong lesson.

**Example of "the lever works, but the rule rejects it" (07.12, 16:32Z):** `v9-math8` (math at 8% in the corpus instead of 4%) produced math at **+2.0%** and a 6-domain mean of **+0.3%**, but Polish dropped by 0.5% because PL decreased from 0.30 to 0.28 in the mix. The strict PL ≥ v9 condition rejects the variant. The proper response is to evaluate a **new variant** (math at 8% at the expense of EN, PL held constant) with a new forecast, rather than relaxing the rule post hoc after inspecting the numbers.

**Example of "a gain on synthetic text that vanishes on real data" (07.12, 17:31Z):** ~10% of real Polish prompts lack diacritics, and v9 encodes them poorly (2.42 B/token). Variant `v9-bezogonkow` (8% of Polish documents additionally stripped of diacritics) yielded **+9.1% on FLORES-pl with diacritics removed**, but only **+0.5% on real diacritic-free prompts**. Conclusion: the weak prompt performance stems from a different root cause (short, colloquial texts containing typos and inline code snippets). Had we evaluated exclusively on synthetically stripped text, we would have declared a false victory. Furthermore, the variant failed the code threshold (97.9% of v8) and is rejected on those grounds as well.

## Segment 6 — an external leaderboard as an instrument check (2026-12-09)

On 2026-12-09 we submitted v9.1-64K and v9.1-128K to the public Multilingual Tokenizer Leaderboard (`eduagarcia/multilingual-tokenizer-leaderboard` on Hugging Face: 13 languages plus code, 14 columns, 172 MB of text, several thousand tokenizers). It is automatic: the Space evaluates the submission and writes the result straight to its results dataset, with no manual approval step.

**First, reproduce their number.** Before submitting, we computed the leaderboard's metrics locally on its own dataset and matched a known row (APT3: 3.898 in their table and ours). After submission, the official results matched our local numbers to the third decimal:

| official result | PL B/token | EN B/token | code B/token | lossless |
|---|---:|---:|---:|---:|
| v9.1-128K | 5.023 | 5.036 | 3.863 | 100% |
| v9.1-64K | 4.478 | 4.609 | 3.558 | 100% |

Placed into the leaderboard's table (computed locally from its API on 2026-12-09), both are ahead of every lossless tokenizer on Polish (the previous lossless leader, papuGaPT2, has 4.204 B/token). On English, v9.1-64K leads every lossless tokenizer up to 65,536 entries, and in fact every lossless tokenizer below 200,000 entries; the qualifier "lossless" matters, because broken WordPiece tokenizers that collapse text into `[UNK]` show absurd bytes per token. On the default global view they rank in the hundreds: 11 of its 14 columns are languages absent from our training corpus (Korean, Chinese, Arabic and others fall back to bytes). Report the view that matches the intended use, and say which view it is. Our Polish web and wiki domains may overlap with the leaderboard's (home advantage), so "first on Polish" is a signal, not proof.

**The metric hides a trap.** The leaderboard's EBPB is (T · log₂ V + 8 · D_byte) / B, with T tokens, B bytes, and D_byte the byte edit distance after a round trip (0 for lossless tokenizers). The default variant uses V_obs, the number of distinct tokens actually used on the sample, which depends on sample size and rewards tokenizers that leave tokens unused. With the full vocabulary instead (EBPB_full), v9.1-64K on Polish is 3.39 with V_obs and 3.57 with the full vocabulary; on code, 4.28 vs 4.50. Between two 64K tokenizers, log₂ V is constant (16 bits), so EBPB_full carries no information beyond B/token. Compare with EBPB_full, and only across different vocabulary sizes.

**The interface hides another.** The default sort (fertility, no lossless filter) puts broken WordPiece tokenizers at the top, ones that collapse a whole document into a single `[UNK]`. Sorting by EBPB, where the 8 · D_byte penalty pushes them down, shows the real ranking.

**More data does not rescue a saturated recipe.** With the same recipe on growing samples (dev v2+v3, mean vs the 30 MB build): 100 MB +1.15%, 300 MB +1.64%, 1 GB +1.78%, 2.3 GB (v9.1) +1.87%. Each tripling adds less; v9.1 sits on the flat part of the curve.

**A weak domain can be formatting, not vocabulary.** On the leaderboard's English books domain v9.1-64K scores 4.321 B/token against 5.0 on web, which looks like missing books in the corpus. The 51 records are the first ~20 KB of raw Project Gutenberg files, hard-wrapped at about 65 characters (a newline every ~44 bytes). Replacing single newlines inside paragraphs with spaces, with no vocabulary change, raises the same tokenizer to about 4.71 (+9%); on clean English book prose it reaches 5.49. We already lead GPT-4o (4.14) on the raw files. Where GPT-4o leads, on poetry (3.96 vs 3.66) and subtitles (4.15 vs 3.90), its regex joins trailing punctuation with the newline (`,\n` as one token), which ours forbids on purpose to keep code clean (TK02). Before adding data for a domain, check what its bytes actually are.

**Competitor check before a public claim.** The leaderboard listed Bielik-4.5B-v3.0 (3.364 B/token on Polish) alongside older v1/v2 checkpoints, but not the 7B or 11B v3 releases. Bielik v3 uses a new Polish vocabulary (APT4, 32,000 entries; arXiv 2604.10799), and we checked that it is shared token for token across the 1.5B, 4.5B, 7B and 11B v3 models, so the larger releases score the same 3.36 B/token, against 4.478 for v9.1-64K. One public quantized Bielik-11B-v3 repository still ships the older v2.3 vocabulary (32,128 entries), so identify a competitor by its vocabulary, not by its repository name.

**A submission is a one-shot release.** The leaderboard refuses a second evaluation of the same repository revision, and its Space restarted during our first evaluation, losing it. Before submitting, test loading exactly as the evaluator does (`AutoTokenizer`, `trust_remote_code=False`, `clean_up_tokenization_spaces=false`, `unk_token` null, special tokens in the text round-tripping with 0 byte difference). After submitting, confirm the result in the results repository, not in the browser view.

**A gate that compares strings switches off silently.** Our stage-2 filter (skip superwords that start with a digit) checked whether the regex was exactly the v9.1 string. Variants with a changed regex passed it without filtering, and 265 dead tokens (tokens that `encode` never produces on their own) appeared in the screening builds until an independent review of the trainer code caught it. The binding gate is now a reachability check (`martwe.py`) that encodes every token through the full pre-tokenizer. Gate on the property you need, not on an identifier that stands in for it.

**"Dead" has two meanings; name which one.** A token can be unreachable on its own yet still used inside longer text. In the "v9.1 without stage 2" control, 9 tokens fail the standalone check: endings with an apostrophe (`'s`, `'ll`, `'ve`, `'d`), which the word regex attaches to the word while the token's own text splits the apostrophe off. In context they are produced (`they'll` → `they` + `'ll`; `'s` occurs 216 times in English prose and FLORES). Removing such tokens would weaken the control instead of cleaning it, and removing the 265 above lowered the measured gain of the variant (+0.42% → +0.37%) because they had been working inside longer chunks. A standalone check finds candidates; an in-context count decides whether they are waste.

Mini-check: why does EBPB with V_obs flatter a tokenizer that has many unused tokens?

## Hypothesis on trial

**Hypothesis:** "It is sufficient to compare B/token on a single good evaluation set."
Challenge this.

> Key: (1) A single set carries severe overfitting risk (selecting and evaluating on the identical data); (2) aggregate averages mask domain-specific regressions (e.g., v9 code −1.9%); (3) raw compression metrics cannot detect dead tokens, skewed allocation distributions, or data contamination; (4) without instrument checks, you cannot verify whether your pipeline measures the same underlying quantities as external benchmarks. Conclusion: separate dev sets from one-time final test splits, enforce minimum per-domain thresholds, practice vocabulary hygiene, verify strict split disjointness, and calibrate instrument controls.

## Exercise

Compare v9 with tok64k using the variant selection script on dev v2—before checking the output, predict which domain tok64k will win against v9 (hint: TK04).

## Sparring

1. "How did you verify that you are not evaluating on the tokenizer's training data?"
2. "Why did you modify the dev set mid-stream (adding chat and math)?"
3. "Your forecasts missed the mark. Why should we trust your conclusions?"

> **Answer.** (1) Enforced document-level file disjointness along with a 13-gram scanner reporting exact match counts (code dropped from 229 → 5 segments). (2) We added domains **prior** to building targeted variants for them (committed to the script and logged in the team journal with timestamps); existing domains and acceptance thresholds remained intact. (3) Precisely because of this rigor: forecasts and acceptance criteria are fixed before inspecting metrics, and all empirical outcomes—including unfavorable ones—are reported transparently. A falsified forecast revealed a genuine technical constraint (diminishing returns and saturation at 64K).
