# Tokenizer Wars: Pre-Debate Cheat Sheet (as of 2026-12-07, release update 2026-12-09)

Status as of 2026-12-07, 15:50; **Section 2b added at 21:15** (v9.1 = `v9-xd3b`, evening). All figures are from our own measurements. Estimates are explicitly marked as such.

## 1. Thesis in Three Sentences

1. **Slayer v9 = clean text splitting + line-internal superwords + digits grouped in chunks of 3, trained on our corpus** (byte proportions: PL 30% / EN 28% / code 23% / math 4% / agent 15%; Ania's tok64k uses 11% agent data). We adopted the splitting approach from Ania (tok64k); the corpus and the specific variant selection are ours.
2. Across **four independent datasets** (ours, Ania's bench2, a colleague's agent sessions, and Arek's held-out data), v9 compresses text more efficiently than v8 and generally better than tok64k, while exhibiting zero dead tokens. Note that deterministic file compression carries document-sampling uncertainty, and TokEval intrinsic metrics serve purely as an initial coarse screen rather than a basis for selecting among close candidates (where downstream evaluation is necessary).
3. **Compression alone does not determine model quality.** Downstream model quality will be established by the screening runs on small models (the 30M screen, ~27M non-embedding / ~52M total parameters, followed by 150M), which are now underway.

## 2. Key Numbers (Bytes or Characters per Token, Higher = Better)

**Our Internal Test Suite** (FLORES PL/EN, 10 programming languages, 4 agent files; variant selection script):

| Tokenizer | PL | Term | Code | Agent | Mean | Dead Tokens |
|---|---:|---:|---:|---:|---:|---:|
| v8 | 4.99 | 5.22 | **3.72** | 4.35 | 4.53 | 75 |
| tok64k (Ania) | **5.38** | 5.28 | 3.66 | 4.76 | 4.72 | 0 |
| **v9-64K** | 5.25 | **5.55** | 3.65 | **4.92** | **4.78** | **0** |
| v9-128K | 6.04 | 6.14 | 3.92 | 5.31 | 5.27 | 0 |

*(Note: Metric suites and distinct evaluation samples must be evaluated separately and never pooled together.)*

**Opposing Setup: Colleague's Agent Sessions** (`gangel/agent-sbx-slayer-tool-calling`, test_ood, rendered via Slayer's `chatfmt`; session measurement script):

| Tokenizer | Characters / Token |
|---|---:|
| Slayer1B v6 (control, aligned with his POC) | 2.89 |
| His "Trajectories Only" 32K | 3.27 |
| Qwen3 152K | 3.24 |
| v8 | 3.42 |
| **v9-64K** | **3.92 (+20% vs his)** |
| v9-128K | 4.22 |

*(Note: The reported values of 3.92 vs 3.24 characters/token measure character density and differ from UTF-8 bytes/token.)*

**On their "TARGET (PL/EN/Code)" Leaderboard**, tok64k currently leads at 4.370 over v8 at 4.334 (a 0.8% delta); **v9 has not yet been registered there**. On our suite using the same grouping (arithmetic mean of PL/EN/Code): v9 reaches 4.82, tok64k reaches 4.78, and v8 reaches 4.64 [computed internally by us; their document set differs, so we compare only the relative ordering]. While an unadjusted rule of thumb might look for zero margin (e.g. $\text{PL} \ge \text{v9}$), zero-margin criteria inherently bias toward the incumbent; proper decisions require a paired document bootstrap and a prespecified practical equivalence tolerance.

## 2b. v9.1 Targeted for Thursday (Evening 2026-12-07; Release on Thursday)

**What is new:** Superwords now also merge words across **short numeric tokens following a non-digit** (e.g. `HTTP 200`, `Art. 1`), while numbers of 4+ digits continue to be split **into 3-digit chunks from the right** (100% compliance). This is adapted from Olek's pOnczek, with our added constraint ensuring digit integrity is preserved. A single trainer patch produces both 64K and 128K variants, both matched bit-for-bit, and llama.cpp matches Hugging Face token-for-token (422/422).

Dev Set v2 (6 domains; geometric mean):

| Tokenizer | PL | Term | Code | Agent | Math | Chat | **Mean** | Agent Sessions |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| v8 | 4.99 | 5.22 | 3.72 | 4.35 | 3.89 | 4.77 | 4.46 | 3.42 |
| v9 (PR #37) | 5.26 | 5.51 | 3.66 | 4.95 | 4.15 | 4.79 | 4.67 | 3.94 |
| pOnczek-64K (Olek) | — | — | — | — | — | — | 4.65 | **4.19** |
| **v9.1-64K** | 5.29 | 5.56 | **3.71** | **5.16** | **4.46** | **4.93** | **4.81 (+2.9%)** | 4.02 |
| v9-128K | 6.04 | 6.14 | 3.92 | 5.31 | 4.36 | 5.26 | 5.10 | 4.22 |
| **v9.1-128K** | **6.10** | **6.17** | **3.99** | **5.62** | **4.84** | **5.45** | **5.30 (+3.9%)** | **4.36** |

*(Methodological note: The +2.9% gain reported above is an in-house evaluation figure; by comparison, our lead over pOnczek was 3.4% internally, while on the external frozen set we are level with pOnczek once MBPP line endings are normalised (see below). Because bench2 was previewed and N15 Wolne Lektury exposed, repeated winner-testing causes these evaluations to function as dev sets. Additionally, the TK05 v9 row (4.660, dev v2) is `7cede60c` (`v9-cleanl16d3`, arm C of the 30M screen), while the PR #37 baseline v9-math8-pl30 (4.673) is `1136fd93`; these are different tokenizers and must not be equated. In geometric mean calculations, note that +10% and -9.09% cancel exactly, whereas $1.10 \times 0.90 = 0.99$.)*

Results on reused evaluation splits: v9.1-64K vs v9: Math +8.4%, PL Chat +2.9%, EN Chat +3.1%; v9.1-128K vs v9-128K: Math +12.1%, PL Chat +3.4%, EN Chat +3.9%.

**Objective Comparison with pOnczek:** On agent interaction sessions (his home domain), v9.1-64K is **−4%** behind pOnczek, and is −4% behind on configuration files and structured logs. Conversely, v9.1 exhibits 0 dead tokens (pOnczek v1 has 83, v2 has 90) and achieves 100% 3-digit chunking adherence (pOnczek achieves 19%). v9.1-128K outperforms pOnczek on these sessions (+4%).

**Negative Results (22 variants explored in one day, all pre-registered against criteria prior to inspecting scores; variant log):** Increasing superword frequency and max length, adding domain-specific Polish corpora (literature, legal/administrative documents, colloquial transcripts, diacritic-stripped text), Latin vocabulary, and adding structural subword tokens at 64K. At 64K vocabulary capacity, vocabulary reallocation is a zero-sum trade-off; only refined pre-segmentation boundaries produce robust systemic gains.
**Large general-purpose model tokenizers** (same dev set, average across 6 domains; PL in parentheses): PLLuM 8B / Llama 3 (128K) 3.98 (PL 2.92), LFM3 (~125K) 3.98 (3.33), Qwen3 (151K) 3.94 (3.08), Gemma 3 (262K) 3.90 (3.65), compared to **v9.1-64K 4.81 (5.29)** and **v9.1-128K 5.30 (6.10)**. On Polish, they are weaker by 31–45% (Gemma 31%, Qwen3 42%, PLLuM 45%) despite a 2–4× larger vocabulary, and on English by 12–13%. On code they are better: PLLuM / Llama 3 3.97 and Qwen3 3.91 against 3.71 for v9.1-64K. Bielik v3 (SentencePiece) requires a separate accounting methodology, so it is omitted here.
**Controlling for home-court advantage (third-party Polish KLEJ suite: tweets, reviews, news, Wiki questions; Dec 8):** tok64k 4.82, **v9.1-64K 4.79**, pOnczek v1 4.75, pOnczek v2 4.68, v8 4.61; at 128K, v9.1 5.40 vs tok128k 5.39. **On Polish, tok64k is 0.8% ahead of v9.1, and the difference is resolved** (bootstrap on KLEJ +0.6…+0.9%; on PSC news +2.5%), so it is not a tie. We win the overall average on our dev set thanks to English, agents, and mathematics. Large general-purpose models lag behind by 26–39% here as well (Gemma 26%, Qwen3 37%, PLLuM 39%; specialization, not methodology). The forecast was recorded prior to seeing the numbers.
**Third-party benchmarks outside Polish (WikiText EN, HumanEval, MBPP, GSM8K, BFCL agent; Dec 8, corrected):** the MBPP files in this frozen set use Windows line endings (`\r\n`, 2,077 occurrences). v9.1's regex merges `\r\n` into one token while pOnczek's splits it, so the earlier claim that v9.1 wins MBPP and ties pOnczek outside Polish was mostly a line-ending artifact; those comparisons also used pOnczek v1 although v2 had been measured. After normalising `\r\n` → `\n` (bytes/token, higher = better): outside Polish, pOnczek v2 4.53, pOnczek v1 4.51, v9.1-64K 4.43, tok64k 3.89. Mean over all 10 domains: pOnczek v1 4.63, v9.1-64K 4.61, pOnczek v2 4.61, tok64k 4.33; at 128K, v9.1 5.08 vs tok128k 4.71. The BFCL agent result depends on format: on raw single-line JSONL pOnczek leads by 6–9%, but on the same 50 records pretty-printed (indent=2) v9.1 leads, 5.02 vs pOnczek v1 4.61 and v2 4.70. 3 of the 50 BFCL records share a 13-gram with our own agent dev file. Note that characters/token (e.g., 3.92 vs 3.24) differs systematically from UTF-8 bytes/token. **Takeaway for Thursday:** at 64K we are level with pOnczek on average; outside Polish pOnczek v2 is ~2% ahead; on Polish tok64k is 0.8% ahead (resolved). A clear lead appears only at 128K. (Corrections found by two independent critic reviews.)
**Known weaknesses of the external set:** it takes the first rows of each train split rather than a random sample; Python makes up 2 of the 5 non-Polish domains (HumanEval, MBPP); about 20% of DYK records are duplicates; 26% of CBD tweets are the placeholder `@anonymized_account`, and after removing it dynaword-64k ties v9.1 on Polish. pOnczek v2 has 90 unreachable tokens (v1: 83). (Found by two independent critic reviews.)
**Can more efficiency be extracted at 64K? (Dec 8, all backed by pre-registered predictions):** regex tricks (newline merged with punctuation/indentation, a dedicated JSON-key rule) were abandoned prior to build, based on unverified secondary reports in the team memo (Meister 2026: MBPP 0.086 vs 0.230; DOMINO: −11 pp). BPE builds JSON-key tokens on its own anyway: v9.1-64K already contains ~144–150 tokens such as `type": "` and `name": "` (128K: ~265–270). The DOMINO risk (constrained JSON decoding without token healing, up to −11 pp) therefore applies to us too, and we have not tested it. Rare token pruning/replacement yielded +0.25% (below our +0.5% acceptance threshold, rejected). **Across the identical 30 MB sample, dev v2, mean B/token: our recipe 4.71 > Length-MAX 4.43 > standard BPE 3.91** (Length-MAX is +13.3% over standard BPE, replicating their reported result; our recipe is +6.3% over Length-MAX, +20.4% over standard BPE). Caveats: Length-MAX was evaluated with default hyperparameters; standard BPE splits digits individually. Literature 2023–2026: no published method demonstrates ≥ 5% gain over a GPT-4o regex baseline incorporating superwords. Bit-for-bit recreation of v9.1 on independent hardware: confirmed.

## 2c. After the Release (2026-12-09)

**Public and on an external leaderboard.** v9.1-64K and v9.1-128K are on Hugging Face (Apache-2.0). On the Multilingual Tokenizer Leaderboard the official Polish results are 4.478 and 5.023 B/token (previous lossless leader papuGaPT2 4.204; Bielik v3 with its APT4 vocabulary 3.364; GPT-4o 3.20; Llama 3 2.83), English 4.609 and 5.036, code across 18 languages 3.558 and 3.863. On the default 14-language view we sit mid-table. Details and caveats: TK05, Segment 6.

**Which 64K is ahead depends on the texts.** On the external frozen set above, pOnczek v2 was ahead of us outside Polish (mostly years and JSONL). On the leaderboard's set, v9.1-64K is ahead of pOnczek v2 on Polish (+4.4%), English (+1.7%) and code (+2.5%). Neither set settles it; say which set a number comes from.

**Where competitors win, and why** (token-level decomposition of each rival's advantage):
- tok64k on Polish: more whole Polish words in the vocabulary, a different split of the vocabulary between Polish and everything else.
- pOnczek outside Polish: 89% of its English advantage comes from numbers and years. Its vocabulary holds 107 years from the 1800–2030 range as whole tokens; we keep the right-to-left digit rule (TK04).
- PLLuM and Qwen3 on code: only on repository files, by merging `}\n` and `\tif`; on HumanEval and MBPP we are 12–22% ahead. We do not merge newlines with punctuation or indentation (TK02).

**How pOnczek is built, and what transfers.** Its regex has no word or digit boundaries: a whole line is one chunk, in a single stage. Trained with the Hugging Face trainer on our data, that regex stays 8.4–8.6% behind our recipe at 30, 100 and 300 MB, with about 15,400 unreachable tokens regardless of data size. So its result comes from its trainer or post-processing, not from more data, and nothing transfers to us beyond the digit-superword idea already adopted.

**Other languages.** Tokens relative to English on the same FLORES paragraphs (488 paragraphs from Belebele): v9.1-64K Polish 1.18, German 2.35, French 2.22, Czech 2.55, Ukrainian and Russian 4.06, Arabic 4.67; Llama 3 Polish 1.89, German 1.58. Our tokenizer is built for Polish and English. A "European" model would need other languages in the corpus, which (estimate, not measured) would cost a few tenths of a percent on Polish and English.

## 3. Why this ought to work (mechanisms)

| element | mechanism | why it helps |
|---|---|---|
| **clean line boundary** | newline character never merges with adjacent punctuation or indentation | model does not need to predict split line states; literature ablations (Ania's memo) link merging `\n`+indentation to indentation errors in generated code (though memo MBPP/IndentationError/Apertus figures remain unverified secondary evidence, and indentation consistency serves as an indirect proxy rather than direct model evidence against the +0.32 B/token prompt overhead) |
| **intra-line superwords** | tokens spanning multiple words with punctuation and whitespace, strictly contained within a single line | high-frequency collocations and JSON templates (`": {"type": "`) collapse into one token, yielding large gains on agent workflows |
| **3-digit numeric grouping** | numbers chunked right-to-left in groups of up to 3 digits | shorter token sequences for dates, monetary values, and IDs; trade-off: arithmetic (fine-grained single-digit tokenization performs better in the literature; Singh & Strouse demonstrate inference benefits with explicit separators, which does not constitute training evidence for chunk orientation), making this an intentional design compromise |
| **0 unreachable tokens** | every vocabulary token is reachable by encoding its own literal surface form | v8 contained 75 unreachable tokens (apostrophe-contracted forms), wasting embedding table rows; v9 enforces reachability as a strict build gate |
| **~15% agent domain mix** | tool schema definitions, tool calls, and structured outputs in target serialization | in agent trajectories, tool declarations constitute ~43% of the prompt token payload, whereas natural text represents ~5% (colleague's internal logs) |

## 4. Anticipated pushback (and responses)

| question | response |
|---|---|
| "Compression is not generative quality." | Agreed. Hence downstream screening across scaled models: identical raw text evaluated in UTF-8 bytes, measuring BPB over the exact same byte strings across 3 random seeds, with pass/fail thresholds committed in advance (TOK-AB-01 evaluation protocol). In analyzing the 30M screen, we maintain a strict distinction between historical heuristic rules and statistical inference: on EN, v9.1 (−0.59%) vs v9 (−0.38%) represents a 0.21 percentage point gap where neither variant reliably outranks the other. The v8 sample standard deviation from 3 seeds provides only 2 degrees of freedom; eight unadjusted pairwise comparisons alongside post-hoc arm F (v9.1) outside the original four-arm 12-run design render this nomination strictly exploratory. Embedding capacity represents 65,536 × 384 = 25.2M parameters out of 51.7M total model parameters (48.6%; ~27M non-embedding); Lotz et al.'s transfer results from 350M to 2.7B do not validate downstream behavior at this extreme embedding-to-trunk parameter scale. The historical 150M plan omitted v9; an early revision proposed v7, v8, v9 and v9.1 with unpaired comparisons because a common seed did not give a common batch order. The frozen TOK-AB-02 v1.1 replaces it: v9.1, its single-feature control PR #37 and v8, with one shared document order for all arms (TK06, cards/TOK-AB-02.md). Because v9.1 jointly modifies math8, pl30, and xd3b, numeric superwords cannot be isolated without a dedicated single-toggle ablation. |
| "You selected the variant that won on the test set." | The selection criterion (geometric mean across 4 evaluation domains—where a +10% gain and a −9.09% drop cancel out, while 1.1 × 0.9 = 0.99—0 dead tokens, and code score ≥ 98% of v8) was documented **prior** to running new tokenization passes. TokEval AST parser results were lower for v9 (0.442) and v9.1 (0.425) than for v8 (0.516), illustrating that intrinsic tokenization metrics act only as initial coarse screens and cannot select between close candidates (e.g., on TokEval, α = 2, tok64k exhibits Rényi efficiency of 0.615 vs v8's 0.497 despite delivering the worst Polish BPB; different metric suites and data samples must never be pooled). Deterministic file compression remains subject to document sampling variability; a zero-margin decision threshold (PL ≥ v9) inherently favors the incumbent, necessitating paired document bootstrap tests and a prespecified practical equivalence margin. Ania's bench2 was exposed early and N15 Wolne Lektury was previously inspected, meaning repeated winner evaluations on these sets effectively transition them to development data. The reported +2.9% gain is on our internal benchmark, whereas comparisons against pOnczek yield +3.4% on internal data but no lead on the external suite once MBPP line endings are normalised. Note also that TK05 v9 (4.660) is `7cede60c` (`v9-cleanl16d3`, the screen's v9 arm), while PR #37 v9-math8-pl30 (4.673) is `1136fd93`; they are different tokenizers. Similarly, FineMath +5.6% reflects a bundled contrast of v9 against tok64k, reinforcing the requirement for a single-digit ablation to confirm numeric chunking impact. |
| "Testing on corpus data." | Disjoint file-level validation against v8/v9/tok64k corpora + 13-gram scan (code: out of 229 contaminated segments, 5 remained after filtering). |
| "v9 is a copy of tok64k." | Splitting method yes (and we state this); differences: corpus, digits, variant selection. Result: EN +5%, agent +3%, PL −2.4% relative to tok64k (tok64k is one bundled contrast). |
| "Why not 128K?" | For the 1B → 4B → larger family, we recommend 128K (accounting: 1B +4% cost per byte, 4B −3%, 11B −6%); the screen resolves the **method** at 64K; vocabulary size is a separate decision prior to 4B. |
| "Code is worse than v8." | v9: −1.7%. **v9.1-64K: 99.7% of v8**, i.e. practically a tie; at 128K code is **+7%** relative to v8. TokEval AST is worse for v9 (0.442) and v9.1 (0.425) than v8 (0.516). |
| "Olek has digit superwords and compresses better. Why not that?" | We took the idea, but with a condition: his variant gains 3.4% against the N13 baseline on the internal development set, but cuts numbers in groups of 3 from the right only 19% of the time (`1234567` → `12345|67`). Our version captures 87% of the gain with 100% compliance. We set the condition before numbers based on arithmetic literature (Singh & Strouse 2024; note that Singh & Strouse inference with separators is not training evidence for chunk orientation). |
| "`<tool_call>` tokens as special tokens will save tokens." | Yes, but llama.cpp converts added token strings into tokens even in untrusted text, which opens an injection vector. A deliberate trade-off (special token decision, TK04). |
| "A small model won't show anything." | All arms have 64K, so the embedding table is identical (65536 x 384 = 25.2M embedding parameters of 51.7M total, i.e. 48.6%, leaving ~27M non-embedding; Lotz transfer from 350M to 2.7B doesn't validate this scale). The Glint recipe yields results comparable to Arek's earlier test (0.4–0.9% BPB difference). We distinguish historical rules of thumb from inference: we do not resolve code at this scale and we say so explicitly. |

## 5. What We Do Not Know (State Upfront Before They Ask)

- **30M Screen (3 seeds, Dec 8):** In the 30M screen, distinguish historical decision rules from statistical inference. Historically: v9.1 beats v8 on EN (−0.59% BPB), ties on PL (−0.11%), is not worse in any domain, and requires 5.4% fewer steps; v7 beats on EN (−0.94%) but loses on code (+1.16%); v9 (`7cede60c`, not PR #37) shows only ties on PL and EN, but every v9 seed beats every v8 seed on agent; tok64k loses on PL (+1.24%). The pre-registered rule decided on PL and EN only, although code and agent are 36% of the training data; over all four trained domains v7 and v9 would swap places (TK06). However: v9.1 EN −0.59% vs −0.38% v9 reflects a gap of 0.21 percentage points; neither reliably ranks above the other. The v8 SD computed from three seeds has only two degrees of freedom. Across eight unadjusted comparisons and a post-hoc arm F (v9.1) tested outside the original four-arm 12-run TOK-AB-01 design, the nomination of v9.1 remains exploratory. **We do not know yet** whether this holds at 150M. The historical 150M plan omitted v9; the frozen TOK-AB-02 v1.1 (not yet run) compares v9.1, PR #37 and v8 on the same evaluation documents, with one shared document order, Welch tests on 5 seeds, and a decision over all four trained domains. Furthermore, because v9.1 differs across math8, pl30, and xd3b simultaneously, one cannot isolate numeric superwords without a single-toggle ablation. Fewer steps do not translate into a confirmed equal-FLOP win: each arm decays its learning rate to the end of its own schedule, so comparing at v9.1's final step favours the arm with fewer steps (TK06).
- There is no 32K vs 32K comparison with the "trajectories only" tokenizer (ours are larger).
- Digits in 3s vs single digits: the compression vs arithmetic trade-off is not directly measured on the model. FineMath +5.6% is a bundled contrast of v9 vs tok64k; a v9 single-digit ablation is needed.
- **External TokEval suite (EPFL, COLM 2026):** Intrinsic metrics serve to screen candidates, but cannot select between close candidates. TokEval confirms our strengths (digits from right: only F1 = 1.00; indentation 2× better than v8; 0 dead tokens), but also shows **lower token alignment to code syntax boundaries (AST) than v8**: TokEval AST is worse for v9 (0.442) and v9.1 (0.425) than v8 (0.516), because superwords merge syntactic elements. Note that memo figures for MBPP, IndentationError, and Apertus are unverified secondary evidence; indentation consistency is a proxy, not model-based evidence against a +0.32 B/token prompt cost. We do not know whether superior newline handling or AST alignment will dominate downstream; the 150M screen will decide.
- Family vocabulary size (64K vs 128K) is an accounting calculation and literature projection, not an empirical measurement.

## 6. Prep Session Plan (approx. 45 min)

1. 10 min: How BPE, split regexes, and superwords work (live demo: one tool call split by v8, tok64k, v9).
2. 10 min: How we measure (B/token, dead tokens, round-trip, disjointness, 13-gram scans) and why "compression ≠ quality" (intrinsic metrics screen, cannot select close candidates; distinguish metric suites and evaluation samples, never pooling values).
3. 10 min: In-model screening: BPB on identical bytes, matched byte budgets, seeds, and decision rules (distinguishing historical rules from inference; paired document bootstrap and prespecified practical tolerance).
4. 15 min: Sparring: session leader asks questions from Section 4, participant responds.
