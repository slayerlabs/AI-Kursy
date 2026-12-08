---
type: nauka-readme
title: "README — Nauka: Tokenizery od podstaw do Wojen tokenizerów"
status: szkic
date: 2026-12-07
author: Arkadiusz Słota
tags: [nauka, tokenizer, bpe, superword, ewaluacja, readme]
---

# README — „Tokenizery: od BPE do Wojen tokenizerów”

> Kurs, po którym umiesz wyjaśnić i obronić każdą decyzję w Slayer v9: dlaczego czysty podział, dlaczego superwordy w linii, dlaczego cyfry po 3, jak mierzymy i dlaczego kompresja to nie jakość. Na naszych liczbach z 7.12.2026. Metoda: „twierdzenie na ławie oskarżonych”, żadnej tezy bez dowodu.

## 🤖 Uczysz się z asystentem AI?
**Instrukcja dla asystenta: [AGENTS.md](AGENTS.md)** — jedna porcja na raz, nasz przypadek przed teorią, uczeń formułuje konkurencyjne wyjaśnienie z prognozą, klucz zakryty, sparing na końcu.

## 📚 Kolejność

| # | Temat | Nasz przypadek | Status |
|---|---|---|---|
| **TK01** | [Czym jest token i jak BPE buduje słownik](Lekcje/TK01-Token-i-BPE.md) | jedno zdanie, JSON i kod w v6/v8/v9/tok64k/LFM3 | gotowa (szkic) |
| **TK02** | [Regex podziału: gdzie wolno łączyć, a gdzie nie](Lekcje/TK02-Regex-Podzialu.md) | `):⏎` w v8, `⏎···` w v6; martwe tokeny: v8 (75), xd3 (283), 128K (`²`) | gotowa (szkic) |
| **TK03** | [Superwordy (SuperBPE), ich koszt i nasycenie](Lekcje/TK03-Superwordy.md) | 16K→24K→32K: +0,1%; granica promptu do 59% | gotowa (szkic) |
| **TK04** | [Cyfry, NFD, tokeny specjalne, llama.cpp](Lekcje/TK04-Cyfry-NFD-Tokeny-Specjalne.md) | `202|6` vs `2|026`; v9.1: superwordy przez liczby bez łamania cięcia od prawej (+2,9%); pokrycie 000–999; llama.cpp 422/422 | gotowa (szkic) |
| **TK05** | [Jak mierzymy tokenizer](Lekcje/TK05-Jak-Mierzymy.md) | 6 domen, minimum domen, Rényi, dev vs test końcowy, skan 13-gramów | gotowa (szkic) |
| **TK06** | [Test na modelu i rodzina słowników](Lekcje/TK06-Test-Na-Modelu-I-Rodzina.md) | BPB vs strata, przesiew 30M (kompresja ≠ jakość, równe bajty ≠ równe obliczenia, nasze dwie poprawione interpretacje), 64K vs 128K | gotowa (szkic; werdykt 30M po 3. ziarnie) |
| 🥊 | [Sparing: 18 pytań w 4 poziomach, każde z „Po co?”](Sparing.md) | pytania z sali z kluczem | gotowy (szkic) |

Dodatkowo: [Glosariusz](Glosariusz.md) (PL ↔ EN), [Zrodla](Zrodla.md) (prace i nasze pliki), zapis badań nad dźwigniami (N8–N15) w [Badania-Dzwignie-Tokenizera](Badania-Dzwignie-Tokenizera.md), ściąga na czwartek [Wojny-Tokenizerow-sciaga](Wojny-Tokenizerow-sciaga.md), przegląd cudzych benchmarków i wyniki TokEval [Jak-inni-mierza-tokenizery](Jak-inni-mierza-tokenizery.md), dziennik 22 wariantów (wewnętrzny).

## 🎓 Bramka końcowa
Uczeń w 5 minut, bez notatek, tłumaczy komuś z zewnątrz: (1) co v9 robi inaczej niż v8 i dlaczego, (2) jaką liczbą to udowodniliśmy, (3) czego jeszcze nie wiemy i jak to sprawdzamy. Potem odpiera 5 pytań ze sparingu.
