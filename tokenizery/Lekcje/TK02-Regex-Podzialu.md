---
type: nauka-lekcja
id: TK02
title: "Regex podziału: gdzie wolno łączyć, a gdzie nie"
status: szkic
author: Arkadiusz Słota
date: 2026-12-07
tags: [nauka, tokenizer, regex, pretokenizacja]
format: "nasz przypadek -> reguła; teza na ławie; mini-sprawdzenie; zadanie; sparing; klucz"
---

# TK02 — Regex podziału: gdzie wolno łączyć, a gdzie nie

## 📖 Porcja 1 — zanim BPE coś scali, tekst jest pocięty regexem

Przed BPE tokenizer tnie tekst na kawałki (pretokenizacja, ang. *pre-tokenization*) według wyrażenia regularnego. **BPE nigdy nie scala ponad granicą kawałka.** Regex decyduje więc, jakie tokeny w ogóle mogą powstać.

Ten sam kod, `def f(x):⏎····return x + 1⏎` (`⏎` = nowa linia, `·` = spacja):

| tokenizer | jak tnie końcówkę pierwszej linii i wcięcie |
|---|---|
| v6 | `):` · `⏎···` (nowa linia sklejona z wcięciem) |
| v8 | `):⏎` (dwukropek sklejony z nową linią) · `···` |
| **v9** | `):` · `⏎` · `···` (nowa linia osobno) |
| tok64k | `):` · `⏎` · `···` |

**Reguła „czystego podziału”** (v9, tok64k): znak nowej linii nigdy nie łączy się ani z interpunkcją, ani z wcięciem.

✅ Sprawdzenie: ile tokenów „interpunkcja + nowa linia” mają v8 i v9? (nasz audyt słownika: v8 **589**, v9 **0**, tok64k 4; „nowa linia + wcięcie”: v6 **44**, v8 **26**, v9 **0**)

## 📖 Porcja 2 — dlaczego to ma znaczenie dla kodu

Gdy `):⏎` jest jednym tokenem, model, który chce zakończyć linię, musi „wiedzieć z góry”, że po dwukropku idzie nowa linia, zamiast podjąć tę decyzję osobno. A `⏎···` łączy decyzję „koniec linii” z decyzją „jakie wcięcie” w jeden symbol.

Dowód z literatury (zebrany w memo, na które powołuje się Ania; **źródeł pierwotnych sami nie czytaliśmy**, więc to kierunek, nie pewnik):
- usunięcie samego doklejania `\n` do interpunkcji podniosło MBPP z 0,086 do 0,230 przy tym samym BPB (~1B);
- sklejanie `\n` z wcięciem dało 86% generacji z `IndentationError`.

Dlatego w naszym przesiewie mierzymy odsetek `IndentationError` (karta TOK-AB-01). Przy 30M raczej nic nie zobaczymy, przy 150M może coś się pokaże.

## 📖 Porcja 3 — skąd 75 martwych tokenów w v8

v8 budowano dwuetapowo: najpierw zwykłe tokeny, potem superwordy. Etap superwordów **dostał inny podział niż kodowanie**: łączył słowa z apostrofem (`·don't`, `I'm`, `·It's`). A regex v8 przy kodowaniu **zawsze tnie przed `'`**. Takiego tokenu nie da się więc nigdy wyprodukować z tekstu: zajmuje miejsce w słowniku i w tablicy embeddingów, a model go nie zobaczy.

Jak to wykryć: dla każdego tokenu zakoduj jego własny tekst. Jeśli wynikiem nie jest ten sam token, jest martwy. (v8: 75, v9: **0**; w v9 to bramka builda.)

**Ten sam błąd wraca w nowych przebraniach:** v8 i dwa przypadki z wieczoru 7.12.

| wariant | martwe | co uczenie łączyło, a kodowanie tnie |
|---|---:|---|
| v8 | 75 | `·don't`; regex tnie przed `'` |
| `v9-xd3` | 283 | `1,` `0x`; regex nigdy nie zaczyna kawałka od cyfry |
| `v9-xd3b-128k` | 2 | `²Ä`; `²` to też „liczba” (`\p{N}`), a filtr sprawdzał tylko cyfry 0–9 |

Wzorzec: **każda reguła w etapie uczenia musi być tą samą regułą co w kodowaniu**, łącznie z klasami Unicode. Dlatego „0 nieosiągalnych” sprawdzamy po każdej budowie, nawet przy małej zmianie.

✅ Sprawdzenie: dlaczego martwy token to strata nawet wtedy, gdy model działa?

## 📖 Porcja 4 — koszt czystego podziału: nowe linie w promptach (8.12.2026)

Czysty podział ma cenę. Na 2 575 polskich promptach (WildChat) test konkurencyjnych wyjaśnień pokazał, że **spłaszczenie formatowania** (nowe linie i spacje na końcu linii → jedna spacja) podnosi kompresję v9.1 o **+0,32 B/token**, a v8 tylko o **+0,04**. Emoji i znaczniki markdown nie różnią tokenizerów.

Mechanizm: v8 skleja interpunkcję z nową linią (`)\n`, ` {\n`, `.\n`, `:\n`, razem ~11 000 takich tokenów w tych promptach), a v9.1 **zawsze izoluje nową linię** (to jest właśnie „czysty podział”). W promptach z nową linią v9.1 ma 12,6% tokenów z samych białych znaków, v8 6,9%.

To nie jest argument przeciw czystemu podziałowi, tylko **koszt po drugiej stronie wagi**: ta sama izolacja daje spójniejsze wcięcia w kodzie (TokEval: 0,32 vs 0,16). Czy warto ją luzować (np. interpunkcja na końcu linii z `\n`), rozstrzygnie test na modelu 150M (błędy wcięć, MBPP), a nie kompresja.

✅ Sprawdzenie: dlaczego wynik „v9.1 traci na promptach przez nowe linie” nie wystarcza, żeby zmienić regex?

## 🔁 Hipoteza na ławie

**Hipoteza:** „Regex to szczegół implementacyjny. Liczy się słownik.”
Podważ.

> 🔑 Klucz: regex wyznacza, które tokeny w ogóle mogą powstać (BPE nie przekracza granic kawałków) i jak model podejmuje decyzje (osobno nowa linia, osobno wcięcie). Dowody u nas: 589 vs 0 tokenów interpunkcja+`\n` (v8 vs v9); 75 martwych tokenów z niespójnego podziału etapów. Schmidt i in. 2024: pretokenizacja ma znaczenie dla wyników modelu. Co by to obaliło: brak różnicy w BPB kodu i w odsetku `IndentationError` między v8 a v9 przy 150M (karta TOK-AB-01).

## 🧪 Zadanie

Przewidź, zanim uruchomisz: ile tokenów da v8, a ile v9 dla `if x:\n    return y\n`? Potem sprawdź skryptem z TK01 (porcja 1).

## 🥊 Sparing

1. „Wasz czysty podział zwiększa liczbę tokenów w kodzie. Po co?”
2. „Skąd wiecie, że te 75 tokenów to problem, skoro v8 działał?”

> 🔑 Klucz: (1) Tak, sam czysty podział kosztuje kompresję (u Ani clean0: kod −16% wobec v8); superwordy w linii ją odzyskują (v9 kod 98,1% v8 przy 64K, +5% przy 128K); w zamian model nie łączy decyzji „koniec linii” i „wcięcie”. (2) Martwy token to wiersz tablicy embeddingów, którego model nigdy nie trenuje; w użyciu nic nie psuje, ale marnuje miejsce w słowniku. Glitch tokens (Magikarp 2024) to pokrewny problem tokenów rzadko widzianych.
