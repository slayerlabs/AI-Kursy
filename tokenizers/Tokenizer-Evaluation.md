# How Others Benchmark Tokenizers (and What It Means for Us) — Dec 8, 2026

Arek's question (00:33Z): Can the tokenizer still be improved, perhaps using a different domain, and how do others benchmark them, especially in competitive settings?

## 1. Suites and Leaderboards

| Tool | What it measures | Notes |
|---|---|---|
| **TokEval** (Meister, EPFL, COLM 2026; [arXiv 2608.18062](https://arxiv.org/abs/2608.18062), [code](https://github.com/cimeister/tokenizer-intrinsic-evals)) | 18 metrics: compression, Rényi, bigram/trigram entropy, MorphScore, **right-to-left digit tripling alignment**, digit split consistency, operator isolation, **alignment of boundaries with code AST**, identifier fragmentation, indentation consistency, UTF-8 integrity, language fairness Gini + 16 health checks (vocab reachability, round-trip, digits, combining characters) | **The only suite validated via model training**: 46 tokenizers × 1.27B models |
| [Multilingual Tokenizer Leaderboard](https://huggingface.co/spaces/eduagarcia/multilingual-tokenizer-leaderboard) (HF) | Fertility, bytes/token, parity (Petrov 2023), reversibility, UNK, **near-duplicates** (tokens differing only by casing/whitespace) | 14 languages including **Polish** (law, lyrics, news, subtitles, web, Wikipedia); 18 code languages |
| [tokka-bench](https://github.com/bgub/tokka-bench) | Bytes/token, unique tokens, fertility, continuation token ratio | FineWeb-2 + StarCoder, dashboard |
| tokenizer-arena (xu-song), arabic-tokenizers-leaderboard | Compression, visual inspection | Community-run |

## 2. Competitive Landscape

Example: [AIRF Multilingual Tokenization Challenge](https://airf.aims.ac.za/community/africa-multilingual-tokenizer-challenge) (6 languages, vocab ≤ 10,000):
- A **hidden test set** determines the final leaderboard (the public split serves only for validation);
- Score = target language fertility + **100× penalty for unknown tokens** + **guardrail** (English and French fertility cannot exceed 1.15× the target language mean; excess is penalized) + **3× penalty for lossiness**;
- Fixed vocabulary budget, organizer-provided data only, strict encoding time limit (5× baseline).

This closely mirrors our setup: dev vs. final test, the "every domain ≥ 99%" constraint (guardrail), strict reversibility, and a fixed vocabulary budget.

## 3. What the Best Available Validation (TokEval) Tells Us

- **Rényi entropy (α=2) is the best predictor of model BPB** (Spearman −0.80 with FLORES BPB: higher Rényi → lower BPB). Compression alone is a weaker predictor (−0.51), and shows no correlation on MultiBLiMP.
- **Downstream task accuracy is predicted exclusively by structural metrics:**
  - Right-to-left digit tripling alignment → code BPB (−0.62);
  - Code AST alignment (effectively: clean newline handling) → MBPP (+0.61).
- **1.27B seed noise:** Adjacent tokenizers in the ranking typically differ by less than one standard deviation across seeds. Intrinsic metrics serve to **screen candidates, not to select** among close contenders.
- Identifier fragmentation in code correlates with worse downstream BPB (+0.53 to +0.57).

**Implications for our work:**
1. On our dev v2 (α = 2.5), Rényi efficiency rose from 0.468 to 0.509 (v9.1). On the TokEval suite (α = 2, TokEval data), tok64k scores 0.615 against v8’s 0.497 despite its worse Polish BPB. The two series use different α and data and cannot be compared with each other. Rényi alone cannot settle the model comparison.
2. The AST alignment measure associated with MBPP favors v8 (0.516) over v9 (0.442) and v9.1 (0.425). Digit alignment and indentation consistency answer different questions.
3. Use the intrinsic suite to screen for failure modes. Compare close candidates on downstream model outcomes.

## 4. Proposals (in priority order; fully local, $0 compute cost, internal only)

1. **Run our tokenizers through TokEval** (v8, v9, v9.1-64K, v9.1-128K, tok64k, pOnczek, Qwen3, Bielik, LFM): 16 health checks + 18 metrics across our PL/EN/code/math evaluation sets. This provides an established, external benchmark framework to evaluate potential edge cases we do not currently measure (identifier fragmentation, operator isolation, UTF-8 boundary crossings, indentation consistency proxies).
2. **Evaluate on the Polish subset of the Multilingual Tokenizer Leaderboard** (6 Polish domains: legal texts, song lyrics, news, subtitles, web crawl, Wikipedia) as an **additional third-party final holdout set**. Lyrics and subtitles capture informal linguistic registers not well-represented in our current corpora (approximating colloquial Polish prompting).
3. **New measure for the criteria (before numbers):** near-duplicates (e.g., `Kot`/`kot`/`·kot`) as a signal of wasted vocabulary. If their share is high, this acts as leverage for 64K (vocabulary space is limited).
4. **Domains:** at 64K, admixtures are zero-sum (variant log), so a new domain only makes sense at 128K or as a replacement, not an addition. Candidates from third-party sets: subtitles/colloquial speech (close to prompts), song lyrics.

## 5. TokEval Results on Our Tokenizers (Dec 8, Locally)

Data: TOK-AB PL/EN validation (2.5 MB each) + TokEval built-in math set + ~600 code files from our validation set (14 languages). Rényi is computed with α = 2. The v9 row is PR #37, `1136fd93` (`v9-math8-pl30`), not the screen's `7cede60c`.

| | B/tok PL | B/tok EN | Rényi | Digit F1 | Full AST | Frag. Ident. | Indentation ρ | Unreachable |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| v8 | 4.94 | 5.05 | 0.497 | 0.64 | **0.516** | 0.458 | 0.163 | 75 |
| v9 | 5.26 | 5.41 | 0.635 | **1.00** | 0.442 | 0.432 | 0.316 | 0 |
| v9.1-64K | 5.33 | 5.47 | 0.661 | **1.00** | 0.425 | 0.431 | 0.316 | 0 |
| v9.1-128K | 6.12 | 6.05 | 0.620 | **1.00** | 0.379 | **0.396** | **0.324** | 0 |
| tok64k | 5.30 | 5.15 | 0.615 | 0.48 | 0.438 | 0.435 | 0.324 | 0 |
| pOnczek v1 | 5.13 | 5.46 | **0.677** | 0.70 | 0.478 | 0.445 | 0.223 | 83 |

- Health checks independently confirm our dead token counts (v8 73+2, pOnczek v1 83, ours 0). pOnczek v2, not in this table, has 90 unreachable tokens.
- Strengths of v9: digits (the only ones with F1 = 1.00), indentations (2× v8), identifiers. Note that while tok64k attains a Rényi efficiency (α = 2) of 0.615 compared to 0.497 for v8, it also exhibits the worst Polish BPB; distinct metric suites and evaluation samples capture disparate aspects of behavior and their values must never be pooled.
- **Known risk:** TokEval AST alignment is distinctly worse for v9 (0.442) and v9.1 (0.425) than for v8 (0.516) because intra-line superwords merge separate syntactic elements. While intrinsic metrics can serve as an initial screen, they cannot reliably select among close candidates. In TokEval, this measure historically predicted MBPP, but MBPP and IndentationError figures cited in memos remain unverified secondary evidence, and an indentation consistency proxy cannot serve as model evidence against a prompt cost of +0.32 B/token. The historical 150M screening plan omitted v9 entirely; the prospective, revised 150M protocol must include v7, v8, v9, and v9.1 evaluated on the same documents, compared with unpaired tests (seeds are not paired across tokenizers, TK06), with an IndentationError and code-generation check reported from the first stage.
- Tooling note: health check C6 ("digits") pools numbers of different lengths into a single entropy calculation, triggering warnings across every tokenizer; the proper diagnostic metric to use is `three_digit_boundary_alignment`.
