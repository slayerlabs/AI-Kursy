---
type: nauka-lekcja
id: MP06
title: "Ewaluacja post-treningu i łączenie modeli: dev vs niewidziane, dekontaminacja, model soup"
status: do-przerobienia
author: Arkadiusz Słota
date: 2026-12-06
tags: [nauka, ewaluacja, dekontaminacja, souping, merging]
format: "fundamenty; przypadek z dowodem -> test, który go łapie -> reguła; hipoteza i konkurencyjne wyjaśnienia; mini-sprawdzenie; zadanie praktyczne; klucz"
zrodlo: "Zrodla.md: Tülu 3 (§2.2, §7.4, Tabela 14), OLMo 2 (§4.1, §4.4.2, §4.5, Tabela 14), Olmo 3 (§3.5.3–3.5.4), SmolLM3 (Model Merging)"
---

# MP06 — Ewaluacja i łączenie modeli

Ostatnia lekcja: jak mierzyć, żeby wynik nie był zawyżony przez samo wybieranie, i kiedy pomaga uśrednianie wag. Przed nią RL (MP05).

## 📖 Fundament 1 — część do decyzji i część niewidziana

Tülu 3 dzieli ewaluację na development (do decyzji) i unseen (np. MMLU → MMLU-Pro/GPQA, MATH → Deepmind Mathematics, IFEval → IFEval-OOD); wyników unseen nie oglądano podczas rozwoju (§2.2). OLMo 2 decyzje o mieszance mid-trainingu podejmuje na 200 z 1 319 przykładów GSM8K, a wynik raportuje na pozostałych 1 119 (§4.4.2).

## 📖 Fundament 2 — dekontaminacja przed treningiem, zwłaszcza na końcu treningu

Tülu 3: 8-gramy na promptach, progi >50% tokenów instancji i >2% instancji evalu (§3.2). Olmo 3 skupia dekontaminację na mid-trainingu, bo zapamiętywanie jest najsilniejsze pod koniec treningu; dla DROP usunięto ponad 60 000 przykładów treningowych (§3.5.3).

## 📖 Fundament 3 — łączenie wag: kiedy pomaga

- OLMo 2: uśrednienie trzech anneali z różną kolejnością danych zawsze dorównuje najlepszemu pojedynczemu biegowi albo go przebija; np. GSM* 73,0 → 77,0 (§4.5, Tabela 14).
- Olmo 3: dla 32B scalenie dwóch biegów mid-trainingu daje ok. +1 pkt; dla 7B nie dało zysku (§3.5.4).
- Tülu 3: soup SFT 60,2 nie zawsze bije najlepszy pojedynczy bieg (Tabela 14).
- SmolLM3: soup checkpointów po APO połączony liniowo z checkpointem mid-trainingu (0,9 / 0,1) odzyskał wynik długiego kontekstu (RULER do 128k) (pełny tekst bloga).

## 🎣 Przypadek 1 — przeuczenie do evalu deweloperskiego

Tülu 3 wykrył dużą lukę między IFEval a IFEval-OOD (model przeuczony do IFEval) i lekkie przeuczenie do formatowania LaTeX w MATH (§7.4). Bez części niewidzianej obie rzeczy wyglądałyby jak postęp. Test: para dev / niewidziane dla każdej umiejętności.

Reguła: wynik raportujesz na części niewidzianej, czytanej raz na końcu.

## 🎣 Przypadek 2 — wniosek z krótkiego biegu odwraca się w długim

OLMo 2: krzywe dwóch szczytowych lr przecinają się dopiero po ponad 200 mld tokenów (§4.1). Krótki eksperyment wskazałby zwycięzcę, który później przegrywa. Test: przy każdym wniosku zapisujesz długość biegu, którego dotyczy.

Reguła: wniosek z krótkiego biegu opisujesz jako dotyczący krótkiego biegu.

## 🎣 Przypadek 3 — „mój model jest lepszy” o 1 punkt

U nas: SlayLiq przy kroku 98 000 ma HellaSwag 0,500, Slayer1B 1.12 ma 0,490 na tym samym panelu. Przy n = 10 042 błąd różnicy dwóch niezależnych wyników to ok. 0,7 pp, więc +1,0 pp to ok. 1,4 σ. Bez testu parowanego na tych samych pytaniach uczciwiej mówić „dogonił” niż „przegonił” (dyskusja zespołu, 6.12.2026).

Reguła: przy różnicy blisko szumu podajesz błąd albo test parowany, zanim powiesz „lepszy”.

## 🎣 Przypadek 4 — test, który zmienił dwie rzeczy naraz (nasz, 6.12.2026)

Pytanie: czy 8 sekwencji naraz na GPU (8×1) przyspiesza trening SlayLiq względem 1×8? Wariant bez limitu mocy nie dał się zmierzyć, bo maszyny ginęły przez wywłaszczenia. Zmierzono więc 8×1 z limitem 600 W na GPU. Wyszło 192 tys. tok/s wobec 221 tys. przy 1×8 bez limitu (~765 W). Pierwszy wniosek „8×1 nie przyspiesza” był za mocny. Na wat 8×1 robiło o ~19% więcej (344 wobec 289 tok/s/W), tylko miało ~200 W mniej. Test rozróżniał jedynie „8×1 przy 600 W vs 1×8 przy 765 W”. Do tego hipoteza „maszyna ginie przez skok mocy przy 8×1” upadła dopiero, gdy w burzy wywłaszczeń zginęło też okno na 1×8. Test, który to łapie: tabela „co się różni między ramionami” wypisana przed biegiem.

Reguła: wniosek dotyczy dokładnie tej różnicy, którą test wprowadził. Druga zmiana w tym samym ramieniu oznacza wniosek o parze zmian albo osobne ramię kontrolne.

Dopisek (7.12.2026): nad ranem okazało się, że na koncie chmury kończyły się środki. Komunikat „vm preemption” był ten sam dla wywłaszczenia i dla zatrzymania z braku salda, więc część „burzy wywłaszczeń” mogła mieć tę drugą przyczynę. Ta sama lekcja na innym poziomie: jeden komunikat w logu może mieć dwie przyczyny, a rozróżnia je dopiero osobny pomiar (tu: saldo konta).

## 🎣 Przypadek 5 — lepsza tabela to nie lepszy model (nasz tokenizer)

Slayer v8 koduje polski o 2–3% oszczędniej niż v7, a angielski o 11% (bajty na token). Kusi, żeby napisać „lepszy tokenizer = lepszy model”. Własny rekord „Paper 0” (10 modeli TokSuite, te same dane) nie znalazł związku średniej surprisal, czyli przybliżenia kompresji, z trafnością (ρ = +0,16). Goldman i in. (ACL Findings 2024) związek znajdują, Schmidt i in. (EMNLP 2024) nie. Test rozstrzygający: dwa identyczne małe modele, v7 vs v8, ten sam tekst w bajtach, porównane w **bitach na bajt** (miara niezależna od tokenizera).

Reguła: miara pośrednia (kompresja) to bramka wstępna. Twierdzenie o jakości modelu wymaga miary na modelu.

## 🔁 Hipoteza na ławie — Twój ruch

> **Hipoteza:** „Uśrednianie wag zawsze poprawia model.”

✍️ Sformułuj co najmniej dwa konkurencyjne wyjaśnienia z własnymi prognozami (co by je obaliło?). Podpowiedź: porównaj OLMo 2 (anneale), Olmo 3 (7B vs 32B) i Tülu 3 (SFT). Reguły oceny: „Zasady metody” w [Hipotezy.md](../Hipotezy.md). (Potem 🔑.)

## ✅ Mini-sprawdzenie (własnymi słowami, potem 🔑)

1. Ile przykładów GSM8K OLMo 2 użył do decyzji, a na ilu raportował wynik?
2. Dlaczego Olmo 3 skupia dekontaminację na mid-trainingu?
3. W jakich przypadkach łączenie wag pomogło, a w jakich nie?
4. Policz błąd różnicy dwóch trafności 0,50 i 0,49 przy n = 10 042 (zakładając niezależność).

## 🧪 Zadanie praktyczne — wykonujesz SAM

Cel: plan ewaluacji dla naszej przyszłej wersji instruct.

- [ ] **T1.** Dla trzech umiejętności (np. polecenia, matematyka, wiedza po polsku) wybierz eval deweloperski i niewidziany.
- [ ] **T2.** Zaplanuj dekontaminację wszystkich zbiorów SFT/DPO względem obu części; zapisz progi.
- [ ] **T3.** Policz próg obalenia dla każdego evalu z liczby przykładów.
- [ ] **T4.** Zaplanuj test łączenia: średnia z dwóch checkpointów vs najlepszy pojedynczy, na części niewidzianej.
- [ ] **T5 (test negatywny).** Opisz, jak wyglądałby fałszywy postęp, gdyby część niewidziana trafiła do danych SFT.

**✅ Zaliczone, gdy:** każda umiejętność ma parę evali, progi są policzone z n, a test łączenia porównuje z najlepszym pojedynczym checkpointem.

## 🔑 Klucz (dla nauczyciela)

- Konkurencyjne wyjaśnienia: Olmo 3 7B (scalanie bez zysku), Tülu 3 SFT (soup nie zawsze lepszy); pomaga głównie przy biegach na tej samej mieszance z różną kolejnością danych (OLMo 2) albo przy odzyskiwaniu utraconej umiejętności (SmolLM3). Co rozstrzyga: soup vs najlepszy pojedynczy checkpoint z gałęzią kontrolną, wybór na części deweloperskiej, raport raz na niewidzianej; zysk tylko przy checkpointach z tej samej mieszanki albo tylko na utraconej umiejętności wskazuje, które wyjaśnienie zostaje.
- Mini 1: 200 do decyzji, 1 119 do raportu. Mini 2: zapamiętywanie najsilniejsze pod koniec treningu. Mini 3: pomogło: anneale OLMo 2, 32B Olmo 3, RULER w SmolLM3; nie pomogło: 7B Olmo 3, część SFT Tülu 3. Mini 4: √(0,5·0,5/10042 + 0,49·0,51/10042) ≈ 0,0071, czyli ok. 0,7 pp.
