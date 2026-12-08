---
type: nauka-zrodla
title: "Źródła — Tokenizery"
date: 2026-12-07
---

# Źródła

## Prace (zakres przeczytania w nawiasie)

- Liu i in. 2025, *SuperBPE: Space Travel for Language Models*, arXiv 2503.13423 (abstrakt): superwordy przez spacje; do 33% mniej tokenów przy 200K; 8B od zera +4,0 pp średnio na 30 zadaniach, MMLU +8,2, 27% mniej obliczeń przy inferencji.
- Schmidt i in. 2025, *BoundlessBPE*, arXiv 2504.00178 (abstrakt): pretokenizacja przekrzywia rozkład w stronę całych częstych słów, ogranicza zysk z większego słownika.
- Schmidt i in. 2024, *Tokenization Is More Than Compression*, EMNLP (abstrakt + wstęp): 64 modele 350M–2,4B; mniej tokenów ≠ lepiej; pretokenizacja ma znaczenie.
- Goldman i in. 2024, *Unpacking Tokenization: Evaluating Text Compression and its Correlation with Model Performance*, [arXiv 2403.06265](https://arxiv.org/abs/2403.06265): kontrprzykład do „kompresja ≠ jakość”, kompresja wiąże się z wynikami modeli.
- Lotz i in. 2025, *Beyond Text Compression*, ACL (abstrakt + wstęp): 350M przewiduje różnice z 2,7B; w ustawieniach wielojęzycznych różnice trwałe.
- Zouhar i in. 2023, *Tokenization and the Noiseless Channel*, ACL (abstrakt): efektywność Rényiego koreluje z jakością lepiej niż kompresja.
- Land i Bartolo 2024, *Fishing for Magikarp*, EMNLP (abstrakt): tokeny niedouczone psują zachowanie modelu.
- Singh i Strouse 2024, *Tokenization counts*, arXiv 2402.14903 (abstrakt + rys. 1): grupowanie cyfr od prawej poprawia arytmetykę GPT-3.5/4.
- Tao i in. 2024 (prawa skalowania słownika; przez README tok64k): optymalny słownik rośnie z modelem.

## Nasze pliki (stan 7.12.2026)

- Skrypt wyboru wariantu: kryterium wyboru (dev, 4 lub 6 domen, warunki; średnia geometryczna z domen + warunki).
- Skrypt audytu słownika: martwe tokeny, interpunkcja+`\n`, `\n`+wcięcie, najdłuższy token.
- Skrypt pomiaru sesji agentów kolegi (kontrola v6 = jego POC).
- Karta testu przesiewu na modelu (karta przed liczbami).
- [Badania-Dzwignie-Tokenizera](Badania-Dzwignie-Tokenizera.md): zapis badań nad dźwigniami (N8–N15).
- Ania, `slayerlabs/tokenizer/Ania/tok64k/README.md`: memo z ablacjami (MBPP, `IndentationError`) — źródła pierwotne nieczytane przez nas.
