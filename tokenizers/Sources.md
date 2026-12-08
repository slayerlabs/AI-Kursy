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
- Singh and Strouse 2024, *Tokenization counts*, arXiv 2402.14903 (abstract + Fig. 1): grouping digits from the right improves GPT-3.5/4 arithmetic (note: Singh & Strouse demonstrate inference with separators, which is not training evidence for chunk orientation).
- Tao et al. 2024 (vocabulary scaling laws; via tok64k README): optimal vocabulary size grows with model parameter count.

## Our files (as of 2026-12-07)

- Variant selection script: selection criterion (dev, 4 or 6 domains, hard conditions; geometric mean across domains + conditions; note: geometric mean implies +10% and -9.09% cancel, whereas 1.1 × 0.9 = 0.99).
- Vocabulary audit script: dead tokens, punctuation+`\n`, `\n`+indentation, longest token.
- Colleague's agent session benchmark script (v6 control = his POC).
- Model screening test card (pre-registered scorecard before numbers).
- [Tokenizer-Lever-Studies](Tokenizer-Experiments.md): research record on levers (N8–N15).
- Ania, `slayerlabs/tokenizer/Ania/tok64k/README.md`: memo with ablations (MBPP, `IndentationError`) — unverified secondary evidence; primary sources have not been directly read by our team.
