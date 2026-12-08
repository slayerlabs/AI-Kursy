---
type: nauka-lekcja
id: MP02
title: "Mid-training: wygaszanie lr i dane wysokiej jakości, rozdzielone gałęzią kontrolną"
status: do-przerobienia
author: Arkadiusz Słota
date: 2026-12-06
tags: [nauka, mid-training, wsd, anneal, microanneal, dane]
format: "fundamenty; przypadek z dowodem -> test, który go łapie -> reguła; hipoteza i konkurencyjne wyjaśnienia; mini-sprawdzenie; zadanie praktyczne; klucz"
zrodlo: "Zrodla.md: OLMo 2 (§2.3, §4.1–4.5, Tabele 9, 11, 12, 14), Olmo 3 (§3.5, Tabele 5, 35), SmolLM3 (Training Configuration, Mid-training), Midtraining Bridges (§2, §4–6), MiniCPM (abstrakt). Karta eksperymentu MP02-E1 (wewnętrzna)."
---

# MP02 — Mid-training: wygaszanie lr i dane

Druga lekcja: co dzieje się na końcu pretreningu, kiedy schodzimy z lr do zera i podmieniamy mieszankę na lepsze dane. Przed nią była mapa etapów (MP01), po niej SFT (MP03). Lekcja nie obejmuje rozszerzania kontekstu.

## 📖 Fundament 1 — mid-training to dwa ruchy naraz: harmonogram i mieszanka

OLMo 2 dzieli trening bazy na pretrening (co najmniej 90% FLOPs) i mid-training (5–10%), w którym lr schodzi **liniowo do zera**, a mieszanka podbija najlepsze dokumenty z sieci, dane kuratorowane i syntetyczną matematykę (OLMo 2, §2.3). Olmo 3 robi to samo na 100 mld tokenów, z lr startującym od 2,074×10⁻⁴ (Tabela 35). Midtraining Bridges definiuje mid-training jako każdą fazę pośrednią, w której dane wyspecjalizowane są zmieszane z ogólnymi (§2.1).

Wniosek dla projektu: jeśli zmieniasz naraz harmonogram i dane, nie wiesz, który ruch dał zysk.

## 📖 Fundament 2 — WSD pozwala odbić gałąź z wygaszaniem w dowolnym momencie

W harmonogramie WSD (Warmup–Stable–Decay) lr jest długo stały, a wygaszanie robi się krótko na końcu (MiniCPM, abstrakt). SmolLM3: 2 000 kroków rozgrzewki, liniowe zejście do 0 w ostatnich 10% kroków (pełny tekst). Dzięki temu z dowolnego checkpointu stałego odcinka można zrobić gałąź z wygaszaniem i sprawdzić, ile da, bez trenowania od nowa. SlayLiq trenuje się na stałym lr 3e-4, więc jest w tej sytuacji.

## 📖 Fundament 3 — microanneal: tani test pojedynczego źródła danych

OLMo 2 testuje źródło danych krótkim wygaszaniem na mieszance ok. 50/50 źródło i web. 19 takich testów kosztowało razem 130 mld tokenów, mniej niż trzy pełne anneale po 50 mld (§4.4.2). Olmo 3 porównuje 5 mld kandydata + 5 mld webu z bazą 10 mld samego webu (§3.5.1). Z wyników OLMo 2 (Tabela 12):

- wystarczy niewielki udział domeny: 10/90 daje GSM* 61,0 wobec 63,5 przy 35/65;
- lekka duplikacja pomaga: 2× → 66,0;
- forma danych bywa ważniejsza niż treść: TinyGSM jako kod → 25,0, ten sam materiał przepisany stylem MIND → 65,5.

## 🎣 Przypadek 1 — samo wygaszanie poprawia średnią, ale psuje matematykę

OLMo 2, anneal 50 mld od checkpointu 4T na mieszance pretreningowej (bez nowych danych): OLMES 69,6 → 74,0, MMLU 59,8 → 61,8, ale GSM* 28,5 → 27,0. Dodanie danych matematycznych podnosi GSM* do 52,0 (Tabela 11). Test, który to łapie: osobna gałąź „wygaszanie na starych danych” obok „wygaszanie na nowych danych”, ten sam harmonogram.

Reguła: zysk z mid-trainingu przypisujesz harmonogramowi albo danym dopiero po gałęzi kontrolnej, która zmienia tylko jedną rzecz.

## 🎣 Przypadek 2 — szablon czatu w danych mid-trainingu zeruje GSM8K

Olmo 3 dodał dane instrukcyjne do mid-trainingu ze specjalnymi tokenami czatu (`<|im_start|>`, `<|im_end|>`). Model bazowy zaczął emitować te tokeny przy ewaluacji: GSM8K spadł z 49,43 do 0, CruxEval z 32,89 do 18,91. Szablon zapisany zwykłym tekstem nie powodował spadku (GSM8K 46,02). Decyzja: dane instrukcyjne w mid-trainingu łączone samymi znakami nowej linii (§3.5.4, sprawdzone w tekście źródłowym). Test, który to łapie: ewaluacja bazowa po mid-trainingu na tym samym zestawie co przed, z przejrzeniem kilku surowych generacji.

Reguła: w danych mid-trainingu nie używasz specjalnych tokenów szablonu czatu, który pojawi się dopiero w SFT.

## 🎣 Przypadek 3 — krótki test hiperparametru daje odwrotny wniosek

OLMo 2 porównał szczytowe lr 3·10⁻⁴ i 6·10⁻⁴: krzywe przecinają się dopiero „well past 200B tokens”, więc krótki eksperyment HP może prowadzić do złych wniosków (§4.1). Test: długość eksperymentu dobierasz do tego, gdzie decyzja ma obowiązywać, a wniosek z krótkiego biegu opisujesz jako dotyczący krótkiego biegu.

Reguła: wynik krótkiej gałęzi nie przenosi się automatycznie na długi trening.

## 🔁 Hipoteza na ławie — Twój ruch

> **Hipoteza:** „Na końcu pretreningu większość zysku daje samo wygaszanie lr; dane mają drugorzędne znaczenie.”

✍️ Sformułuj co najmniej dwa konkurencyjne wyjaśnienia z własnymi prognozami (co by je obaliło?). Podpowiedź: rozróżnij miary ogólne (średnia, BPB) od umiejętności specjalistycznych (GSM). Potem porównaj z hipotezą H2 w [Hipotezy.md](../Hipotezy.md) i z kartą MP02-E1. (Potem 🔑.)

## ✅ Mini-sprawdzenie (własnymi słowami, potem 🔑)

1. Ile wynosi GSM* po wygaszaniu na mieszance pretreningowej, a ile po dodaniu matematyki (OLMo 2, Tabela 11)?
2. Dlaczego microanneal ma tylko ok. połowę danych z testowanego źródła, a resztę z webu?
3. Co poszło źle w Olmo 3 z danymi instrukcyjnymi i jak to naprawiono?
4. Które dwie gałęzie trzeba porównać, żeby zmierzyć sam efekt wygaszania lr?

## 🧪 Zadanie praktyczne — wykonujesz SAM

Cel: przeczytać kartę MP02-E1 jak recenzent i przewidzieć wynik przed biegiem.

- [ ] **T1.** Przeczytaj kartę `MP02-eksperyment-karta.md`. Zapisz pytanie, dwie gałęzie, miarę główną i próg.
- [ ] **T2.** Sprawdź, skąd wziął się próg 0,010: porównaj go z rozrzutem BPB EN sąsiednich checkpointów SlayLiq w Tracku (kroki 84–98 tys.).
- [ ] **T3.** Zapisz własną prognozę (B wygrywa / remis / przegrywa) z uzasadnieniem, **zanim** pojawią się liczby. Prognozę podpisz datą z `date -u`.
- [ ] **T4.** Zaprojektuj ramię C (wygaszanie + lepsze dane) tak, żeby zmieniało tylko mieszankę względem B.
- [ ] **T5 (test negatywny).** Opisz wersję eksperymentu, w której ramiona różnią się też kolejnością wierszy, i wyjaśnij, dlaczego jej wynik byłby nie do zinterpretowania.

**✅ Zaliczone, gdy:** prognoza ma datę sprzed wyniku, ramię C różni się od B tylko danymi, a T5 wskazuje konkretny czynnik zakłócający.

## 🔑 Klucz (dla nauczyciela)

- Konkurencyjne wyjaśnienia: przypadek 1 (GSM* 28,5 → 27,0 przy samym wygaszaniu, 52,0 z matematyką), microanneale (forma danych zmienia GSM* z 25,0 na 65,5), Midtraining Bridges (zysk głównie w domenach odległych od webu); zysk może dawać samo wygaszanie, nowa wiedza, styl zapisu albo większa waga treści już widzianej. Co rozstrzyga: trzy gałęzie od tego samego checkpointu (A stały lr, B lr → 0, C lr → 0 z nowymi danymi) mierzone na zadaniach w dwóch stylach zapisu i na niewidzianych zadaniach o dopasowanej treści (H2); samo A vs B nie wyklucza żadnego wyjaśnienia.
- Mini 1: 27,0 vs 52,0. Mini 2: żeby test był krótki i nie odciągał modelu od rozkładu ogólnego; mierzy wkład źródła na tle webu. Mini 3: specjalne tokeny czatu → model emitował je w ewaluacji, GSM8K 49,43 → 0; naprawa: łączenie nowymi liniami. Mini 4: ten sam checkpoint, te same wiersze danych, stały lr vs liniowe wygaszanie (MP02-E1, A vs B).
- T2: rozrzut 0,891–0,896 (ok. 0,005) → próg dwa razy większy. T5: różna kolejność wierszy miesza efekt lr z efektem danych.
