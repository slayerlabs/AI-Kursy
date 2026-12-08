---
type: course-glossary
title: "Glossary — Tokenizers"
date: 2026-12-07
---

# Glossary

| Term | meaning |
|---|---|
| token | a slice of bytes from the vocabulary; the model only sees its ID |
| vocabulary | the list of tokens (in our setup: 65,536 or 131,072) |
| Byte Pair Encoding | building a vocabulary by iteratively merging the most frequent pair of adjacent tokens |
| byte-level | starting from 256 byte tokens, ensuring any arbitrary text can be encoded |
| pre-tokenization | splitting text into chunks prior to BPE; BPE cannot merge across their boundaries |
| clean split | a newline does not merge with punctuation or indentation |
| superword | a token spanning multiple words with punctuation or whitespace |
| unreachable token | a token that cannot be produced from text |
| under-trained token | a token rarely encountered during model training (glitch token) |
| bytes per token, compression | compression metric; higher = fewer tokens for the same text |
| Rényi efficiency | measure of vocabulary usage uniformity (Zouhar 2023) |
| bits per byte (BPB) | model quality metric comparable across different tokenizers |
| decontamination | verifying that evaluation text was not present in the training corpus |
| dev / held-out test | dev is used for selection; held-out test is inspected only once |
| special / added tokens | e.g. `<|im_start|>`; single dedicated ID, never merged with text |
| Unicode normalization | decomposed vs. composed characters with diacritics |
| tokenizer family | a shared tokenizer across models of varying sizes (drafting, distillation) |
