# Jak inni mierzą tokenizery (i co z tego dla nas) — 8.12.2026

> **Errata po recenzji (8.12.2026):** sekcja 3 („Co to znaczy dla nas”) była wybiórcza. Usunęliśmy twierdzenia, że nasze dwie decyzje to „dokładnie miary, które przewidują MBPP” i że Rényi to „niezależny argument” za v9.1. Przy każdej liczbie Rényi podajemy α i zestaw. Lista zmian: [README kursu](README.md).

Pytanie Arka (00:33Z): czy tokenizer da się jeszcze ulepszyć, może inną domeną, i jak benchmarkują inni, zwłaszcza w rywalizacjach.

## 1. Zestawy i rankingi

| narzędzie | co mierzy | uwagi |
|---|---|---|
| **TokEval** (Meister, EPFL, COLM 2026; [arXiv 2608.18062](https://arxiv.org/abs/2608.18062), [kod](https://github.com/cimeister/tokenizer-intrinsic-evals)) | 18 miar: kompresja, Rényi, entropia bigramów/trigramów, MorphScore, **dopasowanie cyfr do trójek od prawej**, spójność podziału cyfr, izolacja operatorów, **dopasowanie granic do AST kodu**, fragmentacja identyfikatorów, spójność wcięć, integralność UTF-8, Gini sprawiedliwości językowej + 16 testów zdrowia (osiągalność słownika, round-trip, cyfry, znaki łączące) | **jedyny zestaw zwalidowany treningiem modeli**: 46 tokenizerów × modele 1,27B |
| [Multilingual Tokenizer Leaderboard](https://huggingface.co/spaces/eduagarcia/multilingual-tokenizer-leaderboard) (HF) | fertility, bajty/token, parity (Petrov 2023), odwracalność, UNK, **near-duplicates** (tokeny różniące się tylko wielkością liter/spacją) | 14 języków, w tym **polski** (prawo, teksty piosenek, wiadomości, napisy, sieć, Wikipedia); 18 języków kodu |
| [tokka-bench](https://github.com/bgub/tokka-bench) | bajty/token, unikalne tokeny, fertility, odsetek tokenów kontynuujących słowo | FineWeb-2 + StarCoder, dashboard |
| tokenizer-arena (xu-song), arabic-tokenizers-leaderboard | kompresja, wizualne porównanie | społecznościowe |

## 2. Jak wyglądają rywalizacje

Przykład: [AIRF Multilingual Tokenization Challenge](https://airf.aims.ac.za/community/africa-multilingual-tokenizer-challenge) (6 języków, słownik ≤ 10 000):
- **ukryty zbiór testowy** decyduje o rankingu (publiczny jest tylko walidacyjny);
- wynik = fertility języków docelowych + **kara 100× za tokeny nieznane** + **bariera ochronna** (angielski i francuski nie mogą mieć fertility > 1,15× średniej docelowych, nadwyżka doliczana) + **kara 3× za brak bezstratności**;
- stały budżet słownika, tylko dane organizatora, limit czasu kodowania (5× bazowy).

To ta sama logika co nasza: dev vs test końcowy, warunek „każda domena ≥ 99%” (bariera ochronna), bezstratność, stały rozmiar słownika.

## 3. Co mówi najlepsza dostępna walidacja (TokEval)

- **Rényi (α=2) najlepiej przewiduje BPB modelu** (Spearman −0,80 z FLORES BPB: wyższy Rényi → niższy BPB). Kompresja sama przewiduje słabiej (−0,51), a na MultiBLiMP wcale.
- **Dokładność zadań przewidują tylko miary strukturalne:**
  - dopasowanie cyfr do trójek od prawej → BPB kodu (−0,62);
  - dopasowanie do AST (w praktyce: obsługa nowej linii) → MBPP (+0,61).
- **Szum ziaren 1,27B:** sąsiednie tokenizery w rankingu różnią się zwykle mniej niż jedno SD ziarna. Miary wewnętrzne służą do **odsiewu, nie do wyboru** między bliskimi kandydatami.
- Fragmentacja identyfikatorów w kodzie koreluje z gorszym BPB (+0,53–0,57).

**Co to znaczy dla nas (poprawione 8.12 po recenzji):**
1. **Dopasowanie do AST mamy gorsze niż v8.** To miara, która w TokEval przewiduje MBPP. W naszym pomiarze (sekcja 5): v9 (`1136fd93`) 0,442, v9.1 0,425, v8 0,516. To nasze słabe miejsce. Wcześniej pisaliśmy, że nasze dwie decyzje strukturalne (cyfry po 3 od prawej, czyste nowe linie) to „dokładnie dwie miary, które przewidują zadania”; to było wybiórcze. Cyfry od prawej mamy najlepsze (F1 = 1,00), ale przewidują one BPB kodu, nie MBPP.
2. **Rényi nie jest u nas niezależnym argumentem.** v9.1 podniósł Rényi z 0,468 do 0,509 (α = 2,5, nasz dev v2, skrypt wyboru wariantu). Wcześniej nazwaliśmy to niezależnym argumentem, że +3% kompresji nie jest „pustą” kompresją; wycofujemy to. Na naszych danych Rényi przewidział odwrotnie: tok64k ma Rényi wyższy niż v8 (0,615 vs 0,497; α = 2, TokEval na danych z sekcji 5), a w przesiewie 30M najgorszy BPB na PL.
3. **TokEval sam zaleca miary wewnętrzne do odsiewu**, nie do wyboru między bliskimi kandydatami. v8, v9 i v9.1 to bliscy kandydaci.
4. Wynik 30M (tok64k: najlepsza kompresja PL, najgorszy BPB PL) jest zgodny z tezą „kompresja ≠ jakość”, ale zakłócony: tok64k różni się od reszty naraz korpusem, cyframi, regexem i superwordami.

## 4. Propozycje (w kolejności; wszystko lokalnie, 0 USD, nic nie publikujemy)

1. **Przepuścić nasze tokenizery przez TokEval** (v8, v9, v9.1-64K, v9.1-128K, tok64k, pOnczek, Qwen3, Bielik, LFM): 16 testów zdrowia + 18 miar, na naszych danych PL/EN/kod/matma. To uznany, zewnętrzny zestaw, który na „Wojnach” trudno podważyć, a przy okazji złapie wady, których nie mierzymy (fragmentacja identyfikatorów, izolacja operatorów, przecinanie granic UTF-8, spójność wcięć).
2. **Polska część Multilingual Tokenizer Leaderboard** (6 domen PL: prawo, piosenki, wiadomości, napisy, sieć, Wikipedia) jako **dodatkowy, cudzy test końcowy**. Teksty piosenek i napisy to rejestry, których nie mamy (blisko „polskich promptów”).
3. **Nowa miara do kryterium (przed liczbami):** near-duplicates (np. `Kot`/`kot`/`·kot`) jako sygnał zmarnowanego słownika. Jeśli udział jest wysoki, to dźwignia na 64K (miejsce w słowniku jest ograniczone).
4. **Domeny:** przy 64K domieszki to suma zerowa (dziennik wariantów), więc nowa domena ma sens dopiero przy 128K albo jako zamiana, nie dodatek. Kandydaci z cudzych zestawów: napisy/mowa potoczna (blisko promptów), teksty piosenek.

## 5. Wyniki TokEval na naszych tokenizerach (8.12, lokalnie)

Dane: walidacja TOK-AB PL/EN (po 2,5 MB) + wbudowany zbiór matematyczny TokEval + ~600 plików kodu z naszej walidacji (14 języków).

| | B/tok PL | B/tok EN | Rényi (α = 2) | cyfry F1 | AST pełne | frag. ident. | wcięcia ρ | nieosiągalne |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| v8 | 4,94 | 5,05 | 0,497 | 0,64 | **0,516** | 0,458 | 0,163 | 75 |
| v9 (`1136fd93`) | 5,26 | 5,41 | 0,635 | **1,00** | 0,442 | 0,432 | 0,316 | 0 |
| v9.1-64K | 5,33 | 5,47 | 0,661 | **1,00** | 0,425 | 0,431 | 0,316 | 0 |
| v9.1-128K | 6,12 | 6,05 | 0,620 | **1,00** | 0,379 | **0,396** | **0,324** | 0 |
| tok64k | 5,30 | 5,15 | 0,615 | 0,48 | 0,438 | 0,435 | 0,324 | 0 |
| pOnczek | 5,13 | 5,46 | **0,677** | 0,70 | 0,478 | 0,445 | 0,223 | 83 |

- Testy zdrowia niezależnie potwierdzają nasze liczby martwych tokenów (v8 73+2, pOnczek 83, nasze 0).
- Mocne strony v9: cyfry (jedyne F1 = 1,00), wcięcia (2× v8), identyfikatory.
- **Znane ryzyko:** niższe dopasowanie do granic AST niż v8 (v9 `1136fd93` 0,442, v9.1 0,425 vs v8 0,516; superwordy w linii sklejają elementy składni). W TokEval ta miara przewidywała MBPP. Rozstrzygnie przesiew 150M (IndentationError, MBPP).
- Uwaga do narzędzia: test zdrowia C6 („cyfry”) łączy liczby różnej długości w jedną entropię, więc ostrzega każdy tokenizer; właściwa jest miara `three_digit_boundary_alignment`.
