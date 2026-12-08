---
type: nauka-hipotezy
title: "Hipotezy kursu Mid- i post-training (silne wnioskowanie)"
status: szkic
author: Arkadiusz Słota
date: 2026-12-08
tags: [nauka, mid-training, post-training, hipotezy, silne-wnioskowanie, eksperymenty]
---

# Hipotezy

Ten plik zastępuje wcześniejsze „nitki dialektyczne” (teza, antyteza, synteza, bramki). Powód (recenzja Kacpra Wikieła, 8.12.2026): tezy-absoluty („tylko”, „wystarczy”, „zbędny”) z góry przegrywały z antytezą, kryteria obalenia opierały się na braku efektu, a syntezy „zależy od X” nie dało się obalić.

**Metoda: silne wnioskowanie** (Platt, *Strong Inference*, Science 1964; Chamberlin, *Multiple Working Hypotheses*, 1890):
1. kilka **konkurencyjnych wyjaśnień** naraz, każde przewiduje **inny wzór wyników**;
2. **eksperyment rozstrzygający**: jeden bieg mierzy kilka osi tak, żeby różne wyjaśnienia dały różne wiersze tabeli i część z nich wypadła;
3. **recykling**: z wyniku wynika następne pytanie (zapisane z góry);
4. pytanie kontrolne przed każdym biegiem: **„jaki wynik obaliłby to, co zakładamy?”**

Kurs jest inżynierski, więc **nad tabelą wyjaśnień stoi decyzja** (co zrobimy inaczej) z minimalnym efektem, który nas obchodzi (δ). Ten sam bieg ma rozstrzygać i „dlaczego”, i „czy robić”.

## Reguła decyzji (wspólna dla wszystkich hipotez)

- **potwierdzone:** różnica ≥ δ i przedział 95% wyklucza 0;
- **równoważne:** cały przedział w ±δ (dopiero to znaczy „brak efektu”);
- **obalone:** różnica ≤ −δ i przedział wyklucza 0;
- **nierozstrzygnięte:** wszystko inne → więcej ziaren albo pozycji, a nie interpretacja.

**Szum [SZAC.]:** dla trafności p ≈ 0,5 błąd standardowy ramienia to √(p(1−p)/n), ok. 1,6 pp przy n = 1 000; różnica dwóch niezależnych ramion ~2,2 pp. Żeby przedział zmieścił się w ±2 pp, potrzeba ~5 000 pozycji, a przy ocenie **parowanej** na tych samych pytaniach (McNemar) zwykle 2 000–3 000 (przy 20–30% par niezgodnych). Rozrzut między ziarnami treningu mierzymy osobno (≥ 3 ziarna). **Statystyka to podłoga, nie metoda:** najlepsze eksperymenty dają wyniki tak duże, że statystyka ledwo ma znaczenie (np. tokeny czatu w Olmo 3 zmieniły GSM8K z 49 na 0).

| # | Decyzja | Pytanie | Lekcja | Status |
|---|---|---|---|---|
| H1 | w co inwestować w SFT: treść czy format | skąd bierze się zysk z krótkiego SFT? | MP01, MP03 | nietestowana |
| H2 | nowe dane na końcu treningu czy samo wygaszanie lr | skąd bierze się zysk z wygaszania z lepszymi danymi? | MP02 | nietestowana (MP02-E1 ma 2 z 3 gałęzi) |
| H3 | czy po DPO wydać GPU na GRPO | skąd bierze się zysk z GRPO? | MP04, MP05 | nietestowana |
| H4 | destylacja czy RL dla 1–2B | czym różnią się zyski z destylacji i z RL? | MP05 | nietestowana |

---

## H1: skąd bierze się zysk z krótkiego SFT?

**Decyzja:** czy w SFT inwestować w treść (fakty, zadania), czy wystarczy krótki SFT ustawiający format, a wiedzę dokładać wcześniej. δ = 2 pp.

**Eksperyment:** checkpoint Slayer/SlayLiq; SFT na pytaniach z odpowiedzią literą A/B/C/D, 4 gałęzie (0 / 1 / 3 / 10 mln tokenów), 3 ziarna; MMLU-PL + Belebele-PL ≥ 3 000 pozycji, ocena parowana względem gałęzi 0. Pozycje dzielimy na dwie części: **fakty obecne w danych SFT** (dopasowanie 13-gramów do treści pytania i odpowiedzi) i **fakty nieobecne**.

| wyjaśnienie | trafność „po literze” | trafność „po całej odpowiedzi” (cloze) | ocena odporna na format* | fakty obecne vs nieobecne w SFT |
|---|---|---|---|---|
| **a. tylko format** | ↑ | bez zmian | bez zmian | bez różnicy |
| **b. wydobycie wiedzy, którą model już miał** | ↑ | ↑ | ↑ | bez różnicy |
| **c. nowa wiedza z danych SFT** | ↑ | ↑ | ↑ | **zysk tylko na obecnych** |
| **d. przeciek odpowiedzi** (model zapamiętał konkretne pytania) | ↑ na obecnych | ↑ na obecnych | ↑ na obecnych | zysk tylko na obecnych i **znika po przeformułowaniu pytania** |

\*Ocena odporna na format: odpowiedź wyciągana łagodnie albo sprawdzana przez model-sędziego, a normalizacja log-prawdopodobieństwa cloze ustalona przed biegiem (dwie wersje: suma i średnia na token). **(c) od (d) odróżnia wersja przeformułowana** pytań z części „obecne”: nowa wiedza przetrwa zmianę sformułowania, zapamiętane pytanie nie.

**Co mówią źródła (kierunek, nie rozstrzygnięcie):** LIMA (abstrakt): 1 000 przykładów wystarcza na format przy 65B, czyli kierunek (a). Mid-training OLMo 2 1B (Tabela 9) to nadal pretrening z punktu widzenia sygnału, więc nie rozstrzyga pytania o krótki SFT. Wzrost GSM8K po SFT → DPO → RLVR (OLMo 2, Tabela 16) jest zgodny zarówno z (a), jak i (b), bo zależy od wyciągnięcia odpowiedzi.

**Recykling:** (a) → krótki SFT na format, treść dajemy w mid-trainingu; następne pytanie: ile tokenów formatu wystarcza (1 vs 3 mln). (b) → SFT warto wydłużyć do nasycenia; następne pytanie: czy (b) rośnie z rozmiarem modelu. (c) → inwestujemy w treść SFT; następne: czy wiedza przetrwa DPO. (d) → poprawiamy dekontaminację i powtarzamy.

---

## H2: skąd bierze się zysk z wygaszania z lepszymi danymi?

**Decyzja:** czy na końcu treningu wydawać budżet na przygotowanie nowych danych, czy wystarczy wygasić lr na dotychczasowej mieszance. δ = 0,010 BPB dla miar ogólnych, 2 pp dla zadań.

**Eksperyment:** od tego samego checkpointu SlayLiq, 2 000 kroków, 2–3 ziarna: **A** stały lr, stara mieszanka; **B** lr → 0, stara mieszanka; **C** lr → 0, mieszanka z nowymi danymi (matematyka, kod). Miary: BPB EN/PL; zadania matematyczne w **dwóch stylach zapisu** (ten sam problem w stylu danych C i w innym stylu); **zadania o treści dopasowanej** do danych C, ale niewidziane.

| wyjaśnienie zysku C nad B | zadania w stylu danych C | te same zadania w innym stylu | zadania o dopasowanej treści, niewidziane | BPB ogólne |
|---|---|---|---|---|
| **a. nowa wiedza / umiejętność** | ↑ | ↑ | ↑ | bez zmian lub ↑ |
| **b. styl i format zapisu matematyki** | ↑ | **bez zmian** | słabo ↑ | bez zmian |
| **c. większa waga treści już widzianej** | ↑ | ↑ | **bez zmian** | bez zmian |
| **d. samo wygaszanie (C ≈ B)** | C − B ≈ 0 | ≈ 0 | ≈ 0 | B − A > 0 |

**Uwaga:** obecna karta MP02-E1 ma tylko gałęzie A i B. Bez C eksperyment nie rozstrzyga H2: spadek straty przy wygaszaniu jest znany z góry, więc samo A vs B nie wyklucza żadnego wyjaśnienia.

**Co mówią źródła:** OLMo 2 (Tabela 11): sam anneal podnosi OLMES 69,6 → 74,0, ale GSM* spada 28,5 → 27,0, a z danymi matematycznymi rośnie do 52,0; microanneale (Tabela 12) i Midtraining Bridges (§4): mały udział dobrych danych wystarcza. Jedna konfiguracja i jeden bieg na wariant.

**Recykling:** (a) → inwestujemy w dane końcowe; następne: jaki minimalny udział wystarcza (microanneal). (b) → zamiast nowych danych tańsza normalizacja formatu w SFT. (c) → powtórzenie najlepszych starych danych zamiast nowych. (d) → wystarczy harmonogram WSD.

---

## H3: skąd bierze się zysk z GRPO po DPO?

**Decyzja:** czy w wydaniu instruct wydawać GPU na GRPO po DPO. δ = 2 pkt na niewidzianych zadaniach sprawdzalnych.

**Eksperyment:** ten sam checkpoint po DPO; A = DPO, B = DPO + GRPO; 3 ziarna; niewidziany zestaw zadań sprawdzalnych n ≥ 2 000, ocena parowana. W jednym biegu cztery miary:

| wyjaśnienie zysku GRPO | pass@1 | pass@k (duże k) | ocena odporna na format | część niewidziana vs pula treningowa |
|---|---|---|---|---|
| **a. poprawa formatu** (łatwiej wyciągnąć odpowiedź) | ↑ | bez zmian | **zysk znika** | podobnie |
| **b. wyostrzenie** (wybiera odpowiedzi, które model już umiał znaleźć) | ↑ | bez zmian | zysk zostaje | podobnie |
| **c. nowa umiejętność** | ↑ | **↑** | zysk zostaje | podobnie |
| **d. przeuczenie / obejście nagrody** | ↑ tylko na puli treningowej | bez zmian | — | **zysk tylko na puli treningowej** |

**Co mówią źródła:** RLVR po DPO na 8B: GSM8K 84,3 → 87,6 (Tülu 3, Tabela 23); Olmo 3 7B: 74,1 vs 72,7 bez RL (Tabela 22). Różnice 1,5–3 pkt na zestawach kilkuset pytań są blisko szumu, a modele są 4–8× większe od naszego.

**Decyzja z tego samego biegu:** B − A > 2 pkt przy przedziale wykluczającym 0 i wyjaśnieniu (b) lub (c) → robimy GRPO. Wygrywa (a) → poprawiamy format w SFT, GRPO zbędne. Wygrywa (d) → GRPO wymaga lepszej nagrody albo większej puli. Przedział w ±2 pkt → równoważne, pomijamy.

**Recykling:** (b) → sprawdzamy, czy destylacja podnosi pass@k tam, gdzie RL nie (to H4 i prognoza z Qwen3); (c) → ile kroków GRPO do nasycenia; (a) → wracamy do SFT.

---

## H4: czym różnią się zyski z destylacji i z RL przy 1–2B?

**Decyzja:** przy ograniczonym budżecie uczyć model 1–2B na odpowiedziach nauczyciela czy GRPO na tych samych zadaniach. δ = 2 pkt. Budżet GPU liczony łącznie z generowaniem odpowiedzi nauczyciela.

**Eksperyment:** te same zadania i ten sam budżet; A = SFT na odpowiedziach nauczyciela, B = GRPO; 3 ziarna; niewidziany zestaw n ≥ 2 000, ocena parowana; te same cztery miary co w H3.

| wyjaśnienie różnicy | pass@1 | pass@k | ocena odporna na format | niewidziane |
|---|---|---|---|---|
| **a. destylacja przenosi umiejętność, RL tylko wyostrza** | A ≈ B | **A > B** | zysk zostaje | A > B |
| **b. destylacja kopiuje format nauczyciela** | A > B | A ≈ B | **przewaga A znika** | A ≈ B |
| **c. różnica w ilości danych, nie w metodzie** | zależy od budżetu | — | — | znika przy wyrównaniu liczby przykładów |
| **d. brak różnicy przy tej skali** | A ≈ B (±2) | A ≈ B | — | A ≈ B → decyduje koszt |

**Co mówią źródła:** Qwen3 (Tabela 21), 8B: destylacja on-policy AIME’24 74,4 vs 67,6 po RL przy 1 800 vs 17 920 GPU-h (jeden rozmiar, matematyka i kod, nauczyciel z tej samej rodziny). OLMo 2 1B zyskał na RLVR 40,6 → 42,7 (Tabela 16): jeden bieg i średnia z mieszanego zestawu, więc nie mówi nic o destylacji vs RL. Dla polskiego nie znamy porównania przy 1–2B.

**Recykling:** (a) → destylacja jako domyślna ścieżka, RL tylko tam, gdzie brak nauczyciela; (b) → destylacja z normalizacją formatu i ponowny test; (d) → wybieramy tańszą metodę.

---

## Zasady metody (nie hipotezy)

1. **Wybór i raport na rozłącznych danych.** Wybór wariantu na tym samym zestawie, na którym raportujemy, zawyża wynik (klątwa zwycięzcy, fakt statystyczny, nie teza do testowania). Praktyka: Tülu 3 dzieli ewaluację na development i unseen (§7.4); OLMo 2 decyduje na 200 z 1 319 pytań GSM8K, a raportuje na pozostałych 1 119 (§4.4.2).
2. **Krótki eksperyment może dać odwrotny wniosek niż długi.** Krzywe dwóch lr w OLMo 2 przecinają się po ponad 200 mld tokenów (§4.1). Wnioski opisujemy jako ważne dla danej skali.
3. **Brak istotnej różnicy to nie „brak efektu”.** „Brak efektu” tylko przy przedziale w ±δ (równoważność).
4. **Reguła przed biegiem, skrypt po biegu.** Progi, δ, n, miary i tabela wyjaśnień są zapisane przed pierwszą liczbą; werdykt liczy skrypt.
5. **Zakres wniosku:** wykluczenie obowiązuje dla tego modelu, tej skali i tych danych.
