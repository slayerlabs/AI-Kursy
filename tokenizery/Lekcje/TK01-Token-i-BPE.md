---
type: nauka-lekcja
id: TK01
title: "Czym jest token i jak BPE buduje słownik"
status: szkic
author: Arkadiusz Słota
date: 2026-12-07
tags: [nauka, tokenizer, bpe]
format: "nasz przypadek -> reguła; teza na ławie; mini-sprawdzenie; zadanie; sparing; klucz"
---

# TK01 — Czym jest token i jak BPE buduje słownik

## 📖 Porcja 1 — ten sam tekst, pięć tokenizerów

Zdanie po polsku, 70 bajtów UTF-8: „Faktura wpłynęła 3 marca 2026 r., termin płatności wynosi 14 dni.”
(`·` = spacja; pomiar 7.12.2026)

| tokenizer | tokenów | jak tnie |
|---|---:|---|
| v6 (32K, Slayer1B) | 17 | `F` `aktu` `ra` `·wpły` `nęła` `·3` `·marca` `·20` `26` `·r` `.,` `·termin` `·płatności` `·wynosi` `·14` `·dni` `.` |
| v8 | 20 | … `·` `202` `6` … `·` `14` … |
| **v9** | **18** | … `·` `2` `026` `·r.,` … `·dni.` |
| tok64k (Ania) | 21 | … `·` `2` `0` `2` `6` … `·` `1` `4` … |
| LFM3 (SlayLiq) | 24 | … `·wp` `ł` `yn` `ęła` … `·pł` `at` `ności` … |

**Reguła:** token to kawałek bajtów, który tokenizer ma w słowniku. Model widzi tylko numery tokenów. Mniej tokenów na ten sam tekst = taniej (trening, inferencja) i więcej tekstu w kontekście. Ale jak tnie, ma znaczenie nie mniejsze niż ile.

✅ Sprawdzenie: dlaczego LFM3 potrzebuje 24 tokenów, a v9 18? (wskazówka: `·wp|ł|yn|ęła`)

## 📖 Porcja 2 — BPE w czterech krokach

BPE (Byte Pair Encoding) buduje słownik z korpusu:
1. Start: 256 tokenów, po jednym na każdy bajt. Każdy tekst da się zapisać, nawet emoji czy błędny UTF-8 (to jest „byte-level”).
2. Policz w korpusie, która **para sąsiednich tokenów** występuje najczęściej (np. `n` + `a`).
3. Dodaj parę jako nowy token (`na`) i zapisz regułę scalenia. Powtarzaj krok 2–3.
4. Zatrzymaj się, gdy słownik ma docelowy rozmiar (u nas 65 536).

Kodowanie nowego tekstu = zastosowanie tych samych scaleń w tej samej kolejności.

**Konsekwencja:** słownik odzwierciedla **korpus**. Polski dobrze pocięty = dużo polskiego w korpusie tokenizera. LFM3 uczono głównie na innych językach, więc `płatności` rozpada mu się na `·pł|at|ności`.

✅ Sprawdzenie: co się stanie z JSON-em, jeśli w korpusie tokenizera nie ma JSON-a?

## 📖 Porcja 3 — ten sam JSON w pięciu tokenizerach

`{"name": "get_weather", "arguments": {"city": "Kraków"}}` (57 B):

| tokenizer | tokenów |
|---|---:|
| v6 | 23 |
| LFM3 | 19 |
| v8 | 18 |
| **v9** | **10** (`{"` `name":·"` `get_` `weather` `",·"arguments":·{"` …) |
| tok64k | 9 |

v9 i tok64k mają **superwordy**: jeden token obejmuje kilka słów z interpunkcją (`",·"arguments":·{"`). To TK03. Na prawdziwych sesjach agentów (definicje narzędzi to ~43% tekstu zapytania) daje to v9 +20% wobec tokenizera uczonego tylko na tych sesjach.

## 🔁 Hipoteza na ławie

**Hipoteza:** „Lepszy tokenizer = mniej tokenów na ten sam tekst.”
Twoja kolej: podważ.

> 🔑 Klucz (dla prowadzącego): kontrargumenty, które uczeń powinien znaleźć: (1) liczy się też **jak** tnie: v8 ma tokeny sklejające `):` z nową linią, co literatura łączy z błędami w kodzie (TK02); (2) tokeny, których model prawie nie widzi, są niedouczone (Magikarp, TK05); (3) Schmidt i in. 2024: mniej tokenów ≠ lepsze wyniki modelu; (4) rozstrzyga model (TK06). Wniosek: kompresja to warunek konieczny, nie wystarczający; co by to obaliło: BPB modelu na tych samych bajtach.

## 🧪 Zadanie (5 min)

Uruchom porównanie na własnym zdaniu (zmień tekst w skrypcie z porcji 1). Przed uruchomieniem zapisz przewidywanie: który tokenizer da najmniej tokenów dla Twojego zdania i dlaczego.

## 🥊 Sparing (odpowiedz jak na sali)

1. „Qwen ma słownik 152K, wasz 64K. Czemu wasz miałby być lepszy?”
2. „To tylko liczenie tokenów, każdy to umie.”

> 🔑 Klucz: (1) **bajty na token** na polskim (bench2 Ani): Qwen3 2,92, v9 4,77; większy słownik nie pomoże, jeśli jest „zużyty” na inne języki. Osobno, w innej jednostce: **znaki na token** na sesjach agentów kolegi: v9 3,92 vs Qwen3 3,24 (tych liczb nie porównuj z bajtami na token). (2) Mierzymy więcej: martwe tokeny (v8: 75, v9: 0), równomierność rozkładu (Rényi), rozłączność danych testowych (skan 13-gramów), a jakość rozstrzygamy na modelu (przesiew z kartą przed liczbami).
