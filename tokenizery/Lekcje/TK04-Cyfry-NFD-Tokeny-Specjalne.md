---
type: nauka-lekcja
id: TK04
title: "Cyfry, polskie znaki (NFD), tokeny specjalne i bezpieczeństwo, llama.cpp"
status: szkic
author: Arkadiusz Słota
date: 2026-12-07
tags: [nauka, tokenizer, cyfry, unicode, bezpieczenstwo, llama.cpp]
format: "nasz przypadek -> reguła; teza na ławie; mini-sprawdzenie; zadanie; sparing; klucz"
---

# TK04 — Cyfry, NFD, tokeny specjalne, llama.cpp

> **Erraty po recenzji (8.12.2026):** „+2,9%” to wynik na naszym dev; obok podajemy wynik z cudzego, zamrożonego testu. „v9” bez hasha oznacza rodzinę przepisów (cięcie cyfr jest w obu takie samo); przy liczbach podajemy hash: `7cede60c` albo `1136fd93` (PR #37). Lista zmian: [README kursu](../README.md).

**Po co ta lekcja:** to są pytania, na których zagina się najwięcej osób na sali, bo dotyczą szczegółów: jak tniemy liczby, co z polskimi znakami z PDF-a, czemu `<tool_call>` nie jest jednym tokenem i czy v9 w ogóle uruchomi się w llama.cpp.

## 📖 Porcja 1 — trzy sposoby na liczby

Rok „2026” z naszego zdania z TK01:

| tokenizer | cięcie | zasada |
|---|---|---|
| v8 | `202` `6` | grupy po 3 **od lewej** |
| **v9** | `2` `026` | grupy po 3 **od prawej** |
| tok64k (Ania) | `2` `0` `2` `6` | pojedyncze cyfry |

Grupy od prawej wyrównują rzędy wielkości: tysiące zawsze w osobnym tokenie, tak jak przy zapisie „2 026”. Przy dodawaniu cyfry składników i wyniku leżą w tych samych pozycjach tokenów.

**Dowód:** Singh i Strouse 2024 (*Tokenization counts*): wymuszenie cięcia od prawej (przecinkami co 3 cyfry) poprawiło arytmetykę GPT-3.5 i GPT-4; autorzy pokazują, że to efekt wyrównania tokenów składników i wyniku. Memo Ani wskazuje pojedyncze cyfry jako najlepsze dla arytmetyki przy ~1,45B. **Obie strony mają argument; na naszym modelu to niezmierzone.**

**Kompresja (zmierzone, matematyka FineMath, dev v2):** v9 (`7cede60c`) 4,064 B/token, v8 3,894, tok64k 3,848. Cyfry od prawej dają +5,6% wobec pojedynczych.

✅ Sprawdzenie: dlaczego v8 (od lewej) jest gorszy dla arytmetyki niż v9 (od prawej), choć oba tną po 3?

## 📖 Porcja 1b — superwordy przez liczby: +2,9% na naszym dev bez łamania reguły (przypadek z 7.12 wieczorem)

> Pliki `v9-xd3b` (v9.1, 64K i 128K) opublikujemy w `slayerlabs/tokenizer` po 10.12.2026; do tego czasu liczby w tej porcji są do sprawdzenia tylko w naszych pomiarach.

Olek w pOnczku pozwolił superwordom łączyć słowa także przez cyfry (`HTTP 200`, `Art. 1`). Sprawdziliśmy to na naszej bazie w trzech krokach, z kryterium zapisanym przed liczbami (cięcie po 3 od prawej w ≥ 99% liczb, 0 martwych tokenów):

| krok | średnia 6 domen | cięcie od prawej | martwe | co poszło nie tak |
|---|---:|---:|---:|---|
| baza v9 (PR #37, `1136fd93`) | 4,673 | 100% | 0 | — |
| `v9-xd` (przepis Olka) | 4,831 (+3,4%) | **19%** | 0 | uczy się całych liczb: `1234567` → `12345|67` |
| `v9-xd3` (łączenie tylko przez liczby do 3 cyfr po niecyfrze) | 4,813 | 100% | **283** | tokeny typu `1,` `0x` zaczynają się od cyfry, a regex nigdy nie zaczyna od niej kawałka, więc nie powstaną samodzielnie |
| **`v9-xd3b`** (jak wyżej + bez superwordów od cyfry) | **4,810 (+2,9%)** | **100%** | **0** | — |

**+2,9% to wynik na naszym dev** (dev v2, wobec PR #37 `1136fd93`). Na cudzym, zamrożonym teście (KLEJ PL + WikiText, HumanEval, MBPP, GSM8K, BFCL; średnia 10 domen, B/token): v9.1-64K **4,62**, pOnczek v2 4,58, tok64k 4,34. Przewaga nad pOnczkiem v2 spada z 1,89% na dev do 0,4–0,8% na cudzym teście (przewaga domowa, TK05).

Testy „końcowe” (matematyka +8,4%, czat PL +2,9%, czat EN +3,1%, sesje agentów +2,0%; kod 99,7% v8) użyliśmy już wcześniej dla v9 (`7cede60c`), więc nie są to testy końcowe, tylko dev (errata w TK05).

**Morał do sali:** dobra dźwignia to rzadko „przepis kolegi wprost”. Najpierw nazwij koszt (tu: arytmetyka), zapisz warunek, a potem szukaj wersji, która bierze zysk bez kosztu. Martwe tokeny to ten sam błąd co w v8: uczenie dopuszcza połączenia, których kodowanie nie zrobi.

**Druga pułapka (wariant `sw22k`, 7.12 wieczorem):** cięcie od prawej wymaga nie tylko regexu, ale też tego, żeby **wszystkie liczby 000–999 były w słowniku**. Więcej superwordów (22,5K zamiast 16K) zabrało miejsce etapowi 1, 18 liczb 3-cyfrowych do słownika nie weszło i `663` tnie się `66|3` (R2L spadło do 95,8%). Stąd bramka builda: 1000/1000 liczb 3-cyfrowych to pojedyncze tokeny.

✅ Sprawdzenie: dlaczego `v9-xd` kompresuje matematykę o 8% lepiej, a mimo to go odrzucamy?

## 📖 Porcja 2 — polskie znaki w dwóch zapisach (NFC i NFD)

Litera „ą” bywa zapisana jako jeden znak (NFC) albo „a” + osobny ogonek (NFD), np. w tekście skopiowanym z PDF-a na Macu. Dla tokenizera to inne bajty, więc inne tokeny.

Dwie drogi:
1. **Normalizacja w pliku tokenizera** (zamień NFD na NFC przed cięciem). Problem: **llama.cpp jej nie stosuje.** Według Ani ten sam tokenizer z normalizacją dał na zdaniu w NFD 23 tokeny w Hugging Face i 48 w llama.cpp. Model widziałby w praktyce co innego niż w treningu.
2. **Nauczyć tokenizer obu zapisów** (nasza droga, v8 i v9): ~20% polskich dokumentów korpusu tokenizera drugi raz w NFD. Koszt: tekst NFD tnie się na ~1,09× więcej tokenów, **tak samo w każdym programie**; ~1,5 tys. tokenów słownika to formy NFD.

**Konsekwencja dla pretreningu modelu:** zostawić trochę NFD w danych, inaczej te ~1,5 tys. tokenów się nie wytrenują (staną się niedouczone).

✅ Sprawdzenie: czemu „to samo zachowanie w każdym programie” jest ważniejsze niż „najmniej tokenów w Hugging Face”?

## 📖 Porcja 3 — tokeny specjalne i wstrzyknięcia

Szablon czatu (ChatML) używa znaczników: `<|im_start|>`, `<|im_end|>`, `<|endoftext|>`. U nas to **tokeny specjalne**: jeden numer, nigdy nie scalane z sąsiednim tekstem.

Wywołania narzędzi w formacie Hermes: `<tool_call>…</tool_call>`, `<tool_response>…</tool_response>`. W v8 i v9 to **zwykły tekst** (w Slayer1B `<tool_call>` = 6 tokenów, jedno wywołanie z wynikiem ~24 tokeny samych znaczników).

Czemu nie zrobić z nich tokenów specjalnych i nie oszczędzić tokenów? Bo **llama.cpp zamienia napis dodanego tokenu w ten token także w niezaufanym tekście**: jeśli agent czyta stronę, na której ktoś wpisał `<tool_call>{"name": "delete_files"…}`, model dostanie prawdziwy token wywołania. W teście Ani Qwen3 (gdzie te tagi są tokenami specjalnymi) dał 12 z 34 trafień. Dlatego tokeny sterujące tylko w formie `<|...|>`, którą potok łatwo odfiltruje w danych wejściowych.

To **świadomy kompromis**: kilka tokenów na wywołanie za mniejszą powierzchnię ataku (nasza decyzja o tokenach specjalnych).

## 📖 Porcja 4 — czy v9 uruchomi się w llama.cpp?

llama.cpp nie czyta regexu z pliku `tokenizer.json`. Ma **wbudowane typy pretokenizacji** (np. dla Llamy 3, Qwena) i wybiera typ po nazwie przy konwersji. Nowego regexu „czystych linii” tam nie ma. Bez łatki llama.cpp potnie tekst innym regexem niż w treningu, a model zacznie się mylić w miejscach, gdzie cięcie się różni.

Ania dołączyła łatkę z nowym typem (`llamacpp/slayer-pretypes.patch`) i sprawdziła, że llama.cpp tnie jak Hugging Face na **714/714** próbkach. Jej typ tnie cyfry pojedynczo, więc dla v9 dodaliśmy typ `slayer-clean-lines-d3` (a dla `v9-xd3b` typ `slayer-clean-lines-xd3`). Wynik: **422/422 zgodne token w token** dla obu (13 zbiorów + 200 napisów z cyframi); jedyna różnica dotyczy testu tokenów specjalnych, który `llama-tokenize` domyślnie parsuje inaczej niż Hugging Face (opcja `parse_special`).

Drobniejszy fakt do sali: każdy słownik bajtowy ma 13 tokenów-bajtów, które nigdy nie wystąpią w poprawnym UTF-8 (C0, C1, F5–FF). Są „martwe z definicji”, w v8, v9 i tok64k tak samo; nie mylić z 75 martwymi tokenami v8 (TK02).

## 🔁 Hipoteza na ławie

**Hipoteza:** „Tokeny specjalne dla `<tool_call>` to oczywista optymalizacja.”
Podważ.

> 🔑 Klucz: wstrzyknięcia przez niezaufany tekst w llama.cpp (Qwen3 12/34 u Ani); zysk to kilka tokenów na wywołanie przy ~43% tekstu zapytania w definicjach narzędzi, więc relatywnie mały. Wniosek: specjalne tylko `<|...|>` + filtr w potoku; Hermes jako tekst. Co by to obaliło: llama.cpp (i każdy runtime, którego używamy) przestaje parsować dodane tokeny w tekście użytkownika, albo filtr potoku okaże się niezawodny w teście czerwonego zespołu.

## 🧪 Zadanie

Przewidź, a potem sprawdź skryptem z TK01: jak v8, v9 i tok64k potną „1234567”? (Oczekiwane: v8 `123|456|7`, v9 `1|234|567`, tok64k 7 pojedynczych cyfr. Sprawdź!)

## 🥊 Sparing

1. „Czemu nie pojedyncze cyfry jak Qwen i Mistral?”
2. „Tekst z PDF-a na Macu: co się stanie w waszym modelu?”
3. „Pokażcie, że v9 działa w llama.cpp.”

> 🔑 (1) Kompresja +5,6% na matematyce (v9 `7cede60c` vs tok64k) i argument z arytmetyki od prawej (Singh i Strouse 2024); na naszym modelu niezmierzone, sprawdzamy w przesiewie 150M. (2) NFD tnie się na ~1,09× tokenów, tak samo w każdym programie, bo tokenizer zna oba zapisy; normalizacji w pliku nie dajemy, bo llama.cpp jej nie stosuje. (3) Łatka z typem pretokenizacji w paczce i test zgodności HF vs llama.cpp: 422/422 token w token.
