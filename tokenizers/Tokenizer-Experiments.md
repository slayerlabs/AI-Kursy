---
type: research note + dialectical threads
topic: "Levers to adjust so the tokenizer improves regardless of who evaluates it"
date: 2026-12-07
status: v0.1 (prior to sw24k/sw32k/agent20/pl2 variant metrics)
---

# Tokenizer levers: research and dialectical threads

> Historical record from 7–8 Dec 2026 in the legacy format (thesis/antithesis). Starting 8 Dec, prospective research follows the strong inference method: competing explanations paired with forecasts and decisive experiments.

**Arek's principle (7 Dec, 15:01Z):** "We optimize for tokenizer competence and efficiency regardless of who runs the evaluation." Translating this into three measurement rules prior to pulling any lever:

1. **The worst domain governs.** We report the mean and **minimum** across domains and benchmark splits. A candidate that lifts the mean at the expense of a single domain is not "more competent." Note on geometric mean aggregation: a +10% gain and a -9.09% drop cancel out ($1.1 \times 0.9091 \approx 1.0$), whereas symmetric percentage changes yield net degradation ($1.1 \times 0.9 = 0.99$).
2. **Track exposure by file.** The team previewed bench2 before fixing the rule, reused splits for v9 and v9-xd3b, and exposed the Wolne Lektury file in N15. Treat these observations as development results.
3. **Intrinsic metrics beyond compression.** Raw compression can be overfitted (see literature below): dead and undertrained tokens, Rényi entropy efficiency, robustness (NFD normalization, prompt boundary stability), culminating in downstream model BPB. Intrinsic metrics serve as screening gates rather than definitive selectors between close candidates. For example, on TokEval (α = 2) tok64k attains a Rényi efficiency of 0.615 versus v8's 0.497 despite exhibiting the worst Polish BPB; TokEval AST parses worse for v9 (0.442) and v9.1 (0.425) than for v8 (0.516). Distinct metric suites and document samples must never be pooled.

## Literature review (summary with sources)

| Work | Finding | Implications for our setup |
|---|---|---|
| Liu et al. 2025, *SuperBPE* (arXiv 2503.13423) | Whitespace-spanning superwords: up to 33% token reduction at 200K vocab; 8B trained from scratch gains **+4.0 pp average across 30 tasks (MMLU +8.2)** under matched model architecture, vocabulary size, and compute budget; 27% inference compute reduction | Whitespace-spanning superwords (our v9 design) have downstream model-level validation rather than merely isolated compression benefits |
| Schmidt et al. 2025, *BoundlessBPE* (arXiv 2504.00178) | Pretokenization skews the vocabulary distribution toward frequent whole words, leading to diminishing returns as vocabulary scales; relaxing pretoken boundaries mitigates saturation | Matches the scaling limits observed when expanding 64K to 128K; supports superwords in 128K configurations |
| Schmidt et al. 2024, *Tokenization Is More Than Compression* (EMNLP) | Fewer tokens does not strictly imply superior downstream performance; pretokenization design directly affects representations | We must not treat raw byte-per-token compression as the sole optimization target |
| Zouhar et al. 2023, *Tokenization and the Noiseless Channel* (ACL) | Rényi efficiency ($\alpha=2.5$), which penalizes heavy-tailed, highly non-uniform token usage, correlates more strongly with downstream task accuracy than raw compression | Retain Rényi efficiency ($\alpha=2.5$) alongside bytes/token as a complementary diagnostic |
| Land & Bartolo 2024, *Fishing for Magikarp* (EMNLP) | Undertrained or structurally unreachable vocabulary items degrade generation safety and stability ("glitch tokens") | Enforce a strict zero dead token screening gate; track ultra-rare vocabulary frequency tails within training corpora |
| Singh & Strouse 2024, *Tokenization counts* (arXiv 2402.14903) | Grouping digits **from right to left** (R2L) improves downstream arithmetic accuracy in GPT-3.5/4 by structurally aligning digits across operands and intermediate sums | While Singh & Strouse demonstrated right-to-left grouping benefits during inference using explicit character separators rather than providing direct pretraining evidence for chunk orientation, our right-to-left 3-digit regex merits evaluation; verify directly via model training |
| Tao et al. 2024 (Vocabulary Scaling Laws) | Optimal vocabulary size scales monotonically with compute budget and parameter count | Supports our targeted 128K vocabulary size for the planned 1B $\to$ 4B scale |
| Lotz et al. 2025, *Beyond Text Compression* (ACL) | 350M checkpoint evaluations reliably predict downstream tokenizer performance rank-order differences at 2.7B; rank ordering remains stable in multilingual configurations | Supports low-compute pre-screening; PL+EN qualifies as a multilingual setting. However, while Lotz et al. validated transfer from 350M to 2.7B, this does not validate extreme sub-scale screening (e.g., the 30M screen, ~27M non-embedding / ~52M total parameters, where a 65,536 vocabulary with $d=384$ allocates $65536 \times 384 \approx 25.2\text{M}$ parameters to embeddings alone, 48.6% of the 51.7M total) |

## Dialectical threads

### N8. Superwords: scale up (24K/32K) or cap at baseline (16K)?
**Thesis.** Expanding the superword budget reduces token length, particularly across structured JSON, serialization payloads, and agent tool schemas (SuperBPE shows monotonically increasing sample efficiency with higher superword ratios).
**Antithesis.** Each additional superword consumes vocabulary slots at the expense of base subwords; long-tail superwords risk remaining undertrained glitch tokens (Land & Bartolo), while code tokenization degrades due to fewer shared cross-identifier tokens.
**Empirical test (prior to metric evaluation).** Evaluate `v9-sw24k` and `v9-sw32k` against `v9` (16K superwords). Criteria: geometric mean retention, **domain-level minimum floor**, non-inferior Polish representation ($\text{PL} \ge \text{v9}$ within prespecified tolerance), and code efficiency $\ge 98\%$ of v8; audit superwords occurring $< 10$ times across the 191 MB training corpus. Note that deterministic text compression exhibits document-level sampling uncertainty: an unadjusted strict threshold of $\text{PL} \ge \text{v9}$ biases selection toward the incumbent baseline; use paired document bootstrap testing alongside a prespecified practical tolerance interval.
**Forecast.** Agent traces $+3\text{--}6\%$, code $-1\text{--}2\%$, Polish $\pm 1\%$; 24K will pass screening, while 32K will fail on code degradation.

### N9. Polish source distribution: raw sampling ratio versus domain diversity?
**Thesis.** tok64k outperforms v9 on FLORES-pl (+2.4% compression) at a comparable overall Polish sampling proportion because its composition spans a broader diversity of Polish registers (Wikipedia, legal codes, public administrative registers, digitized PDFs).
**Antithesis.** The performance delta may stem from pretokenization regex differences and the allocated superword budget rather than corpus composition alone (corpus overlaps are substantial). Alternatively, it may reflect distribution alignment with FLORES-pl (encyclopedic prose matching Wikipedia). Note that tok64k represents a single bundled contrast confounding regex, vocabulary budget, and data blend; isolating specific factors requires controlled single-toggle ablations.
**Test.** `v9-pl2` (identical proportions, added Polish sources) **evaluated across three Polish sets simultaneously**: FLORES-pl, FineWeb-2 validation (TOK-AB), Wolne Lektury/Dziennik Ustaw from Arek's held-out data. Gate criterion = improvement on at least 2 of the 3 with no loss > 1% on the third. Note that deterministic file compression still exhibits document sampling uncertainty, and requiring zero margin (Polish compression $\ge$ v9) inherently favors the incumbent; decisions should rely on paired document bootstrap estimates and a prespecified practical tolerance.
**Forecast.** +1–2% on FLORES and Dziennik, ~0 on FineWeb-2.

### N10. Agent Domain Proportion: 15% → 20%?
**Thesis.** Tool definitions account for ~43% of an agent prompt text; increasing agent data in the pretraining corpus translates to tighter compression of the content the model actually consumes.
**Antithesis.** v9 already outperforms the "trajectory-only" tokenizer by 20% on its native distribution; pushing the agent fraction further brings diminishing returns while levying a tangible penalty on Polish/English text, which forms the bedrock of downstream model quality.
**Test.** `v9-agent20`; qualifies only if agent compression improves by $\ge$ 3% with no other domain forfeiting > 1%.
**Forecast.** Agent +2%, PL/EN −1%: rejected.

### N11. Compression Ratio vs. Uniformity (Rényi)?
**Thesis.** Token count (cost, context window budget) is the sole operative metric.
**Antithesis.** Zouhar et al.: at matched compression ratios, a tokenizer exhibiting a more uniform frequency distribution yields superior downstream modeling; superwords threaten to skew the token distribution.
**Test.** Rényi entropy ($\alpha=2.5$) evaluated across all candidates alongside B/token; if an arm wins on B/token but degrades Rényi entropy by > 1%, tag it as high-risk prior to downscale model screening. Note that intrinsic metrics provide an effective preliminary screen but cannot definitively select among closely matched candidates; for instance, on TokEval ($\alpha=2$, TokEval data) tok64k records a Rényi entropy of 0.615 compared to v8's 0.497 despite delivering the worst Polish BPB. Different metric suites and evaluation corpora must be rigorously distinguished and never pooled into composite values.

### N12. Digits: Grouped by 3 Right-to-Left or Single Digits?
**Thesis (Historical).** Single-digit tokenization provides the optimal representation for arithmetic reasoning (Ania's memo).
**Antithesis.** Singh and Strouse (2024): **grouping digits into chunks of 3 from right to left** enhances arithmetic performance by aligning the positional weight of components and intermediate operations, while concurrently yielding superior compression on dates, currency figures, and identifier strings. Note, however, that Singh & Strouse demonstrated this during inference using explicit separators rather than providing direct pretraining evidence for chunk orientation.
**Synthesis (Working Hypothesis).** Grouping digits into chunks of 3 from right to left offers defensible advantages on both fronts, whereas single-digit tokenization sacrifices compression without delivering guaranteed quality improvements. The empirical arbiter will be downscale model testing: arithmetic tasks in Polish and English during the 150M screen (to be added to the model evaluation card as an auxiliary benchmark). Note that fine-grained FineMath gains (e.g., +5.6% bundled in v9 vs. tok64k) conflate multiple tokenization changes; isolating the effect requires a dedicated single-digit ablation.

## Proposed Execution Order

1. Update the variant candidate script: register domain minima, Rényi metric logging, and low-frequency superword filtering (leaving the primary objective unaltered).
2. Benchmark `sw24k`, `sw32k`, `agent20` (estimated runtime ~10 min), followed by `pl2`.
3. Advance the leading candidate $\to$ single final evaluation pass $\to$ downscale model screening. (Care must be taken to prevent evaluation sets from acting as implicit development splits: bench2 has already been previewed, N15 Wolne Lektury exposed, and repeated testing of winning candidates risks overfitting to the dev distribution; notably, our internal Polish edge is +2.9% in-house vs. our lead over pOnczek of 3.4% internally and 0.4% externally).
4. Train 128K vocabulary using the winning configuration (pending family consensus from Arek).

## Results (Dec 7, 2026, 15:13Z; dev = our evaluation suite)

| Candidate | Geometric Mean | $\Delta$ vs v9 | Gate Criteria |
|---|---:|---:|---|
| v9 (16K superwords) | 4.784 | — | Pass |
| sw24k | 4.789 | +0.1% | PL < v9 |
| sw32k | 4.789 | +0.1% | PL < v9 |
| agent20 | 4.775 | −0.2% | PL < v9 |
| pl2 | 4.791 | +0.1% | Code 97.96% of v8 (< 98%) |

*Note on aggregation:* When analyzing geometric means, percentage changes do not sum linearly: a +10% gain and a −9.09% drop cancel out ($1.10 \times 0.9091 \approx 1.0$), whereas $1.10 \times 0.90 = 0.99$.

- **N8 (superwords):** Forecasted agent gain was +3–6%; observed outcome was +0.4%. The superword extraction stage exhibits clear saturation: sw32k introduces only +543 space-containing internal tokens relative to sw24k. **Resolved: 16K superwords suffice at 64K vocabulary budget.**
- **N9 (Polish data sources):** Forecasted Polish gain was +1–2%; observed outcome was +0.3% on FLORES. **Resolved: at a 64K vocabulary size, expanding source diversity yields marginal utility;** tok64k's edge on FLORES-pl stems from another design parameter (to investigate: pre-tokenization regex variations or domain alignment between Ania's source corpus and encyclopedic register).
- **N10 (agent 20%):** Forecast ("rejected") confirmed; observed agent gain was just +0.1%.
- **N11 (Rényi, $\alpha=2.5$, dev v1):** v9 (`7cede60c`) 0.4779 > tok64k 0.4716 > v8 0.4530; all investigated variants cluster within $\pm 0.001$. No warning triggers tripped.
- **Takeaway:** At a 64K vocabulary budget, this pre-tokenization recipe is saturated. The remaining high-impact levers are vocabulary capacity (128K: ~+10% on average) and downstream model metrics (screening).
- **N8, Competing Hypothesis (15:14Z):** Observed saturation may reflect a **constrained sample budget during superword training** (`--stage2-every 4`, ~575 MB) rather than a lack of underlying multi-word phrases. Test: `v9-s2all` (execute stage 2 over the full ~2.3 GB corpus sample), evaluated against the identical gate criteria. If compression gains remain < 0.5%, mark N8 permanently resolved. **N8 remains open pending this result.**

## Evening Dec 7, 2026: Exploration of Secondary Levers (Base: `v9-math8-pl30`, dev v2)

### N13. Numeric Superwords Across Digits (Olek's Proposal from pOnczek)
**Thesis (Olek).** Running the superword extraction stage without digit boundary restrictions will capture recurring alphanumeric tokens such as `HTTP 200`, `Art. 1`, and `2026-`, yielding tighter compression on agentic context logs.
**Antithesis (Our Assessment).** Unconstrained BPE merging across digit sequences shatters right-to-left 3-digit chunking (R2L), undermining the structural alignment hypothesized to benefit arithmetic modeling (Singh and Strouse 2024). Note that downstream tokenization evaluations (e.g., TokEval AST) show lower scores for v9 (0.442) and v9.1 (0.425) than v8 (0.516); similarly, claims regarding indentation errors or MBPP efficiency remain unverified secondary proxies that do not provide concrete model-level evidence against a +0.32 B/token prompt overhead. Furthermore, lexical characters-per-token metrics (e.g., 3.92 vs. 3.24 chars/token) must not be confused with raw UTF-8 bytes-per-token.
**Prespecified Gate Criterion (prior to unblinding):** Maintain R2L $\ge 99\%$ across 1,800 randomly sampled 4–12 digit integers across three distinct context templates.

| Candidate | Mean (6 dev domains) | Code / v8 | R2L | Unreachable Tokens | Verdict |
|---|---:|---:|---:|---:|---|
| v9-math8-pl30 (PR #37) | 4.673 | 98.3% | 100% | 0 | baseline |
| `v9-xd` (pure recipe from Olek) | 4.831 (+3.4%) | 100% | **19%** | 0 | dropped on R2L (learns whole numbers: `1234567` → `12345|67`) |
| `v9-xd3` (superwords only via numbers ≤ 3 digits following a non-digit) | 4.813 | 99.8% | 100% | **283** | dropped: tokens starting with a digit (`1,`, `0x`) cannot be formed on their own because the regex never starts a chunk with a digit |
| **`v9-xd3b`** (like xd3 + discarded superwords starting with a digit) | **4.810 (+2.9%)** | **99.7%** | **100%** | **0** | **winner** |

Final evaluations of `v9-xd3b` (single run): mathematics +8.4%, PL chat +2.9% (note: this +2.9% gain is on in-house data; our lead over pOnczek is 3.4% internally, but on the external set we are level once MBPP line endings are normalised), EN chat +3.1%, agent sessions +2.0% relative to baseline. Compatibility with llama.cpp: 422/422 (new type `slayer-clean-lines-xd3`). Arm F in the 30M screening run (note: post-hoc Arm F v9.1 was introduced outside the prespecified four-arm 12-run TOK-AB-01 protocol, making this nomination strictly exploratory; additionally, eight unadjusted comparisons were conducted).
**Lesson learned:** the exact same failure mode as the 75 dead tokens in v8: the training stage permits merges that inference encoding can never produce. The "0 unreachable tokens" gating criterion caught it immediately.

### N14. Other Polish language registers (literature, administrative, conversational)
**Thesis.** v9 achieves large gains on web-scraped Polish (FLORES +6.4% vs v8), but modest improvements on literature (+2.1%) and user prompts (+0.7%); since the PL corpus consists almost entirely of web text, dedicating ~1/4 of PL data to other registers will improve balance.
**Criterion:** literature and PL prompts ≥ +2%, remaining metrics matching dev v2. **Forecast:** literature +3–5%, prompts +1–2%, FLORES −0.5%.
**Result for `v9-rejestry`:** literature **+2.8%**, prompts **−0.2%**, PL med −0.9%, FLORES −0.15%. **Rejected.** The prompt performance forecast failed.
**Conclusion:** the mediocre performance on Polish user prompts does not stem from a deficiency of formal Polish prose (as corroborating results from the "unaccented text" ablation demonstrated); prompts are short, colloquial, and contain typos.

### N15. Methodological lapse: compromised held-out test file
The literature evaluation file used in the N14 acceptance criterion (`pl_wolne_lektury`, 1,500 excerpts) turned out to be **the exact same file present in Arek's held-out evaluation suite**. Because Wolne Lektury has been exposed and previewed (bench2 was previewed, and N15 Wolne Lektury exposed; repeated evaluations of winning candidates effectively turn held-out data into development sets), Wolne Lektury can no longer serve as an "unseen" test; the remaining files in the held-out suite remain uncompromised. Operational rule going forward: before evaluating on any newly introduced file, verify its data provenance (repository/file/line range) against the held-out suite manifest.
