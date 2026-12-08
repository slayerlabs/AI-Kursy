---
type: nauka-lekcja
id: TK05
title: "Jak mierzymy tokenizer, żeby nie oszukać samych siebie"
status: szkic
author: Arkadiusz Słota
date: 2026-12-07
tags: [nauka, tokenizer, ewaluacja, metoda]
format: "nasz przypadek -> reguła; teza na ławie; mini-sprawdzenie; zadanie; sparing; klucz"
---

# TK05 — Jak mierzymy tokenizer

> **Erraty po recenzji (8.12.2026):** testy końcowe przestały być końcowe (porcja 3), kryterium „≥ v9” ma teraz próg z bootstrapu (porcja 5), a przy każdej liczbie podajemy, który to „v9” (`7cede60c` albo `1136fd93`) i przy Rényim α oraz zestaw. „v9” bez hasha oznacza rodzinę przepisów. Lista zmian: [README kursu](../README.md).

**Po co ta lekcja:** każda liczba z TK01–TK04 jest warta tyle, ile metoda za nią. Na sali najczęstszy atak to „zrobiliście pod test”. Tu jest odpowiedź: co mierzymy, na czym, w jakiej kolejności i co robimy, gdy prognoza się nie sprawdza.

## 📖 Porcja 1 — miara podstawowa: bajty na token

**B/token** = liczba bajtów UTF-8 tekstu / liczba tokenów (bez tokenu BOS na początku). Więcej = mniej tokenów na ten sam tekst.

Liczymy **per domena**: suma bajtów wszystkich plików domeny / suma tokenów (a nie średnia ze średnich plików, bo wtedy krótkie pliki ważyłyby tyle co długie). Domeny dev (od 7.12 16:05Z): PL, EN, kod (10 języków), agent (wywołania narzędzi, JSON, diffy), **matematyka, czat** (prawdziwe pytania użytkowników).

Jedna liczba do porównań: **średnia geometryczna** domen (każda domena waży tyle samo, a 10% zysku w jednej i 10% straty w drugiej się znoszą).

| dev v2 | PL | EN | kod | agent | math | czat | średnia |
|---|---:|---:|---:|---:|---:|---:|---:|
| v8 | 4,991 | 5,222 | 3,721 | 4,351 | 3,894 | 4,774 | 4,457 |
| **v9 (`7cede60c`)** | 5,252 | 5,552 | 3,652 | 4,921 | 4,064 | 4,806 | 4,660 |
| tok64k | 5,379 | 5,284 | 3,664 | 4,758 | 3,848 | 4,663 | 4,552 |

Wiersz v9 to `7cede60c` (`v9-cleanl16d3`, ramię C przesiewu 30M), zmierzony skryptem wyboru wariantu na dev v2. Uwaga: „v9” ze średnią 4,673 w TK04 i w ściądze to inny artefakt: PR #37 (`1136fd93`, `v9-math8-pl30`).

✅ Sprawdzenie: czemu średnia geometryczna, a nie arytmetyczna?

## 📖 Porcja 2 — miary poza kompresją (bo kompresję da się „wyhodować”)

| miara | co łapie | v8 | v9 (`7cede60c`) |
|---|---|---:|---:|
| **round-trip** (`decode(encode(x)) == x` bajt w bajt) | gubienie znaków | OK | OK |
| **martwe tokeny** (token nie koduje się z własnego tekstu) | zmarnowany słownik (TK02) | 75 | 0 |
| **minimum domen** (najgorsza domena / v8) | zysk kosztem jednej domeny | 1,000 | 0,982 (kod) |
| **efektywność Rényiego** (α = 2,5; nasz dev v1: PL, EN, kod, agent) | bardzo nierówny rozkład tokenów (Zouhar 2023: lepiej przewiduje jakość niż kompresja) | 0,453 | 0,478 |
| **nieużyte tokeny** (dev v2) | słownik „na zapas” | 26,9% | 26,0% |
| interpunkcja+`\n`, `\n`+wcięcie, najdłuższy token | higiena podziału (TK02) | 589 / 26 / 41 B | 0 / 0 / 32 B |

Zasada Arka (7.12): „robimy pod kompetencje tokenizera, niezależnie, kto testuje”. Przekład na pomiar: **liczy się najgorsza domena**, nie tylko średnia.

## 📖 Porcja 3 — na czym mierzymy: dev i testy końcowe

- **Dev** (tu wybieramy): nasz zestaw (FLORES PL/EN, `bench_agent`, 10 języków kodu) + matematyka (FineMath shard 40) + czat (WildChat, pliki 11–13).
- **Testy końcowe** (dotykamy **raz**, dla zwycięzcy): bench2 Ani, sesje agentów kolegi (`test_ood`), odłożone dane Arka, FineMath shard 50, WildChat plik 10.

Jeśli zwycięzca na dev przegra na testach końcowych, przeciągnęliśmy dopasowanie. Uczciwie: bench2 dla dwóch pierwszych wariantów v9 widzieliśmy przed ustaleniem kryterium, i tak to opisujemy.

> **Errata (8.12.2026): testy końcowe stały się dev.** bench2 i „testy końcowe” uruchamialiśmy dla kolejnych zwycięzców: najpierw v9 (`7cede60c`), potem v9-xd3b (v9.1). Każde kolejne użycie to kolejny wybór, więc te zestawy w praktyce stały się dev. Do tego plik Wolnych Lektur z zestawu odłożonego jest spalony (Badania, N15). **Test końcowy od 8.12** to zamrożony cudzy zestaw: KLEJ PL + WikiText, HumanEval, MBPP, GSM8K, BFCL, po 400 KB, z sumami kontrolnymi, używany raz.
>
> Wyniki na nim (B/token; PL / reszta / średnia 10 domen): v9.1-64K 4,79 / 4,45 / 4,62; pOnczek v2 4,68 / 4,48 / 4,58; tok64k 4,82 / 3,91 / 4,34; v8 4,61 / 3,72; v9.1-128K 5,40 / 4,80 / 5,09; tok128k 5,39 / 4,14 / 4,72.

**Przewaga domowa: każdy wygrywa na zestawie, który zna.** Dwa przykłady z 8.12:
- na naszym dev v9.1 wyprzedzał pOnczka-64K o 3,4% (średnia) i tok64k na polskim przegrywał tylko o 1,6%; na **cudzych** zestawach (KLEJ, WikiText, HumanEval, MBPP, GSM8K, BFCL) przewaga nad pOnczkiem spadła do 0,4% (remis), a na polskim wyszedł remis z obydwoma. Z pOnczkiem v2 to samo: na dev −1,89% dla niego (bootstrap), na cudzym teście tylko −0,4…−0,8%. Źródło danych (przewaga domowa) daje więc większą niepewność niż szum próbki;
- parity-aware BPE, który wyrównuje polski i angielski na FLORES, pokazał na FLORES +1,6% ponad zwykłe BPE, a na drugim, niezależnym zestawie zysk zniknął.

Zasada: oprócz dev trzymaj **drugi, niezależny zestaw**, którego nie budowałeś i na którym niczego nie stroisz; zamroź go (sumy kontrolne) i używaj raz, dla zwycięzcy.

## 📖 Porcja 4 — rozłączność: czy testu nie było w korpusie?

Jeśli tekst testowy był w korpusie tokenizera, tokenizer „zna” go na pamięć i kompresja jest zawyżona.
1. **Rozłączność plików:** test z innych plików (shardów) niż te w manifestach korpusów v8/v9/tok64k.
2. **Skan 13-gramów:** dzielimy tekst na segmenty po 200 słów; segment jest skażony, gdy ≥ 50% jego 13-słownych ciągów występuje w korpusie. Dokument wypada, gdy ≥ 10% jego 13-gramów jest w korpusie.

Przykład z dziś (walidacja testu na modelu, kod GitHuba): **229 z 1 436** segmentów skażonych (wspólne pliki i licencje), po filtrze **5**. Polski 11 → 0, angielski 7 → 1.

**Kontrola przyrządu:** zanim porównasz swój tokenizer z cudzym wynikiem, odtwórz cudzą liczbę. Na sesjach kolegi nasz skrypt dał dla v6 dokładnie jego 2,89 i 3,08, więc renderowanie i liczenie są te same.

## 📖 Porcja 5 — kryterium przed liczbami i co, gdy prognoza chybia

Kryterium wyboru v9 zapisaliśmy w skrypcie **zanim** zobaczyliśmy wyniki wariantów: średnia geometryczna; 0 martwych; kod ≥ 98% v8; PL ≥ obecnego v9 (najpierw `7cede60c`, wieczorem 7.12 PR #37 `1136fd93`); (dev2) żadna domena < 99% obecnego v9. Dzięki temu „wariant pl2 wygrywa o 0,1%, ale kod 97,96%” to **odrzucenie**, a nie dyskusja.

> **Errata (8.12.2026): zerowy margines to losowanie.** Warunki „PL ≥ v9” i „≥ 99% v9” nie miały marginesu na szum próbki, więc odrzucały warianty na różnicach rzędu 0,0x%, a z założenia faworyzowały obecne v9. Bootstrap na dev v2 (bloki po 100 linii, 2000 prób) daje przedziały ±0,05–0,5%; różnice < ~0,3% są nierozstrzygnięte (np. v8 vs v9.1 na kodzie +0,28% [−0,06; +0,61]). **Nowa reguła:** wariant jest gorszy albo lepszy od v9 dopiero, gdy różnica przekracza max(połowa przedziału bootstrap, 0,5%).

Prognozy też zapisujemy przed liczbami. Dziś trzy chybiły (superwordy, źródła PL, agent 20%), i to jest **informacja**: przy 64K metoda jest wyciśnięta. Ukrywanie chybionych prognoz = uczenie się złej lekcji.

**Przykład „dźwignia działa, a reguła ją odrzuca” (7.12, 16:32Z):** `v9-math8` (matematyka 8% w korpusie zamiast 4%) dał matematykę **+2,0%** i średnią z 6 domen **+0,3%**, ale polski spadł o 0,5% wobec v9 (`7cede60c`), bo w miksie PL zszedł z 0,30 do 0,28. Warunek PL ≥ v9 odrzuca wariant. Poprawna reakcja to **nowy wariant** (matma 8% kosztem EN, PL bez zmian; to później PR #37, `1136fd93`) z nową prognozą, a nie poluzowanie reguły po zobaczeniu liczb. Według nowej reguły (próg 0,5%) spadek PL o 0,5% byłby na granicy, czyli nierozstrzygnięty.

**Przykład „zysk na sztucznym tekście, którego nie ma na prawdziwym” (7.12, 17:31Z):** ~10% prawdziwych polskich promptów jest bez ogonków i v9 (`7cede60c`) koduje je słabo (2,42 B/token). Wariant `v9-bezogonkow` (8% polskich dokumentów dodatkowo bez ogonków) dał **+9,1% na FLORES-pl z usuniętymi ogonkami**, ale tylko **+0,5% na prawdziwych promptach bez ogonków**. Wniosek: słaby wynik promptów ma inne źródło (krótkie, potoczne teksty z literówkami i wtrąceniami kodu). Gdybyśmy mierzyli tylko na sztucznie odogonkowanym tekście, ogłosilibyśmy sukces. Do tego wariant oblał warunek kodu (97,9% v8), więc i tak odpada.

## 🔁 Hipoteza na ławie

**Hipoteza:** „Wystarczy porównać B/token na jednym dobrym zestawie.”
Podważ.

> 🔑 Klucz: (1) jeden zestaw = ryzyko dopasowania (wybór i ocena na tym samym); (2) średnia ukrywa stratę w jednej domenie (kod v9 `7cede60c` −1,9%); (3) kompresja nie łapie martwych tokenów, nierównego rozkładu ani skażenia; (4) bez kontroli przyrządu nie wiesz, czy liczysz to samo co inni. Wniosek: dev + test końcowy raz (zamrożony, cudzy) + minimum domen + higiena słownika + rozłączność + kontrola przyrządu.

## 🧪 Zadanie

Porównaj v9 (`7cede60c`) z tok64k skryptem wyboru wariantu na dev v2 — przed odczytem przewidź, w której domenie tok64k wygra z v9 (podpowiedź: TK04).

## 🥊 Sparing

1. „Jak sprawdziliście, że nie mierzycie na danych treningowych tokenizera?”
2. „Czemu zmieniliście zestaw dev w trakcie (dodaliście czat i matmę)?”
3. „Wasze prognozy się nie sprawdziły. Czemu mamy wam wierzyć?”

> 🔑 (1) Rozłączność plików + skan 13-gramów z liczbami (kod 229 → 5 segmentów). (2) Dodaliśmy domeny **przed** zbudowaniem wariantów pod nie (zapis w skrypcie i w dzienniku zespołu z godziną); stare domeny i warunki zostały. (3) Właśnie dlatego: prognozy i kryteria zapisujemy przed liczbami, a wyniki, także niewygodne, publikujemy. Chybiona prognoza pokazała coś prawdziwego (nasycenie przy 64K).
