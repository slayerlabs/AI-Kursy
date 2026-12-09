---
type: course-practice
title: "Sparring — Questions Designed to Trip You Up (and Why We Do All This)"
status: draft
date: 2026-12-07
author: Arkadiusz Słota
---

# Sparring: Questions from the Floor

**How to use:** Ask one question and let the learner answer before revealing the key. Give credit for identifying what the available comparison establishes. If another explanation could change the decision, ask what result would distinguish it and whether that test is worth running. Treat the key as a worked answer. Accept a different conclusion when the learner makes the assumptions and tradeoffs clear.

Each question features a **"Why?"** field: the business or research rationale that must be stated in the response.

---

## Level 1 — "Why Build a Custom Tokenizer at All?"

**1. "Why build a custom tokenizer when off-the-shelf options exist: Qwen, Llama, Bielik?"**
Why? Cost and quality for Polish and agent workflows.
> **Answer.** On the exact same Polish text: Qwen3 yields 2.92 B/token, Llama 3 yields 2.85, and v9 yields 4.77 (Ania's bench2). That means Polish costs ~1.6× more tokens in Qwen: 1.6× more compute during training and inference, and 1.6× less Polish content within the same context window. Off-the-shelf tokenizers are optimized for English and Chinese. Bielik segments Polish well, but on agent sessions (JSON, identifiers) it requires 54–59% more tokens than an agent-tailored tokenizer (colleague's POC). We need both capabilities simultaneously.

**2. "How much are you actually saving? Put it in dollar terms."**
Why? Translating a metric into a concrete business decision.
> **Answer.** Token count for identical text translates directly into compute for an identical number of bytes. Comparing v9 vs v8 on our suite: an average of +5.6% bytes/token (4.784 vs 4.532), which corresponds to ~5% fewer tokens for the same corpus. [EST.] On a run costing ~$2,200, that is ~$110; for a 4,096-token context window, it represents ~5% more text in context. **However:** this is purely a savings in token volume, not proof of superior model downstream quality (see Q6).

**3. "Why not just take Ania's tokenizer directly if it's already good?"**
Why? Academic honesty toward external work and clarifying our novel contribution.
> **Answer.** We adopt her vocabulary allocation method and state this openly. The differences are: our training corpus (agent data at 15% vs 11%), 3-digit grouping instead of single digits, and selecting the variant using prespecified criteria established prior to inspecting the numbers. The result: EN +5%, agent +3%, mathematics +6% (4.064 vs 3.848), chat +3%; PL −2.4% on FLORES. Whether it ties or wins depends on the target domain; the model screening run serves as the ultimate arbiter.

---

## Level 2 — Methodology

**4. "You chose the variant that won on the test set. That's data snooping / overfitting."**
Why? Integrity and credibility of the results.
> **Answer.** The historical gates included the domain geometric mean, zero dead tokens, code ≥ 98% of v8, PL ≥ v9 and no domain below 99% of v9. The team had previewed bench2. Testing successive nominees (v9, then v9-xd3b) made reused splits development evidence. N15 also identified an exposed Wolne Lektury file. Freeze a fresh test before the next decision.

**5. "How do you know the test texts were not present in the tokenizer training corpus?"**
Why? Without verifying leakage, every metric is suspect.
> **Answer.** Strict file-level disjointness (allocating different shards than those listed in the v8/v9/tok64k manifests) combined with a 13-gram overlap scan. Example: within the code validation set, 229 out of 1,436 segments exhibited contamination (shared files and open-source licenses from GitHub); after applying deduplication filtering, only 5 remained. For the tok64k training corpus, we can only verify file disjointness (as we did not compile that corpus ourselves), and we document this limitation explicitly.

**6. "Compression does not equal downstream quality. How do you know the model will actually be better?"**
Why? This is the fundamental research question, not an objection to brush aside.
> **Answer.** **We do not know yet.** This is precisely why we run a model screening trial: identical text volume in bytes (11.77 GB) across all training arms, evaluating BPB over the exact same validation byte split across 3 random seeds, guided by decision rules set prior to looking at the metrics (TOK-AB-01 specification). The literature indicates positive transfer: SuperBPE (superwords) reports +4.0 pp across 30 tasks at the 8B scale. However, that was demonstrated on their architecture, not ours.

**7. "A difference between 4.78 and 4.72 is just random noise."**
Why? Understanding what constitutes stochastic variance versus systematic measurement.
> **Answer.** A fixed tokenizer gives the same count every time on a fixed file. Another sample of documents can change the ranking. Resample paired document IDs, recompute total UTF-8 bytes divided by total tokens for each tokenizer, and report an interval for their difference. Set a practical tolerance before scoring. A zero-margin PL ≥ v9 gate favors the incumbent. For scale: on dev v2 (blocks of 100 lines, 2,000 resamples) within-sample intervals are ±0.05–0.5%, so differences below about 0.3% are unresolved (v8 vs v9.1 on code: +0.28% [−0.06; +0.61]). The bigger uncertainty is the data source: pOnczek v2 vs v9.1 is −1.89% [−2.02; −1.74] on our dev set but level on the external frozen set once MBPP line endings are normalised (home advantage). See TK05.

---

## Level 3 — Technical Details (Designed to Trip You Up)

**8. "Your regex split pattern is non-standard. Will v9 even run in llama.cpp?"**
Why? A model architecture that cannot be deployed into target runtime environments is practically useless.
> **Answer.** That was a real risk, and we closed it. llama.cpp has built-in pre-tokenization types; the new regex isn't there, so we are attaching a patch with the `slayer-clean-lines-d3` type (and `-xd3` for v9.1). HF vs llama.cpp parity test: **422/422 token-for-token** (13 datasets + 200 numeric strings). Without the patch, llama.cpp will split text differently than during training.

**9. "Why isn't `<tool_call>` a special token? You lose tokens on every call."**
Why? Safety versus savings.
> **Answer.** We lose a few tokens per call deliberately. llama.cpp converts the string representation of an added token into that token even within **untrusted text** (e.g., in webpage content being read by an agent), so an attacker could inject `<tool_call>` and the model would mistake it for a genuine invocation. In Ania's test, Qwen3 yielded 12/34 matches. Control tokens are formatted solely as `<|...|>`, which can be cleanly filtered out.

**10. "Digits in chunks of 3? But aren't single digits better for arithmetic?"**
Why? In-model mathematics.
> **Answer.** It is not that clear-cut. Singh and Strouse (2024) demonstrated that grouping digits in 3s **from the right** improves GPT-3.5/4 arithmetic, as the digits of addends and results align. Note, however, that Singh & Strouse evaluated inference using separators; this does not constitute training evidence for chunk orientation. Then there is compression: on mathematics, v9 achieves 4.064 vs tok64k (single digits) at 3.848, a +5.6% difference. However, this +5.6% reflects a bundled contrast between v9 and tok64k rather than a controlled comparison; isolating the effect requires a v9 single-digit ablation. We have not measured this directly on our model—it is a question slated for the 150M screen (using arithmetic tasks as an auxiliary metric).

**10b. "pOnczek has numeric superwords (`2026-`, `HTTP 200`) and compresses agent sessions better. Why don't you?"**
Why? Every lever carries a cost elsewhere.
> **Answer.** Verified across 1,800 random numbers spanning 4–12 digits: splitting consistent with "chunks of 3 from the right" is satisfied by v9 in **100%** of cases, by pOnczek in **19%** (`3201` → `32|01`), and by v8 in 32%. We took his idea and implemented a constrained version: superwords across numbers up to 3 digits, while longer numbers are strictly split in 3s from the right (`v9-xd3b`). This yields: **+2.9% on average (in-house; our lead over pOnczek is 3.4% on internal corpora, but on the external set we are level once MBPP line endings are normalised), agent sessions +2%, R2L 100%, 0 dead tokens**. His unconstrained version yielded +3.4% on home data, but R2L fell to 19%.

**10c. "So our colleague's recipe was better by 0.5 points. Why not adopt it?"**
Why? Pre-registered rule versus post-hoc outcome.
> **Answer.** Because the condition (R2L ≥ 99%) was committed to prior to reviewing numeric figures, derived from the arithmetic literature. Shifting the acceptance rule after seeing the metrics amounts to test-set overfitting. We capture 87% of the gain without sacrificing the constraint. If the 150M screen shows that R2L does not benefit our model's arithmetic, that constraint will be dropped and `v9-xd` will be brought back into consideration.

**11. "Where did the 75 dead tokens in v8 come from, and why does it matter if it still worked?"**
Why? Build pipeline integrity.
> **Answer.** The superword construction stage was fed a different split rule than the tokenization encoder: it merged `·don't`, whereas the regex during encoding splits ahead of `'`. Such a token can never be emitted from raw text, meaning its embedding vector receives zero gradient updates—wasted capacity in the vocabulary matrix. In v9, "every token must encode from its own text representation = 0 unencodable" is an enforced build gate.

**12. "What about Polish in NFD (decomposed diacritics)?"**
Why? Real-world data can be unnormalized.
> **Answer.** NFD text (e.g., text copied from a PDF on macOS) tokenizes differently because `ą` is stored as two distinct code points. We maintain ~20% of Polish documents in the tokenizer training corpus in NFD form as well, so the tokenizer learns representations for these structures; the length penalty is ~1.09× tokens, matching across both HF and llama.cpp (v8: FLORES-pl NFD +8.7%). We deliberately omit NFC normalization inside the tokenizer file because llama.cpp does not apply it: according to Ania, running the same tokenizer with NFC normalization on an NFD sentence yielded 23 tokens in HF compared to 48 in llama.cpp. A critical consideration for pretraining: ensure a proportion of NFD exists in the training mixture, otherwise ~1,500 such tokens will remain untrained.

---

## Level 4 — Strategy (where most candidates stumble)

**13. "Why 64K? Large modern models use 128K–200K."**
Why? A long-term commitment spanning the entire model family.
> **Answer.** The screening run validates the **tokenization methodology** at 64K. Vocabulary size is an independent architectural decision: across a model family scaling 1B → 4B → larger, the byte-level parameter cost trade-off yields for 128K: 1B +4%, 4B −3%, 11B −6% [EST., Ania's formula]. For context, in the 30M screen 65,536 embeddings with an embedding dimension of 384 take 25.2M parameters out of 51.7M in total (48.6%; ~27M non-embedding). Note that Lotz's transfer results across 350M to 2.7B regimes do not validate this small scale. v9-128K: an average of +10% bytes/token compared to v9-64K, code +5% relative to v8. Current recommendation: target 128K, with the final commitment made prior to training the 4B model.

**14. "Why mandate a single shared tokenizer across the entire family?"**
Why? Speculative drafting, distillation, architectural expansion.
> **Answer.** Operating a smaller model as a speculative draft engine for a larger model requires an **identical tokenizer**. Logit distillation likewise depends upon shared token IDs. SlayLiq (LFM3, 125K) and Slayer do not share an underlying vocabulary, precluding this capability today. LFM3 is disqualified as a shared family tokenizer: Polish text incurs a 1.84× higher token consumption penalty under it compared to Ania's 128K design.
**15. "What if the screening shows a tie?"**
Why? Preparedness for a result that does not support the hypothesis.
> **Answer.** Rule recorded prior to the run (distinguishing this historical decision rule from an inference about true quality): a tie across all domains = select the tokenizer based on compression and vocabulary hygiene (v9 still wins: 0 dead tokens, −5% tokens), without running the ~1B test. A tie is also an outcome: it indicates that at this scale, the tokenizer is not the quality bottleneck.

**16. "Wouldn't it be better to simply train the tokenizer on agent data, given that the agent primarily reads JSON?"**
Why? Response to a colleague's POC.
> **Answer.** Measured on his data (`test_ood`, identical formatter, v6 control = his figures): v9-64K achieves 3.92 characters/token, his "trajectories only" yields 3.27, Qwen3 achieves 3.24 (note that characters/token differs from UTF-8 bytes/token). A mixed corpus containing ~15% agent data yields better compression than agent data alone, without incurring a +32% penalty on Polish. Caveat: his tokenizer has a 32K vocabulary, whereas ours is 64K.
