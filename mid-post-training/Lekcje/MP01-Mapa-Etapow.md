---
type: nauka-lekcja
id: MP01
title: "Mapa etapów po pretreningu: co zmienia który etap i czym to zmierzyć"
status: do-przerobienia
author: Arkadiusz Słota
date: 2026-12-06
tags: [nauka, mid-training, sft, dpo, rl, mapa]
format: "fundamenty; przypadek z dowodem -> test, który go łapie -> reguła; hipoteza i konkurencyjne wyjaśnienia; mini-sprawdzenie; zadanie praktyczne; klucz"
zrodlo: "Zrodla.md: OLMo 2 (Tabele 9, 16), Tülu 3 (§2.3), LIMA (abstrakt), Qwen3 (§4, Tabela 21)"
---

# MP01 — Mapa etapów po pretreningu

Pierwsza lekcja: jakie etapy przechodzi model między pretreningiem a wersją instruct, po co jest każdy z nich i jaką liczbą sprawdzić, czy zadziałał. Szczegóły etapów są w MP02 (mid-training), MP03 (SFT), MP04 (preferencje), MP05 (RL), MP06 (ewaluacja i łączenie). Lekcja nie uczy architektury ani pretreningu.

## 📖 Fundament 1 — etapy różnią się rodzajem sygnału, nie tylko kolejnością

Publiczne przepisy (OLMo 2 + Tülu 3, Olmo 3, SmolLM3, Qwen3) mają ten sam szkielet:

| Etap | Sygnał | Skala danych (przykład) | Co zmienia |
|---|---|---|---|
| Mid-training | następny token na lepszej mieszance, lr schodzi do zera | 50–300 mld tok. (OLMo 2), 100 mld (Olmo 3) | wyniki bazowe, zwłaszcza matematyka i kod |
| SFT | następny token tylko w odpowiedziach asystenta | 939 344 prompty (Tülu 3) | format rozmowy, wykonywanie poleceń |
| Preferencje (DPO) | która z dwóch odpowiedzi lepsza | 354 192 pary (Tülu 3) | jakość i styl odpowiedzi |
| RL z weryfikowalną nagrodą | nagroda z automatycznego sprawdzenia | 29 946 promptów (Tülu 3 RLVR) | poprawność tam, gdzie da się ją sprawdzić |

Źródła liczb: `Zrodla.md` (Tülu 3 Tabele 7, 15, 22; OLMo 2 Tabela 13; Olmo 3 Tabela 5).

## 📖 Fundament 2 — każdy etap ma własną miarę i własne ryzyko

- Mid-training mierzysz evalami bazowymi (BPB, HellaSwag, ARC, GSM8K) przed i po. Ryzyko: mylisz efekt wygaszania lr z efektem danych (MP02).
- SFT mierzysz zadaniami instrukcyjnymi i sprawdzasz, czy evale bazowe nie spadły. Ryzyko: kontaminacja i szablon czatu (MP03).
- DPO mierzysz porównaniem odpowiedzi; ryzyko: model uczy się dłuższych odpowiedzi zamiast lepszych (MP04).
- RL mierzysz trafnością na niewidzianych zadaniach, nie nagrodą treningową; ryzyko: obejście nagrody (MP05).

## 📖 Fundament 3 — wkład etapów da się zmierzyć, także dla 1B

OLMo 2 podaje wyniki po każdym etapie także dla modelu 1B (Tabele 9 i 16):

| OLMo 2 1B | Średnia |
|---|---:|
| po pretreningu (4T tok.) | 31,9 |
| + mid-training (50 mld tok.) | 43,7 |
| SFT | 36,9 |
| + DPO | 40,6 |
| + RLVR | 42,7 |

Uwaga: tabele 9 i 16 mierzą **różne zestawy evali** (bazowe vs instrukcyjne), więc 43,7 i 36,9 nie są porównywalne ze sobą. Porównujesz tylko kolejne wiersze w tej samej tabeli.

## 🎣 Przypadek 1 — „mid-training to drobna poprawka”

Intuicja: główny pretrening (4 biliony tokenów) robi wszystko, krótki etap na końcu niewiele zmienia. Dane OLMo 2 1B mówią co innego: 50 mld tokenów mid-trainingu (ok. 1,25% budżetu) podnosi GSM8K z 3,3 do 43,8, a MMLU z 26,9 do 44,3 (Tabela 9, sprawdzone w tekście źródłowym). Test, który to łapie: ewaluacja tego samego zestawu na checkpoincie przed i po etapie.

Reguła: oceniasz etap po zmianie liczb na tym samym zestawie evali, a nie po udziale w budżecie tokenów.

## 🎣 Przypadek 2 — porównanie liczb z różnych tabel

Pokusa: „po mid-trainingu było 43,7, po SFT 36,9, więc SFT pogorszył model”. Błąd: Tabela 9 to evale bazowe, Tabela 16 to evale instrukcyjne. Test, który to łapie: przy każdej liczbie zapisujesz zestaw evali i oś (MP06).

Reguła: dwie liczby porównujesz tylko wtedy, gdy pochodzą z tego samego zestawu evali i tej samej procedury.

## 🔁 Hipoteza na ławie — Twój ruch

> **Hipoteza:** „Wiedzę model zdobywa wyłącznie w pretreningu; wszystko po nim uczy tylko formy odpowiedzi.”

✍️ Sformułuj co najmniej dwa konkurencyjne wyjaśnienia z własnymi prognozami (co by je obaliło?). Podpowiedź: spójrz na skalę danych mid-trainingu i na to, co się dzieje z GSM8K. Potem porównaj z hipotezą H1 w [Hipotezy.md](../Hipotezy.md). (Potem 🔑.)

## ✅ Mini-sprawdzenie (własnymi słowami, potem 🔑)

1. Który etap ma największy wpływ na GSM8K dla OLMo 2 1B według Tabeli 9 i o ile punktów?
2. Dlaczego nie wolno porównać średniej 43,7 (Tabela 9) z 36,9 (Tabela 16)?
3. Jakim sygnałem różni się SFT od DPO?
4. Po czym poznasz, że RL nauczył model czegoś, a nie tylko podniósł nagrodę treningową?

## 🧪 Zadanie praktyczne — wykonujesz SAM

Cel: mapa etapów dla naszego modelu (Slayer1B albo SlayLiq 1.7B).

- [ ] **T1.** Dla każdego z czterech etapów zapisz: cel, rodzaj danych, jedną miarę główną i jedną miarę kontrolną (co nie może spaść).
- [ ] **T2.** Dla mid-trainingu zaproponuj gałąź kontrolną, która oddzieli efekt lr od efektu danych (porównaj z kartą MP02-E1).
- [ ] **T3.** Wskaż, które nasze evale z Tracka (`eval/bpb_*`, `hellaswag_*`, `arc_c_acc`…) są bazowe, a których brakuje do oceny wersji instruct.
- [ ] **T4 (test negatywny).** Weź dwie liczby z różnych zestawów evali i zapisz, dlaczego ich porównanie jest błędne.

**✅ Zaliczone, gdy:** mapa ma cztery etapy z miarą główną i kontrolną, gałąź kontrolna mid-trainingu zmienia tylko jedną rzecz naraz, a lista braków w evalach instruct ma co najmniej dwa punkty.

## 🔑 Klucz (dla nauczyciela, nie ujawniaj przed odpowiedzią)

- Konkurencyjne wyjaśnienia: mid-training 50 mld tok. podnosi GSM8K 3,3 → 43,8 i MMLU 26,9 → 44,3 (OLMo 2 1B, Tabela 9); RLVR podnosi wyniki matematyczne (Tülu 3, Tabela 23); zysk po krótkim SFT może być formatem, wydobyciem wiedzy, nową wiedzą albo przeciekiem. Co rozstrzyga: krótki SFT A/B/C/D (0/1/3/10 mln tok.) z pomiarem „po literze”, cloze, oceną odporną na format i podziałem na fakty obecne/nieobecne w SFT (H1).
- Mini 1: mid-training, +40,5 pkt GSM8K. Mini 2: różne zestawy evali (bazowe vs instrukcyjne). Mini 3: SFT uczy przewidywać odpowiedź wzorcową; DPO uczy, która z dwóch odpowiedzi jest lepsza. Mini 4: trafność na niewidzianej części zadań rośnie ponad szum, nie tylko nagroda treningowa.
- T2: dwie gałęzie od tego samego checkpointu, te same dane, różny tylko harmonogram lr (albo: ten sam harmonogram, różne dane).
- T3: brakuje m.in. evali wykonywania poleceń (IFEval-podobnych po polsku), oceny rozmowy i zadań z automatycznym sprawdzeniem po polsku.
