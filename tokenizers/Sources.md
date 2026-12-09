---
type: course-sources
title: "Sources — Tokenizers"
date: 2026-12-07
---

# Sources

## Papers (reading scope in parentheses)

- Liu et al. 2025, *SuperBPE: Space Travel for Language Models*, arXiv 2503.13423 (abstract): superwords across spaces; up to 33% fewer tokens at 200K; 8B from scratch +4.0 pp on average across 30 tasks, MMLU +8.2, 27% less compute at inference.
- Schmidt et al. 2025, *BoundlessBPE*, arXiv 2504.00178 (abstract): pretokenization skews the distribution toward entire frequent words, bounding the gain from a larger vocabulary.
- Schmidt et al. 2024, *Tokenization Is More Than Compression*, EMNLP (abstract + introduction): 64 models 350M–2.4B; fewer tokens ≠ better; pretokenization matters.
- Lotz et al. 2025, *Beyond Text Compression*, ACL (abstract + introduction): 350M predicts differences seen at 2.7B; in multilingual settings differences persist (note: Lotz transfer 350M to 2.7B does not validate 30M scale).
- Zouhar et al. 2023, *Tokenization and the Noiseless Channel*, ACL (abstract): Rényi efficiency correlates with downstream quality better than raw compression.
- Land and Bartolo 2024, *Fishing for Magikarp*, EMNLP (abstract): undertrained tokens degrade model behavior.
- Singh and Strouse 2024, *Tokenization counts*, arXiv 2402.14903 (abstract, Table 1, Sections 4.1 and 5.2): grouping digits from the right improves GPT-3.5/4 arithmetic; left-to-right errors concentrate where the answer is longer than the addends; the gap shrinks with model scale (note: Singh & Strouse demonstrate inference with separators, which is not training evidence for chunk orientation, and they do not run single-digit models in the same experiment).
- LG AI Research 2026, *K-EXAONE Technical Report*, arXiv 2601.01739 (Section 2.2): a 236B production MoE adopts SuperBPE; superwords make up about 20% of its 150K vocabulary.
- Schmidt, Tanner et al. 2026, *Faster Superword Tokenization*, COLM 2026, arXiv 2604.05192 (introduction): BoundlessBPE and SuperBPE training made over 600× faster; slow training named as the barrier to adoption.
- Provilkov et al. 2020, *BPE-Dropout*, arXiv 1910.13267 (abstract): randomly skipping merges during training exposes the model to non-canonical segmentations.
- Golkar et al. 2023, *xVal*, arXiv 2310.02989 (abstract): continuous number encoding for scientific data, not a text-tokenizer replacement.
- llama.cpp `src/llama-vocab.cpp`, master on 2026-12-09: pre-tokenizer types `exaone-moe` and `raon` (words joined across a space) and `tiny_aya`, `raon` (digits grouped by 3 from the right).
- Multilingual Tokenizer Leaderboard, `eduagarcia/multilingual-tokenizer-leaderboard` (Space code `api.py`, `submit.py`, `tokenizer_evaluate.py`): EBPB and EBPB_full formulas, automatic evaluation and upload.
- Tao et al. 2024 (vocabulary scaling laws; via tok64k README): optimal vocabulary size grows with model parameter count.

## Our files (as of 2026-12-07)

- Variant selection script: selection criterion (dev, 4 or 6 domains, hard conditions; geometric mean across domains + conditions; note: geometric mean implies +10% and -9.09% cancel, whereas 1.1 × 0.9 = 0.99).
- Vocabulary audit script: dead tokens, punctuation+`\n`, `\n`+indentation, longest token.
- Colleague's agent session benchmark script (v6 control = his POC).
- Model screening test card (pre-registered scorecard before numbers).
- [Tokenizer-Lever-Studies](Tokenizer-Experiments.md): research record on levers (N8–N15).
- Ania, `slayerlabs/tokenizer/Ania/tok64k/README.md`: memo with ablations (MBPP, `IndentationError`) — unverified secondary evidence; primary sources have not been directly read by our team.
- Public releases (2026-12-09, Apache-2.0): `SlayerLab/slayer-tokenizer-v9.1-64k` and `SlayerLab/slayer-tokenizer-v9.1-128k` on Hugging Face, with the standalone llama.cpp patch and the parity record (500/500 for both sizes).
