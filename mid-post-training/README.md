---
type: nauka-readme
title: "README — Nauka: Mid- i post-training małych modeli (od bazy do instruct)"
status: szkic
data: 2026-12-06
created_at: 2026-12-06
author: Arkadiusz Słota
tags: [nauka, mid-training, sft, dpo, rl, ewaluacja, readme]
---

# README — Nauka: „Mid- i post-training małych modeli”

> Pakiet do nauki, jak z modelu bazowego (Slayer1B, SlayLiq 1.7B) zrobić dobry model instruct, na podstawie najlepszych otwartych przepisów (OLMo 2 + Tülu 3, Olmo 3, SmolLM3, Qwen3) i pracy o samym mid-trainingu. Metoda: **„twierdzenie na ławie oskarżonych”**, cztery bramki jakości, **żadnej tezy bez dowodu**. Do każdej lekcji (poza MP01) zespół przygotowuje tani eksperyment na naszym checkpoincie z kartą przed biegiem.

## 🤖 Uczysz się z asystentem AI?
**Instrukcja dla asystenta: [AGENTS.md](AGENTS.md)** — jedna porcja na raz, uczeń rzuca antytezę, klucz zakryty, żadnej tezy bez dowodu.

## 📚 Kolejność i zakres

| # | Temat | Nitka | Eksperyment | Status |
|---|-------|-------|-------------|--------|
| **MP01** | [Mapa etapów: co zmienia który etap i czym to zmierzyć](Lekcje/MP01-Mapa-Etapow.md) | N1 | — | gotowa (szkic) |
| **MP02** | [Mid-training: wygaszanie lr i dane, microanneal](Lekcje/MP02-Mid-Training-Wygaszanie-I-Dane.md) | N2 | MP02-E1: wygaszanie vs stały lr (karta gotowa) | gotowa (szkic) |
| **MP03** | [SFT: szablon, maska straty, mieszanka, dekontaminacja](Lekcje/MP03-SFT-Format-Maska-Mieszanka.md) | N1 | A/B/C/D na 1/3/10 mln tok. | gotowa (szkic) |
| **MP04** | [Preferencje: DPO, kontrast par, długość](Lekcje/MP04-Preferencje-DPO.md) | N3 | mały DPO z kontrolą długości | gotowa (szkic) |
| **MP05** | [RL z weryfikowalną nagrodą, GRPO, destylacja](Lekcje/MP05-RL-Weryfikowalna-Nagroda-I-Destylacja.md) | N3, N4 | GRPO vs SFT na odpowiedziach nauczyciela | gotowa (szkic) |
| **MP06** | [Ewaluacja dev/niewidziane, dekontaminacja, łączenie wag](Lekcje/MP06-Ewaluacja-I-Laczenie-Modeli.md) | N5 | soup vs najlepszy pojedynczy | gotowa (szkic) |

Dodatkowo: [Nitki-Dialektyczne](Nitki-Dialektyczne.md) (N1–N5: teza ↔ antyteza → synteza z kryterium obalenia i stanem bramek), [Glosariusz](Glosariusz.md) (PL ↔ EN), [Zrodla](Zrodla.md) (baza faktów z odnośnikami do sekcji i tabel, z zakresem przeczytania).

## 🧭 Szkielet przepisu (na jednej linii)

```
pretrening (stały lr) → mid-training (lr → 0 + lepsze dane) → [długi kontekst] → SFT → DPO → RL z weryfikowalną nagrodą → [łączenie wag]
```

## 🎓 Bramka końcowa kursu
Uczeń samodzielnie pisze kartę przed biegiem dla pełnego przebiegu „baza → instruct” naszego modelu: cel każdego etapu, dane z dekontaminacją, miara główna i kontrolna, gałąź kontrolna, próg z rozkładu, część niewidziana. Karta przechodzi recenzję zespołu.

## 🔗 Źródła prawdy
- [Zrodla](Zrodla.md): Tülu 3 (arXiv 2411.15124), OLMo 2 (2501.00656), Olmo 3 (2512.13961), Qwen3 (2505.09388), Midtraining Bridges (2510.14865), SmolLM3 (blog HF, 2025), DeepSeekMath (2402.03300); z abstraktów: LIMA (2305.11206), DPO (2305.18290), MiniCPM (2404.06395), DeepSeek-R1 (2501.12948).
- Nasze modele i evale: karty SlayerLab na Hugging Face, Track.
- Karty eksperymentów: MP02-E1 (gotowa), kolejne w przygotowaniu.
