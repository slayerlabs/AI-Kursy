---
type: nauka-readme
title: "README — Nauka: Tokenizery od podstaw do Wojen tokenizerów"
status: szkic
date: 2026-12-07
author: Arkadiusz Słota
tags: [nauka, tokenizer, bpe, superword, ewaluacja, readme]
---

# README — „Tokenizery: od BPE do Wojen tokenizerów”

## ⚠️ Erraty po recenzji (8.12.2026)

Dziękujemy Kacprowi Wikiełowi za recenzję metodologiczną. Nic nie ukrywamy: przy każdym punkcie stare twierdzenie → nowe.

1. **Przesiew 30M (TK06):** „v9.1 wygrywa na EN i idzie do 150M” → po korekcie (Welch 95% CI, Holm na 8 porównań) broni się tylko „tok64k gorszy na PL”, v9.1 to ramię eksploracyjne dopisane po starcie, a jego wybór opiera się na kompresji, nie na modelu ([wykres](img/przesiew-30m-holm.png)).
2. **„Na progu to nie wynik” (TK06):** zasada stosowana tylko do v9 → dotyczy też v9.1 (EN −0,59% przy progu 0,5%), czego wcześniej nie zrobiliśmy.
3. **„10M nie wystarczy” (TK06):** argument tylko przeciw 10M → przy 30M embeddingi to nadal ~2/3 parametrów (25,2M z 32–39M), co adresuje dopiero 150M bez embeddingów.
4. **„Kompresja ≠ jakość” (TK06, ściąga):** wniosek z jednego kontrastu (tok64k) → oparty na literaturze (Schmidt i in. 2024; kontrprzykład Goldman i in. 2024), a nasz kontrast jest z nią zgodny, ale zakłócony (korpus, cyfry, regex, superwordy naraz).
5. **TokEval ([Jak-inni-mierza-tokenizery](Jak-inni-mierza-tokenizery.md)):** „nasze decyzje to dokładnie miary, które przewidują MBPP” i „Rényi to niezależny argument za v9.1” → dopasowanie do AST mamy gorsze niż v8, Rényi przewidział odwrotnie dla tok64k, a TokEval zaleca miary wewnętrzne do odsiewu.
6. **Szum kompresji ([Sparing](Sparing.md), pyt. 7):** „deterministyczna, więc to nie szum” → dev to próbka, bootstrap daje ±0,05–0,5%, różnice < ~0,3% są nierozstrzygnięte, a jeszcze większą niepewność daje źródło danych.
7. **Testy końcowe (TK05):** „dotykamy raz, dla zwycięzcy” → bench2 i testy końcowe użyliśmy dla kolejnych zwycięzców, więc stały się dev; test końcowy od 8.12 to zamrożony cudzy zestaw (KLEJ + 5), a kryterium „≥ v9” z zerowym marginesem zastępuje próg max(połowa przedziału bootstrap, 0,5%).
8. **Nagłówek „+2,9%” (TK04, ściąga, Badania):** bez zastrzeżeń → „na naszym dev”, obok cudzy test (średnia 10 domen: v9.1 4,62, pOnczek v2 4,58, tok64k 4,34).
9. **Dwa „v9” i jednostki:** jedno słowo na dwa artefakty → hash przy liczbach (`7cede60c` = ramię C przesiewu 30M, `1136fd93` = PR #37), a „3,92 vs 3,24” opisujemy jako znaki na token na sesjach agentów, osobno od bajtów na token.
10. **Rényi:** cztery liczby bez opisu (0,478 / 0,4779 / 0,635 / 0,468→0,509) → przy każdej α i zestaw (α = 2,5 na naszym dev v1 albo v2; α = 2 w TokEval).
11. **Plan 150M (TK06):** v9.1, v7, v8 → v9.1, PR #37, v8, v7, bo para v9.1 vs PR #37 różni się tylko regexem i izoluje efekt superwordów przez liczby.

> Kurs, po którym umiesz wyjaśnić i obronić każdą decyzję w Slayer v9: dlaczego czysty podział, dlaczego superwordy w linii, dlaczego cyfry po 3, jak mierzymy i dlaczego kompresja to nie jakość (literatura: Schmidt i in. 2024, [arXiv 2402.18376](https://arxiv.org/abs/2402.18376); kontrprzykład: Goldman i in. 2024, [arXiv 2403.06265](https://arxiv.org/abs/2403.06265); nasz kontrast tok64k jest z nią zgodny, ale zakłócony). Na naszych liczbach z 7.12.2026. Metoda: „twierdzenie na ławie oskarżonych”, żadnej tezy bez dowodu.

## 🤖 Uczysz się z asystentem AI?
**Instrukcja dla asystenta: [AGENTS.md](AGENTS.md)** — jedna porcja na raz, nasz przypadek przed teorią, uczeń formułuje konkurencyjne wyjaśnienie z prognozą, klucz zakryty, sparing na końcu.

## 📚 Kolejność

| # | Temat | Nasz przypadek | Status |
|---|---|---|---|
| **TK01** | [Czym jest token i jak BPE buduje słownik](Lekcje/TK01-Token-i-BPE.md) | jedno zdanie, JSON i kod w v6/v8/v9/tok64k/LFM3 | gotowa (szkic) |
| **TK02** | [Regex podziału: gdzie wolno łączyć, a gdzie nie](Lekcje/TK02-Regex-Podzialu.md) | `):⏎` w v8, `⏎···` w v6; martwe tokeny: v8 (75), xd3 (283), 128K (`²`) | gotowa (szkic) |
| **TK03** | [Superwordy (SuperBPE), ich koszt i nasycenie](Lekcje/TK03-Superwordy.md) | 16K→24K→32K: +0,1%; granica promptu do 59% | gotowa (szkic) |
| **TK04** | [Cyfry, NFD, tokeny specjalne, llama.cpp](Lekcje/TK04-Cyfry-NFD-Tokeny-Specjalne.md) | `202|6` vs `2|026`; v9.1: superwordy przez liczby bez łamania cięcia od prawej (+2,9% na naszym dev; cudzy test, średnia 10 domen: 4,62 vs pOnczek v2 4,58 vs tok64k 4,34); pokrycie 000–999; llama.cpp 422/422 | gotowa (szkic) |
| **TK05** | [Jak mierzymy tokenizer](Lekcje/TK05-Jak-Mierzymy.md) | 6 domen, minimum domen, Rényi, dev vs test końcowy, skan 13-gramów | gotowa (szkic) |
| **TK06** | [Test na modelu i rodzina słowników](Lekcje/TK06-Test-Na-Modelu-I-Rodzina.md) | BPB vs strata, przesiew 30M po korekcie (broni się tylko „tok64k gorszy na PL”; kompresja ≠ jakość: zgodne z literaturą, ale zakłócone; równe bajty ≠ równe obliczenia), ograniczenia 30M, plan 150M, 64K vs 128K | gotowa (szkic; werdykt 30M po korekcie z 8.12) |
| 🥊 | [Sparing: 18 pytań w 4 poziomach, każde z „Po co?”](Sparing.md) | pytania z sali z kluczem | gotowy (szkic) |

Dodatkowo: [Glosariusz](Glosariusz.md) (PL ↔ EN), [Zrodla](Zrodla.md) (prace i nasze pliki), zapis badań nad dźwigniami (N8–N15) w [Badania-Dzwignie-Tokenizera](Badania-Dzwignie-Tokenizera.md), ściąga na czwartek [Wojny-Tokenizerow-sciaga](Wojny-Tokenizerow-sciaga.md), przegląd cudzych benchmarków i wyniki TokEval [Jak-inni-mierza-tokenizery](Jak-inni-mierza-tokenizery.md), dziennik 22 wariantów (wewnętrzny).

## 🎓 Bramka końcowa
Uczeń w 5 minut, bez notatek, tłumaczy komuś z zewnątrz: (1) co v9 robi inaczej niż v8 i dlaczego, (2) jaką liczbą to udowodniliśmy, (3) czego jeszcze nie wiemy i jak to sprawdzamy. Potem odpiera 5 pytań ze sparingu.
