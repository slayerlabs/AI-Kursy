---
type: nauka-lekcja
id: MP04
title: "Preferencje: DPO i warianty, kontrast par i długość odpowiedzi jako czynnik zakłócający"
status: do-przerobienia
author: Arkadiusz Słota
date: 2026-12-06
tags: [nauka, dpo, preferencje, delta-learning, dlugosc]
format: "fundamenty; przypadek z dowodem -> test, który go łapie -> reguła; hipoteza i konkurencyjne wyjaśnienia; mini-sprawdzenie; zadanie praktyczne; klucz"
zrodlo: "Zrodla.md: DPO (abstrakt), Tülu 3 (§5, Tabele 15, 17, 18, 20), Olmo 3 (§4.3, §5.3.1, Tabele 22, 48), OLMo 2 (Tabela 16), SmolLM3 (APO)"
---

# MP04 — Preferencje (DPO)

Czwarta lekcja: uczenie, która z dwóch odpowiedzi jest lepsza. Przed nią SFT (MP03), po niej RL (MP05).

## 📖 Fundament 1 — DPO: strata klasyfikacyjna zamiast modelu nagrody i PPO

DPO rozwiązuje problem RLHF bez osobnego modelu nagrody i bez próbkowania w trakcie treningu: wystarczy prosta strata na trójkach (polecenie, lepsza, gorsza) (DPO, abstrakt). Parametr β określa, jak daleko model może odejść od modelu referencyjnego (zwykle punktu startu po SFT).

## 📖 Fundament 2 — warianty: normalizacja długością i APO

Tülu 3 porównał warianty na UltraFeedback (baza SFT 55,7): tylko DPO znormalizowane długością przebiło bazę (57,3 przy LR 5×10⁻⁷, β = 5, 1 epoka); SimPO 51,8–52,9, zwykłe DPO 55,2, PPO 54,5–55,5 (Tabela 18). Finał Tülu 3: LR 5×10⁻⁷ (8B), β = 5, długość 2 048, 1 epoka (Tabela 20). SmolLM3 wybrał APO, wariant DPO z bardziej stabilnym celem (pełny tekst). Olmo 3 też używa DPO znormalizowanego długością (Tabela 48).

## 📖 Fundament 3 — liczy się kontrast par, nie jakość „lepszej” odpowiedzi

Olmo 3 buduje pary z odpowiedzi Qwen3 32B (lepsza) i Qwen3 0,6B (gorsza) — „delta learning”: liczy się różnica jakości. Dalsze SFT na samych lepszych odpowiedziach „outright hurts”, a DPO na parach daje zysk (§4.3). W wersji Instruct „zmodernizowanie” puli modeli nie pomogło, bo wszystkie odpowiedzi były „too good” (§5.3.1). SmolLM3 zrobił to samo: większy model jako „lepsza”, mniejszy jako „gorsza”.

## 🎣 Przypadek 1 — DPO daje największy skok, także na 1B

OLMo 2: średnia SFT → DPO → RLVR wynosi 1B 36,9 → 40,6 → 42,7; 7B 51,4 → 55,9 → 56,5 (Tabela 16). Olmo 3 (7B): SFT 70,1; SFT+DPO 72,7; SFT+RLVR 71,9; SFT+DPO+RLVR 74,1 (Tabela 22) — DPO jest też lepszym punktem startu RL niż samo SFT. Test: ta sama ewaluacja po każdym etapie.

Reguła: zanim dodasz RL, zmierz, ile daje DPO na tym samym punkcie startu.

## 🎣 Przypadek 2 — model uczy się dłuższych odpowiedzi zamiast lepszych

Olmo 3 Instruct ogranicza różnicę długości lepszej i gorszej odpowiedzi do 100 tokenów w podzbiorach czatu i wielu tur; DPO z kontrolą długości daje lepszy i stabilniejszy start RL (§5.3.1). Optimum rozmiaru zbioru dla AlpacaEval i ZebraLogic leży przy ok. 75–100 tys. par, a więcej szkodzi, więc rozmiar traktują jak hiperparametr. Test: rozkład długości lepszych i gorszych odpowiedzi przed treningiem i średnia długość odpowiedzi modelu po treningu.

Reguła: w danych preferencji kontrolujesz różnicę długości, a po treningu sprawdzasz, czy odpowiedzi nie wydłużyły się bez poprawy treści.

## 🎣 Przypadek 3 — więcej par z tych samych promptów nie pomaga

Tülu 3: powielenie promptów (64 tys. → 383 tys. par przy 64 tys. unikalnych promptach) nie daje zysku, a DROP, GSM8K i AlpacaEval lekko spadają. Pomaga więcej **unikalnych** promptów i dodanie danych on-policy (z własnego modelu SFT) (§5.3, Tabela 17).

Reguła: liczysz unikalne prompty, nie pary.

## 🔁 Hipoteza na ławie — Twój ruch

> **Hipoteza:** „Do DPO trzeba jak najlepszych odpowiedzi jako ‘lepszych’; im lepszy nauczyciel, tym lepszy wynik.”

✍️ Sformułuj co najmniej dwa konkurencyjne wyjaśnienia z własnymi prognozami (co by je obaliło?). Podpowiedź: co się stało, gdy w Olmo 3 wszystkie odpowiedzi były „too good”? Kontekst etapu po DPO: hipoteza H3 w [Hipotezy.md](../Hipotezy.md). (Potem 🔑.)

## ✅ Mini-sprawdzenie (własnymi słowami, potem 🔑)

1. Który wariant DPO jako jedyny przebił bazę SFT w porównaniu Tülu 3 i z jakimi hiperparametrami?
2. Co to jest „delta learning” i dlaczego SFT na samych lepszych odpowiedziach szkodzi?
3. Jak Olmo 3 ogranicza wpływ długości odpowiedzi?
4. Dlaczego 383 tys. par z 64 tys. promptów nie pomogło?

## 🧪 Zadanie praktyczne — wykonujesz SAM

Cel: projekt małego DPO dla naszego modelu po SFT.

- [ ] **T1.** Zaproponuj źródło par: większy model (lepsza) i mniejszy albo nasz SFT (gorsza). Zapisz, skąd wiesz, że kontrast jest duży.
- [ ] **T2.** Zaplanuj kontrolę długości: próg różnicy i sposób sprawdzenia po treningu.
- [ ] **T3.** Ustal rozmiar zbioru jako hiperparametr: dwa rozmiary do porównania.
- [ ] **T4.** Zapisz miarę główną i kontrolną (np. trafność na zadaniach po polsku i średnia długość odpowiedzi).
- [ ] **T5 (test negatywny).** Opisz zbiór par, w którym „lepsza” jest zawsze dłuższa, i przewidź, czego model się nauczy.

**✅ Zaliczone, gdy:** plan ma źródło kontrastu, próg długości, dwa rozmiary zbioru i prognozę przed biegiem.

## 🔑 Klucz (dla nauczyciela)

- Konkurencyjne wyjaśnienia: delta learning (różnica jakości ważniejsza niż jakość absolutna), „too good” pule nie pomagają, SFT na samych lepszych szkodzi (Olmo 3, §4.3, §5.3.1); zysk może też wynikać z samej długości odpowiedzi. Co rozstrzyga: przy stałym „lepszym” zmieniamy tylko jakość „gorszego” (mały vs duży kontrast), z kontrolą różnicy długości; jeśli zysk rośnie z kontrastem, a nie z jakością absolutną, i nie znika po wyrównaniu długości, wygrywa delta learning.
- Mini 1: DPO znormalizowane długością, 57,3 przy LR 5×10⁻⁷, β = 5, 1 epoka. Mini 2: pary z dużą różnicą jakości (duży vs mały model); SFT na lepszych odpowiedziach nie daje sygnału „czego unikać”. Mini 3: różnica długości ≤100 tokenów w podzbiorach czatu i wielu tur. Mini 4: brak nowych promptów, tylko duplikaty.
