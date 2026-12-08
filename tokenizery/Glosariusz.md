---
type: nauka-glosariusz
title: "Glosariusz — Tokenizery (PL ↔ EN)"
date: 2026-12-07
---

# Glosariusz

| PL (w kursie) | EN | znaczenie |
|---|---|---|
| token | token | kawałek bajtów ze słownika; model widzi tylko jego numer |
| słownik | vocabulary | lista tokenów (u nas 65 536 albo 131 072) |
| BPE | Byte Pair Encoding | budowa słownika przez wielokrotne scalanie najczęstszej pary sąsiednich tokenów |
| poziom bajtów | byte-level | start od 256 bajtów, więc każdy tekst da się zakodować |
| pretokenizacja / regex podziału | pre-tokenization | cięcie tekstu na kawałki przed BPE; BPE nie scala ponad ich granicą |
| czysty podział | clean split | nowa linia nie łączy się z interpunkcją ani z wcięciem |
| superword | superword | token obejmujący kilka słów z interpunkcją lub spacją |
| martwy (nieosiągalny) token | unreachable token | token, którego nie da się wyprodukować z tekstu |
| niedouczony token | under-trained token | token rzadko widziany w treningu modelu (glitch token) |
| bajty na token | bytes per token, compression | miara kompresji; więcej = mniej tokenów na ten sam tekst |
| efektywność Rényiego | Rényi efficiency | miara równomierności rozkładu tokenów (Zouhar 2023) |
| bity na bajt | bits per byte (BPB) | jakość modelu porównywalna między tokenizerami |
| rozłączność / skan 13-gramów | decontamination | sprawdzenie, że tekst testowy nie był w korpusie |
| zestaw dev / test końcowy | dev / held-out test | na jednym wybieramy, drugi oglądamy raz |
| tokeny specjalne | special / added tokens | np. `<|im_start|>`; jeden numer, nie scalane z tekstem |
| NFD / NFC | Unicode normalization | rozłożone vs złożone znaki z ogonkami |
| rodzina słowników | tokenizer family | jeden tokenizer dla modeli różnych rozmiarów (draft, destylacja) |
