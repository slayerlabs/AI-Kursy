---
type: nauka-lekcja
id: MP05
title: "RL z weryfikowalną nagrodą (RLVR, GRPO) i destylacja dla małych modeli"
status: do-przerobienia
author: Arkadiusz Słota
date: 2026-12-06
tags: [nauka, rl, rlvr, grpo, destylacja, nagroda]
format: "fundamenty; przypadek z dowodem -> test, który go łapie -> reguła; hipoteza i konkurencyjne wyjaśnienia; mini-sprawdzenie; zadanie praktyczne; klucz"
zrodlo: "Zrodla.md: Tülu 3 (§6, Tabele 21–23, B.4), DeepSeekMath (§4.1–4.2), Olmo 3 (§4.4–4.5, Tabela 49), OLMo 2 (Tabele 16, 18), Qwen3 (§4.2, §4.5, Tabela 21), DeepSeek-R1 (abstrakt)"
---

# MP05 — RL z weryfikowalną nagrodą i destylacja

Piąta lekcja: uczenie z własnych prób, gdy poprawność da się sprawdzić automatycznie, i alternatywa dla małych modeli. Przed nią preferencje (MP04), po niej ewaluacja i łączenie (MP06).

## 📖 Fundament 1 — RLVR: nagroda z weryfikatora zamiast modelu nagrody

Tülu 3: nagroda v(x, y) = α przy poprawnej odpowiedzi, 0 w przeciwnym razie, α = 10, algorytm PPO z karą KL. Dane: GSM8K train 7 473, MATH train 7 500, polecenia z weryfikowalnymi ograniczeniami 14 973 (§6, Tabela 22). Olmo 3 dodaje weryfikatory: matematyka (normalizacja + SymPy, 0/1), kod (testy), polecenia (1 tylko przy spełnieniu wszystkich ograniczeń), czat (sędzia LM) (§4.4.1).

## 📖 Fundament 2 — GRPO: bez modelu wartości, przewaga względem grupy

GRPO losuje grupę G odpowiedzi na to samo pytanie i jako punkt odniesienia bierze średnią nagrodę grupy, zamiast osobnego modelu wartości; przewaga = (r − średnia) / odchylenie (DeepSeekMath, §4.1). DeepSeekMath: LR 1e-6, KL 0,04, grupa 64 (§4.2). Olmo 3 (OlmoRL) modyfikuje GRPO: bez straty KL, przewaga bez dzielenia przez odchylenie (A = r − średnia), odrzuca grupy z identycznymi nagrodami (zerowy gradient), clip-higher 0,272; 7B: LR 1,0×10⁻⁶, grupa 8, 1 400 kroków (§4.4.1, Tabela 49). OLMo 2 użył GRPO dla 1B i 32B (§5).

## 📖 Fundament 3 — destylacja jako alternatywa dla małych modeli

Qwen3 uczy modele 0,6B–14B destylacją od dużego nauczyciela: najpierw odpowiedzi nauczyciela (off-policy), potem student generuje, a jego logity dopasowuje się do nauczyciela przez KL (on-policy) (§4.5). Dla 8B, od tego samego checkpointu: RL daje AIME’24 67,6 przy 17 920 GPU-godzin, destylacja on-policy 74,4 przy 1 800 GPU-godzin (Tabela 21). DeepSeek-R1 też pokazuje, że wzorce rozumowania dużych modeli można przenieść do małych (abstrakt).

## 🎣 Przypadek 1 — model spełnia ograniczenie bez sensu

Tülu 3: przy małym β = 0,01 na poleceniach z ograniczeniami model produkuje bezsensowne odpowiedzi spełniające ograniczenie, np. 25 razy to samo słowo; niższe β zwykle obniża średnią (§6.2.1, B.4). Test: przegląd surowych generacji z najwyższą nagrodą i miara kontrolna spoza zadań RL.

Reguła: nagroda RL ma sprawdzać to, czego naprawdę chcesz; po treningu czytasz próbki z najwyższą nagrodą.

## 🎣 Przypadek 2 — RL na jednej domenie psuje inną

Olmo 3: RL na samym IFEval podnosi IFEval kosztem AlpacaEval, mieszanka domen utrzymuje oba; mieszanka daje niższą nagrodę treningową w każdej domenie, ale nie niższe wyniki końcowe (§4.5). Test: evale spoza domeny RL przed i po.

Reguła: nagroda treningowa nie jest miarą sukcesu; liczy się wynik na niewidzianych zadaniach i brak spadku poza domeną.

## 🎣 Przypadek 3 — start z DPO lepszy niż z SFT, przy tej samej nagrodzie

Tülu 3: RL startujący z DPO daje lepszy wynik testowy niż startujący z SFT, choć oba osiągają tę samą nagrodę (§6.2.1, B.4). Olmo 3: SFT+RLVR 71,9 wobec SFT+DPO+RLVR 74,1 (Tabela 22).

Reguła: punkt startu RL wybierasz po wyniku testowym, a nie po tym, jak szybko rośnie nagroda.

## 🔁 Hipoteza na ławie — Twój ruch

> **Hipoteza:** „Model 1–2B jest za mały na RL; zawsze lepiej go destylować.”

✍️ Sformułuj co najmniej dwa konkurencyjne wyjaśnienia z własnymi prognozami (co by je obaliło?). Podpowiedź: dla jakiego rozmiaru jest porównanie w Qwen3, a co zrobił OLMo 2 z modelem 1B? Potem porównaj z hipotezami H3 i H4 w [Hipotezy.md](../Hipotezy.md). (Potem 🔑.)

## ✅ Mini-sprawdzenie (własnymi słowami, potem 🔑)

1. Czym GRPO różni się od PPO w sposobie liczenia przewagi?
2. Co zmienia OlmoRL względem oryginalnego GRPO (wymień trzy rzeczy)?
3. Ile GPU-godzin kosztował RL, a ile destylacja on-policy dla Qwen3-8B i jakie były wyniki?
4. Po czym poznasz, że model obchodzi nagrodę?

## 🧪 Zadanie praktyczne — wykonujesz SAM

Cel: projekt małego eksperymentu RL vs destylacja na naszym modelu.

- [ ] **T1.** Wybierz zadanie z automatycznym sprawdzeniem po polsku (np. arytmetyka słowna z wynikiem liczbowym) i zapisz weryfikator.
- [ ] **T2.** Podziel zadania na treningowe i niewidziane (próg obalenia liczony z liczby niewidzianych zadań).
- [ ] **T3.** Zaprojektuj dwa ramiona o tym samym budżecie GPU: GRPO vs SFT na odpowiedziach nauczyciela.
- [ ] **T4.** Wpisz miarę kontrolną spoza zadania (np. HellaSwag-PL), która nie może spaść.
- [ ] **T5 (test negatywny).** Zaprojektuj nagrodę, którą da się obejść samym formatem, i opisz, jak to wykryjesz.

**✅ Zaliczone, gdy:** weryfikator jest deterministyczny, zadania niewidziane są odłożone przed treningiem, a ramiona mają równy budżet.

## 🔑 Klucz (dla nauczyciela)

- Konkurencyjne wyjaśnienia: porównanie Qwen3 dotyczy 8B i tylko matematyki/kodu; OLMo 2 1B zyskał z RLVR (40,6 → 42,7, Tabela 16); destylacja wymaga mocnego nauczyciela w tym samym języku; przewaga destylacji może być przeniesieniem umiejętności, kopiowaniem formatu nauczyciela albo różnicą w ilości danych. Co rozstrzyga: te same zadania i ten sam budżet, A = SFT na odpowiedziach nauczyciela, B = GRPO; pass@1, pass@k, ocena odporna na format i część niewidziana (H4, miary jak w H3).
- Mini 1: GRPO bierze średnią nagrodę grupy jako punkt odniesienia zamiast modelu wartości. Mini 2: brak straty KL, przewaga bez dzielenia przez odchylenie, odrzucanie grup z identycznymi nagrodami (też: clip-higher, active sampling, strata na poziomie tokenów). Mini 3: RL 17 920 h → AIME’24 67,6; destylacja 1 800 h → 74,4. Mini 4: nagroda rośnie, a wynik na niewidzianych zadaniach i evalach kontrolnych nie; próbki z wysoką nagrodą są bezsensowne.
