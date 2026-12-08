---
type: nauka-lekcja
id: TK03
title: "Superwordy: tokeny ponad słowami, ich zysk, koszt i nasycenie"
status: szkic
author: Arkadiusz Słota
date: 2026-12-07
tags: [nauka, tokenizer, superbpe, superword]
format: "nasz przypadek -> reguła; teza na ławie; mini-sprawdzenie; zadanie; sparing; klucz"
---

# TK03 — Superwordy

**Po co ta lekcja:** superwordy to główny powód, dla którego v9 i tok64k biją v8 na JSON-ie i sesjach agentów. Musisz umieć powiedzieć, jak powstają, ile dają, ile kosztują i dlaczego „więcej” przestało pomagać.

## 📖 Porcja 1 — co to jest superword

W zwykłym BPE regex tnie tekst na słowa (z jedną spacją z przodu), więc żaden token nie obejmie dwóch słów. **Superword** to token, który obejmuje kilka słów razem ze spacjami i interpunkcją.

Z TK01, JSON narzędzia w v9:
`{"` · `name":·"` · `get_` · `weather` · `",·"arguments":·{"` · `city` · `":·"` · `Krak` · `ów` · `"}}` → **10 tokenów** (v8: 18).

Superwordy u nas, w liczbach (tokeny ze spacją w środku, audyt słownika):

| tokenizer | tokenów ze spacją w środku |
|---|---:|
| v9 (16K budżetu superwordów) | 10 228 |
| v9-sw24k | 12 793 |
| v9-sw32k | 13 336 |

✅ Sprawdzenie: dlaczego JSON i definicje narzędzi zyskują na superwordach najwięcej?

## 📖 Porcja 2 — jak się je uczy (dwa etapy)

Przepis wspólny dla SuperBPE (Liu i in. 2025) i dla metody Ani:
1. **Etap 1:** zwykłe BPE na słowach (regex tnie na słowa), aż do części słownika (u nas 48 896 tokenów bazowych + 256 strukturalnych).
2. **Etap 2:** luzujemy regex: scalenia mogą przechodzić przez spacje i interpunkcję, **ale nigdy przez nową linię, wcięcie ani cyfry** (to jest „w obrębie linii”, wariant Ani), i dokładamy resztę słownika (16 384 superwordy).

Dlaczego „w obrębie linii”: superwordy przez nową linię odtwarzałyby problem z TK02 (sklejanie końca linii z kolejną). Ania powołuje się na Apertus: superwordy na regexie sklejającym interpunkcję **zbiły MBPP z 0,058 do 0,004**, a na czystym regexie były neutralne (memo, źródła pierwotnego nie czytaliśmy). Superwordów przez interpunkcję na czystym podziale (nasz wariant) nikt jeszcze nie mierzył na modelu. To główna hipoteza przesiewu.

✅ Sprawdzenie: co by się stało z kodem, gdyby superwordy mogły przechodzić przez nową linię?

## 📖 Porcja 3 — ile dają (bez superwordów vs z nimi)

Liczby Ani na jej zestawie bench2 (B/token, więcej = lepiej):

| wariant | PL | EN | kod | agent |
|---|---:|---:|---:|---:|
| clean0: czysty podział, **bez** superwordów | 4,42 | 4,51 | 3,49 | 3,29 |
| cleanw8: + 8K superwordów tylko ze słów (jak Apertus) | 4,59 | 5,07 | 3,53 | 3,40 |
| **cleanl16: + 16K superwordów w linii** | 4,77 | 5,33 | 4,05 | 4,87 |

**Wniosek:** sam czysty podział kosztuje kompresję (kod −16% wobec v8), a superwordy w linii ją odzyskują, a na agencie dają ogromny skok (3,29 → 4,87).

Dowód na poziomie modelu jest w literaturze: SuperBPE przy 8B, tym samym słowniku 200K i tych samych obliczeniach dał **+4,0 pp średnio na 30 zadaniach (MMLU +8,2)** i 27% mniej obliczeń przy inferencji. To nie nasz model, ale kierunek.

## 📖 Porcja 4 — nasycenie: dlaczego więcej przestało pomagać

Dziś zmierzyliśmy (dev = nasz zestaw, kryterium przed liczbami):

| wariant | średnia geom. 4 domen | zmiana |
|---|---:|---:|
| v9 (16K) | 4,784 | — |
| sw24k | 4,789 | +0,1% |
| sw32k | 4,789 | +0,1% |
| s2all (etap 2 na całej próbce zamiast co 4. dokumentu) | 4,791 | +0,15% |

Moja prognoza przed liczbami: agent +3–6%. Wyszło +0,4%. **Prognoza chybiona i zapisujemy to.**

Dlaczego: z +8K budżetu przybyło tylko 543 tokenów ze spacją w środku. Częstych fraz międzysłownych jest skończenie wiele; dodatkowe miejsca idą na rzadkie scalenia. Konkurencyjna hipoteza („za mała próbka etapu 2”) dała +0,15%, czyli też poniżej progu 0,5%. To zgodne z BoundlessBPE (Schmidt i in. 2025): rozkład tokenów jest przekrzywiony w stronę częstych całych słów, więc dokładanie słownika daje coraz mniej.

## 📖 Porcja 5 — koszt superwordów: granica promptu

Superwordy mają jeden ukryty koszt. Gdy prompt urywa się w środku frazy, tokenizer tnie go inaczej niż ten sam tekst w całości (bo nie widzi dalszej części, którą superword by objął). Model widział w treningu pełne frazy, więc na granicy promptu dostaje „niekanoniczne” cięcie.

Ania zmierzyła odsetek promptów urwanych po słowie, które tną się inaczej niż w pełnym tekście (PL / EN / kod / agent): tok64k 12 / 19 / 27 / **59%**, v8 11 / 19 / 28 / 46%. Najmocniej w agencie, bo tam superwordów jest najwięcej. Dla porównania Llama 3 bez superwordów: PL 0,7%, kod 20%.

**Co z tego wynika:** przy generowaniu dobrze jest zaczynać odpowiedź od granicy, którą model zna (np. nowa linia albo token sterujący), albo stosować „token healing” (cofnięcie ostatniego tokenu promptu). To do sprawdzenia przy Slayer v9 w praktyce.

## 🔁 Hipoteza na ławie

**Hipoteza:** „Superwordy to czysty zysk: mniej tokenów, ta sama treść.”
Podważ.

> 🔑 Klucz: (1) granica promptu: do 59% promptów agentowych tnie się inaczej niż w pełnym tekście; (2) superwordy zabierają miejsce tokenom bazowym, a rzadkie superwordy będą niedouczone (Magikarp); (3) przez interpunkcję na regexie sklejającym zbiły MBPP (Apertus w memo Ani); (4) nasycenie: przy 64K więcej superwordów nie daje nic. Wniosek: superwordy w linii na czystym podziale = duży zysk kompresji (agent), koszt na granicy promptu; jakość na modelu to otwarte pytanie (przesiew). Co by to obaliło: v9 nie lepszy od v8 w BPB agenta/JSON przy 150M.

## 🧪 Zadanie

Porównaj v9 z v9-sw32k skryptem wyboru wariantu (średnia geometryczna z domen + warunki) i przed odczytem zapisz, o ile procent sw32k będzie lepszy na agencie. Porównaj z prognozą.

## 🥊 Sparing

1. „Czemu nie daliście 32K superwordów, skoro agent zyskuje?”
2. „Superwordy to sztuczka pod benchmark kompresji.”
3. „Co się dzieje, gdy użytkownik urwie prompt w pół frazy?”

> 🔑 (1) Zmierzone: +0,1% średnio, a polski spadł poniżej v9 (warunek PL ≥ v9 oblany); nasycenie: +543 tokenów ze spacją przy +8K budżetu. (2) SuperBPE pokazało zysk na modelu (+4,0 pp, 8B, ten sam słownik i obliczenia), a my sprawdzamy to przesiewem z kartą przed liczbami. (3) Tnie się inaczej niż w treningu (do 59% w agencie u tok64k); łagodzimy to granicą na nowej linii albo token healingiem, do sprawdzenia w praktyce.
