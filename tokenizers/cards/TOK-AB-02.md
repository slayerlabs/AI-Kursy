# TOK-AB-02 · On-model screen of the v9.1 tokenizer, version 1.1

**Status (2026-12-09).** Card and instrument are frozen and have passed an independent pre-run review with no blocking findings. Nothing has been trained yet: the run waits for a cost decision (about 20 USD for three arms or about 27 USD for four, stage 1a on 8× RTX 4090). An earlier draft of this card proposed v7, v8, v9 and v9.1 directly at 150M without a shared training order; this version replaces it.

**Question.** Does v9.1 give lower validation bits per UTF-8 byte (BPB) and no worse generated code and JSON than its single-feature control and than v8, at equal training bytes and at equal training FLOPs?

## Arms (closed list, all 65,536 entries)

| arm | checksum | role |
|---|---|---|
| v9.1 | `1088a860` | candidate |
| v9 PR #37 (`v9-math8-pl30`) | `1136fd93` | single-feature control: same corpus and proportions, differs only in the pretokenization regex (d3 vs xd3), so v9.1 vs PR #37 isolates superwords across numbers |
| v8 | `42fd6800` | published baseline |
| conditional 4th arm | frozen before planning | in the frozen v1.1: the winner of compression round 1 and the one-time blind test, only if that round selects a variant rather than STOP. Proposed replacement if the round ends in STOP: "v9.1 without stage 2" (same recipe and 64K, no superwords), to test whether superwords help the model and not only compression (TK03); adopting it requires card version 1.2 |

The arms also contain a digit contrast for free: v8 groups digits by 3 from the left, PR #37 and v9.1 by 3 from the right (TK04).

## Seven fixes over TOK-AB-01, each a lesson

1. **BPB was biased against weaker compression.** The old evaluator cut long documents into disjoint 1,024-token blocks, so the start of every block was scored with almost no context, and v8, which needs more tokens for the same text, received 18.8% more such cuts. It also skipped the cost of ending a document. Now each document is scored as `[EOD] + document + [EOD]` with a sliding window of stride `block // 2`, so every token is scored exactly once with at least half a window of context. A small asymmetry in the instrument can be the same size as the effect you are measuring (practical margin here: 0.30% BPB).
2. **One document order for all arms.** TOK-AB-01 permuted windows after tokenization, so the same seed gave each arm different text in a different order. Now the tokenized corpus stores document boundaries and a sampler draws the same document permutation from (seed, epoch) for every tokenizer. At equal bytes, every arm sees the same documents in the same order, including during learning-rate decay.
3. **A clean equal-FLOP comparison.** With a warmup-stable-decay schedule, all arms train at constant learning rate up to S* − D, where S* is the smallest step count among arms and D = 20% of S*. The main run then decays over D steps to its own end (equal bytes), and a short branch from the saved checkpoint decays with the same shape to S* (equal FLOPs). Comparing at an intermediate step of a longer schedule would favour the arm with fewer steps (TK06).
4. **Clean, separated validation data.** One agent file was four concatenated blocks without document separators; it is now split into 1,399 records. All four domains are filtered against the union of the v8 and v9/v9.1 tokenizer corpora: 4,094 documents, 15.7 MB, 0 documents with at least 10% 13-gram overlap and 0 200-word windows with at least 50%. A disjointness scan against the 11.76 GB model training corpus must pass on the node before training starts.
5. **One error budget for the decision.** BPB on all four domains (PL, EN, code, agent; margin ±0.30%) and three generation measures (Python parses, Python indentation errors, valid JSON; margin ±2.0 percentage points) enter a single Holm correction at equal bytes (14 tests for three arms, 21 for four), keeping the family-wise error at or below 0.05. Separately correcting three families and promoting on any of them would have allowed about 14%. A confirmed harm in any of the four families (BPB or generation, equal bytes or equal FLOPs) rejects the arm. Two guards against confounding: a win only at equal FLOPs, without a win at equal bytes, does not promote (the arm may simply have seen more data); and for an arm that compresses worse and therefore trains more steps (v8, or stage 1 alone), a win at equal bytes must be confirmed at equal FLOPs. If no arm advances and all fall inside the 90% equivalence band, the escalation to a ~1B run stops.
6. **Generation prompts without leaks and with an equal byte budget.** 262 tasks from the cleaned validation data: 62 Python functions (at most one per source file, prompt = file imports plus the function signature and docstring) and 200 JSON tasks (one per conversation). An oracle check and a negative trap both pass 262/262. Output is cut at a UTF-8 character boundary to at most 1,024 bytes, so a tokenizer with longer tokens gets no extra text for the same token limit.
7. **A two-step scale ladder.** Stage 1a: 51.7M parameters in total (26.6M without embeddings), context 1,024, 5 seeds (1337, 1, 2, 3, 4). Stage 1b (about 154M without embeddings, context 2,048) runs only if 1a does not settle the decision.

## Statistics

The binding test is Welch's two-sample test on per-seed BPB with n = 5 seeds per arm, plus 90% two one-sided tests (TOST) for equivalence and the minimum detectable effect at 80% power. Because seeds now share the document order and the non-embedding initialisation, a paired t-test over seeds (4 degrees of freedom) is reported as a pre-registered sensitivity check, not as the decision. The final verdict is computed by script from raw floats.

**Known limits.** The causal attention mask is not reset at document boundaries inside a packed training window (as in the earlier recipe); evaluation isolates documents. Code-generation signals may sit near the floor at 51.7M.

**Auxiliary, weight 0 in the decision.** A separate post-hoc arithmetic probe on the final checkpoints: 480 addition problems of 2 to 9 digits, split by whether the carry changes the answer's length, with exact match and teacher-forced bits per answer digit. It reads the left-to-right vs right-to-left digit contrast between v8 and the other arms. No arm uses single digits.
