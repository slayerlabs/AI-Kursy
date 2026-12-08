---
type: nauka-lekcja
id: MP03
title: "SFT: szablon rozmowy, strata tylko na odpowiedziach, mieszanka i dekontaminacja"
status: do-przerobienia
author: Arkadiusz Słota
date: 2026-12-06
tags: [nauka, sft, instrukcje, dekontaminacja, mieszanka]
format: "fundamenty; przypadek z dowodem -> test, który go łapie -> reguła; hipoteza i konkurencyjne wyjaśnienia; mini-sprawdzenie; zadanie praktyczne; klucz"
zrodlo: "Zrodla.md: Tülu 3 (§3.2, §4.1–4.3, Tabele 7, 10, 11, 14), Olmo 3 (§4.2, Tabela 47), SmolLM3 (Supervised Finetuning), LIMA (abstrakt), OLMo 2 (§5)"
---

# MP03 — SFT

Trzecia lekcja: dostrajanie na parach polecenie–odpowiedź. Przed nią mid-training (MP02), po niej preferencje (MP04). Lekcja nie obejmuje destylacji on-policy (MP05).

## 📖 Fundament 1 — SFT uczy przewidywać odpowiedź wzorcową, więc liczy się, na czym liczysz stratę

W SFT model przewiduje tokeny odpowiedzi asystenta. SmolLM3 maskuje stratę na turach użytkownika i wynikach narzędzi (pełny tekst bloga). Tülu 3 opisuje też sposób agregacji: zamiast średniej po tokenach używa **sumy**, bo przy paddingu, akumulacji gradientu i treningu rozproszonym średnia zmienia wagi przykładów; najlepiej wypadła strata sumowana z LR 5e-6 (§4.3.2). Dokładnego miejsca maskowania promptów w Tülu 3 artykuł nie podaje (Zrodla.md, Luki).

## 📖 Fundament 2 — mieszanka decyduje o tym, co model umie po SFT

Tülu 3 używa 939 344 promptów z kilkunastu źródeł (Tabela 7). Ablacje na 8B (Tabela 10):

| Usunięty składnik | Co spada |
|---|---|
| WildChat | średnia 60,1 → 58,9, AlpacaEval 12,4 → 7,5 |
| dane bezpieczeństwa | Safety 93,1 → 74,7, reszta prawie bez zmian |
| Persona (polecenia z ograniczeniami) | IFEval 72,8 → 53,6 |

Każdy składnik odpowiada za konkretną umiejętność, a jego brak widać na konkretnym evalu. Po drugiej stronie skali stoi LIMA: 1 000 dobrych przykładów wystarcza, żeby nauczyć formatu (abstrakt).

## 📖 Fundament 3 — hiperparametry SFT są małe i krótkie

Tülu 3 (8B): LR 5×10⁻⁶, liniowy harmonogram, batch 128, długość 4 096, 2 epoki; dłużej niż 2 epoki nie pomagało (Tabela 11, §4.3.2). OLMo 2 potrzebował „significantly higher learning rates” niż przepis Llama 3.1 (§5). Olmo 3 Think SFT: 2 epoki „to avoid overfitting”, LR 5,0×10⁻⁵, 45,4 mld tokenów, a finałowy checkpoint to liniowe scalenie dwóch biegów z różnymi LR (§4.2, Tabela 47). LR trzeba dobrać przeglądem dla własnego modelu, nie przepisać.

## 🎣 Przypadek 1 — wynik zależy od ziarna bardziej, niż się wydaje

Tülu 3, 8B: ten sam przepis z różnymi ziarnami daje średnią 59,8–60,1, a najlepszy „soup” 60,2 nie zawsze bije najlepszy pojedynczy bieg (Tabela 14). Różnica rzędu 0,3 pkt mieści się więc w rozrzucie ziaren. Test, który to łapie: co najmniej dwa ziarna dla wariantu, który ma wygrać.

Reguła: różnicę między wariantami SFT porównujesz z rozrzutem ziaren, nie z zerem.

## 🎣 Przypadek 2 — zbiór instrukcji zawiera pytania z benchmarku

Tülu 3 dekontaminuje dopasowaniem 8-gramów na promptach. Instancja testowa jest skażona, gdy ponad 50% jej tokenów ma dopasowanie; zbiór treningowy uznają za skażony, gdy pokrywa ponad 2% instancji dowolnej ewaluacji. Z NuminaMath-TIR usunięto 11,3% przykładów (§3.2, Tabela 8). Test: dekontaminacja przed treningiem, z zapisem, ile usunięto z którego zbioru.

Reguła: każdy zbiór SFT przechodzi dekontaminację względem wszystkich evali, a liczba usuniętych przykładów trafia do karty.

## 🎣 Przypadek 3 — format A/B/C/D jako domieszka w pretreningu to nie to samo co SFT (nasz pomiar)

Slayer1B 1.10, część 1, dostał w mieszance m.in. CosmosQA, CommonsenseQA i QASC z odpowiedzią literą („Answer: X”, po angielsku): ok. 5 mln unikalnych tokenów, pokazanych ok. 4 razy (szacunek zespołu). Karta modelu `SlayerLab/Slayer1B-1.10` podaje (1.09 → po części 1 → po części 2 bez tych danych):

| Eval | n | 1.09 | po części 1 | po części 2 |
|---|---:|---:|---:|---:|
| MMLU-PL (litera odpowiedzi) | 14 042 | 25,00 | 26,99 | 25,25 |
| Belebele-PL (litera, permutowane) | 900 | 24,78 | 26,81 | 24,78 |

Domieszka podniosła trafność „po literze” o ok. 2 pkt, ale po części 2 wynik wrócił do poziomu losowego (25%). W paczkach c01–c16 korpusu SlayLiq takich bloków jest ok. 5 mln tokenów na 85,6 mld (0,006%), po polsku ok. 0,5 mln (szacunek zespołu z próbki). Test, który to łapie: trafność po literze na kolejnych checkpointach, nie tylko na jednym. Kontrast z literaturą: krótkie dostrajanie na 32 tys. pytań z literami (SciQ, SWAG) uczy pośrednie checkpointy OLMo-1B podawać literę, a wynik rośnie od 10 do 50 tys. przykładów bez wypłaszczenia („Fine-Tune on the Format First”, GEM 2025, https://aclanthology.org/2025.gem-1.46.pdf; przeczytane: abstrakt, §5 i §6.3).

Reguła: umiejętność formatu sprawdzasz po kolejnym etapie treningu; chwilowy wzrost po domieszce nie jest nauczoną umiejętnością.

## 🔁 Hipoteza na ławie — Twój ruch

> **Hipoteza:** „Do SFT im więcej danych, tym lepiej, więc wrzucamy wszystko, co mamy.”

✍️ Sformułuj co najmniej dwa konkurencyjne wyjaśnienia z własnymi prognozami (co by je obaliło?). Podpowiedź: spójrz na LIMA, na dekontaminację i na to, co robi pojedynczy składnik mieszanki w Tabeli 10. Potem porównaj z hipotezą H1 w [Hipotezy.md](../Hipotezy.md). (Potem 🔑.)

## ✅ Mini-sprawdzenie (własnymi słowami, potem 🔑)

1. Dlaczego Tülu 3 używa sumy straty zamiast średniej?
2. Który składnik mieszanki Tülu 3 odpowiada za IFEval i o ile spada wynik bez niego?
3. Jakie progi definiują skażenie w dekontaminacji Tülu 3?
4. Dlaczego różnica 0,3 pkt między dwoma przepisami SFT może nic nie znaczyć?

## 🧪 Zadanie praktyczne — wykonujesz SAM

Cel: projekt małego SFT dla naszego modelu, z kontrolą formy i kontaminacji.

- [ ] **T1.** Wybierz cel SFT (np. odpowiadanie literą A/B/C/D, hipoteza H1 w [Hipotezy.md](../Hipotezy.md)) i zapisz miarę główną oraz kontrolną.
- [ ] **T2.** Zaprojektuj trzy warianty danych (1 / 3 / 10 mln tokenów) i opisz, jak sprawdzisz kontaminację względem MMLU-PL i Belebele-PL.
- [ ] **T3.** Zapisz, na których tokenach liczysz stratę i jak to sprawdzisz w kodzie (np. maska w jednym przykładzie wypisana obok tekstu).
- [ ] **T4.** Zapisz prognozę wyniku przed biegiem (trafność po literze i cloze).
- [ ] **T5 (test negatywny).** Pokaż przykład, w którym strata liczona też na prompcie uczy model powtarzać pytanie.

**✅ Zaliczone, gdy:** warianty różnią się tylko liczbą tokenów, maska jest sprawdzona na wypisanym przykładzie, a prognoza ma datę sprzed wyniku.

## 🔑 Klucz (dla nauczyciela)

- Konkurencyjne wyjaśnienia: LIMA (1 000 przykładów uczy formatu), kontaminacja rośnie z każdym nieprzefiltrowanym zbiorem (NuminaMath-TIR −11,3%), składniki mają konkretne skutki (Tabela 10), więcej danych pogarsza TruthfulQA (Tülu 3, §4.2); zysk z większej ilości danych może być nową wiedzą, samym formatem albo przeciekiem odpowiedzi. Co rozstrzyga: gałęzie SFT 0/1/3/10 mln tok. z oceną odporną na format, podziałem na fakty obecne/nieobecne w danych i wersją przeformułowaną pytań (H1).
- Mini 1: średnia po tokenach zmienia wagi przykładów przy paddingu, akumulacji i treningu rozproszonym. Mini 2: Persona IF, 72,8 → 53,6. Mini 3: >50% tokenów instancji testowej z dopasowaniem 8-gramowym; zbiór skażony przy >2% instancji evalu. Mini 4: rozrzut ziaren 59,8–60,1.
