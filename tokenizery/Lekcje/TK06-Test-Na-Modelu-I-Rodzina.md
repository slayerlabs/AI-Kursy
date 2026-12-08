---
type: nauka-lekcja
id: TK06
title: "Test na modelu (BPB, równe bajty, ziarna) i rodzina słowników 64K/128K"
status: szkic
author: Arkadiusz Słota
date: 2026-12-07
tags: [nauka, tokenizer, bpb, przesiew, rodzina]
format: "nasz przypadek -> reguła; teza na ławie; mini-sprawdzenie; zadanie; sparing; klucz"
---

# TK06 — Test na modelu i rodzina słowników

> **Erraty po recenzji (8.12.2026):** porcja 3b ma nowy werdykt przesiewu 30M (przedziały ufności i korekta Holma), dopisaliśmy ograniczenia 30M i nowy plan 150M. „v9” bez hasha oznacza tu rodzinę przepisów; przy liczbach podajemy hash: `7cede60c` (ramię C przesiewu 30M) albo `1136fd93` (PR #37). Lista zmian: [README kursu](../README.md).

**Po co ta lekcja:** kompresja to obietnica, a model to dowód. Musisz umieć wyjaśnić, jak uczciwie porównać modele z różnymi tokenizerami i dlaczego decyzja o rozmiarze słownika to decyzja dla całej rodziny modeli na lata.

## 📖 Porcja 1 — czemu nie porównujemy straty na token

Strata modelu (loss) jest liczona **na token**. Tokenizer, który tnie drobniej, ma więcej łatwych tokenów (np. ogonek po literze), więc ma **niższą stratę na token**, nawet jeśli model jest gorszy.

Przykład z Twojego testu A/B (`SlayerLab/TokenizerTest-32m-A/B`): ramię B tnie drobniej i ma niższe bity na token (4,395 vs 4,668), a mimo to **gorsze bity na bajt**.

**BPB (bity na bajt)** = suma −log₂ p(token) po wszystkich tokenach tekstu / liczba bajtów UTF-8 tego tekstu. Te same bajty dla każdego tokenizera, więc liczba jest porównywalna.

✅ Sprawdzenie: dlaczego „niższa strata” nie znaczy „lepszy model”, gdy tokenizery są różne?

## 📖 Porcja 2 — przepis uczciwego porównania (karta TOK-AB-01)

1. **Ten sam tekst w bajtach** dla wszystkich ramion (11,77 GB, jedna kolejność). Tokenizer z lepszą kompresją robi więc mniej kroków, czyli mniej obliczeń, i to **raportujemy osobno** (porównanie przy równych FLOP).
2. **Ten sam model, przepis i ziarna.** Etap 1a: przepis Glint 32M z Twojego testu (15 warstw, d=384, kontekst 1024, Muon). Wszystkie ramiona mają 64K tokenów, więc tablica embeddingów jest identyczna.
3. **BPB na tych samych bajtach walidacji**, rozłącznej z korpusami (TK05), osobno PL, EN, kod, agent.
4. **3 ziarna na ramię.** Szum = rozrzut BPB między ziarnami v8. Wygrana na domenie: różnica > max(2 × SD ziaren, 0,5%).
5. **Reguły przed liczbami**, w tym: remis wszędzie = wybór po kompresji i higienie, bez testu ~1B.

Ramiona z karty: v7 (`3bfc3ad8`), v8 (`42fd6800`), v9 (`7cede60c`), tok64k (`a50a17c0`). 12 biegów na 8× RTX 4090, start 15:56Z 7.12, komplet ok. 01:00Z. Wieczorem 7.12, już po starcie, dopisaliśmy ramię F: v9.1 (`1088a860`), poza kartą; razem 15 biegów.

Twój wcześniejszy test (38,9M, 1 ziarno): A lepsze od B o 0,37% BPB na walidacji i 0,94% na odłożonym W, różnica stała od ~4 mld bajtów. Z jednym ziarnem nie wiadomo było, czy to więcej niż szum; teraz będzie wiadomo.

## 📖 Porcja 3 — jaka skala wystarczy

- **10M nie wystarczy:** przy 64K i szerokości 256 sama tablica embeddingów ma 16,8M parametrów, więc model byłby prawie samym słownikiem. **Ten sam zarzut częściowo dotyczy 30M:** przy szerokości 384 embeddingi to 65 536 × 384 = 25,2M parametrów z 32–39M, czyli nadal ~2/3 modelu. Adresuje to dopiero etap 150M, liczony bez embeddingów.
- **Literatura:** Schmidt i in. 2024: 54 modele po 350M (+ 1,3B i 2,4B); Lotz i in. 2025: 350M przewiduje istotne różnice tokenizerów widoczne przy 2,7B, a w ustawieniach wielojęzycznych (nasz przypadek) różnice są trwałe.
- **Kod przy małej skali „leży na podłodze”:** efekty czystego podziału (MBPP, błędy wcięć) widać dopiero ~1B. Dlatego w etapie 1a decydują tylko PL i EN; kod raportujemy bez decyzji. Etap 1b (150M) i ewentualnie ~1B tylko po sygnale.

## 📖 Porcja 3b — wynik przesiewu 30M (7–8.12.2026, 3 ziarna, po korekcie z 8.12)

> **Errata (8.12.2026).** Pierwsza wersja tej porcji ogłaszała v9.1 zwycięzcą: „wygrana” na EN (−0,59% przy progu 0,5%) i „do testu 150M: tak”. Ten werdykt wycofujemy. Przeliczyliśmy wynik z 95% przedziałami ufności (test Welcha) i korektą Holma na 8 porównań wobec v8.

15 biegów, różnica BPB wobec v8 (mniej = lepiej), [95% przedział ufności], p po korekcie Holma:

| ramię (vs v8) | PL: Δ BPB [95% CI] | PL: p_Holm | EN: Δ BPB [95% CI] | EN: p_Holm |
|---|---:|---:|---:|---:|
| v9.1 (`1088a860`), **ramię eksploracyjne** | −0,11% [−0,51; +0,29] | 1,00 | −0,59% [−1,07; −0,11] | 0,16 |
| v9 (`7cede60c`) | +0,16% [−0,30; +0,63] | 1,00 | −0,38% [−0,92; +0,15] | 0,48 |
| v7 | +0,10% [−0,32; +0,52] | 1,00 | −0,94% [−1,49; −0,39] | 0,12 |
| tok64k | **+1,24% [+0,84; +1,64]** | **0,01** | +0,03% [−0,44; +0,50] | 1,00 |

Bezpośrednio v9.1 vs v9 (`7cede60c`): PL −0,27% [−0,57; +0,03], EN −0,21% [−0,63; +0,21]. Brak różnicy.

![Przesiew 30M: różnica BPB wobec v8 z 95% przedziałami ufności i p po korekcie Holma; broni się tylko przegrana tok64k na PL](../img/przesiew-30m-holm.png)

**v9.1 to ramię eksploracyjne.** Karta TOK-AB-01 miała 4 ramiona i 12 biegów. v9.1 (ramię F) dopisaliśmy po starcie, więc jego wynik nie jest testem karty, tylko eksploracją.

**Werdykt po korekcie:** broni się tylko „tok64k gorszy na PL”. v9.1 vs v8 i v9.1 vs v9 są nierozstrzygnięte. Wybór v9.1 opiera się na kompresji, nie na modelu.

Kroki treningu na tych samych bajtach (bez zmian): v9.1 77 840 (−5,4% wobec v8), v7 86 440 (+5,0%), v9 (`7cede60c`) 79 590 (−3,3%), tok64k 81 190 (−1,4%).

**Ograniczenia.**
- Model 30M to w dużej części słownik: embeddingi 65 536 × 384 = 25,2M parametrów z 32–39M.
- Przeniesienie wniosków na duże modele nie jest pokazane: Lotz i in. przenoszą wnioski z 350M na 2,7B, a nie z 30M.
- Próg z karty liczymy z SD 3 ziaren, czyli z 2 stopni swobody. Sam próg jest więc bardzo niepewny.

Cztery lekcje:
1. **Kompresja ≠ jakość: zgodne z literaturą, ale u nas zakłócone.** Schmidt i in. 2024 (*Tokenization Is More Than Compression*, 64 modele, [arXiv 2402.18376](https://arxiv.org/abs/2402.18376)) pokazują, że mniej tokenów nie daje samo z siebie lepszego modelu. Jest też kontrprzykład: Goldman i in. 2024 ([arXiv 2403.06265](https://arxiv.org/abs/2403.06265)) znajdują związek kompresji z wynikami modeli. Nasz kontrast: tok64k ma najlepszą kompresję polskiego na dev, a model z nim ma najgorszy BPB na polskim (jedyny wynik, który przeżył korektę). To jest zgodne z literaturą, ale zakłócone: tok64k różni się od reszty naraz korpusem, cyframi, regexem i superwordami, więc nie wiemy, która z tych różnic działa.
2. **Równe bajty to nie równe obliczenia.** Lepiej kompresujący tokenizer robi mniej kroków na ten sam tekst (v9 `7cede60c` o 8,6% mniej niż v7). Remis w BPB przy mniejszej liczbie kroków to więc zysk obliczeniowy. Dlatego w karcie jest miara pomocnicza: BPB przy równych FLOP.
3. **Reguły czyta się z karty, nie z pamięci.** Dwa błędy pierwszej interpretacji (po 2 ziarnach), oba poprawione publicznie w ciągu 25 minut: (a) próg trzeba liczyć z rozrzutu każdej domeny osobno (na agencie 2·SD ≈ 1,1%, więc −0,70% to remis); (b) w etapie 1a decydują **tylko PL i EN**. Od tej pory werdykt liczy skrypt oceny z regułami karty testu. Trzeci błąd wskazała recenzja: brak przedziałów ufności i korekty na wiele porównań (patrz errata wyżej).
4. **„Na progu” to nie wynik.** Po 2 ziarnach v9 (`7cede60c`) miał na EN −0,50% przy progu 0,5%; po 3 ziarnach −0,38%, czyli remis. Gdyby wtedy ogłosić „wygraną”, trzeba by ją cofać. Stąd wynik „nierozstrzygnięte” w regule decyzji (więcej ziaren albo skala, nie interpretacja). **Ta sama zasada dotyczy v9.1:** na EN miał −0,59% przy progu 0,5%, czyli też „na progu”. Wcześniej kurs tej zasady do v9.1 nie zastosował i ogłosił wygraną; po korekcie to wynik nierozstrzygnięty (p_Holm = 0,16).

**Plan 150M (preregistracja, 8.12.2026).** Ramiona: v9.1 (`1088a860`), PR #37 (`1136fd93`), v8, v7. Para v9.1 vs PR #37 ma ten sam korpus i te same proporcje i różni się tylko regexem, więc izoluje efekt superwordów przez liczby. Stary v9 (`7cede60c`) różni się od v9.1 trzema rzeczami naraz, więc takie porównanie niczego by nie wyizolowało.

✅ Sprawdzenie: dlaczego „v9 (`7cede60c`) ma remis w BPB” to i tak argument za v9, a dlaczego to samo zdanie o v9.1 nie dowodzi, że v9.1 jest lepszy od v9?

## 📖 Porcja 4 — rodzina słowników: dlaczego 128K dla 1B → 4B → większy

Koszt treningu na bajt (wzór Ani): (2·N + 2·d·V) FLOP na token / bajty na token. N = parametry bez embeddingów, d = szerokość, V = słownik. Bajty na token z bench2 Ani: 64K = 4,73, 128K = 5,14 (średnia geometryczna). [SZAC.]

| model (szerokość) | embeddingi 64K | embeddingi 128K | koszt na bajt: 128K vs 64K |
|---|---:|---:|---:|
| 1B (2048) | 134M | 268M | **+4,1%** |
| 4B (3072) | 201M | 403M | **−3,2%** |
| 11B (4096) | 268M | 537M | **−5,6%** |

Zmierzone (nasz dev): v9-128K (przepis `7cede60c`) średnio **+10%** bajtów/token wobec v9-64K (`7cede60c`); kod 3,92 vs v8 3,72 B/token (**+5%**), czyli w 128K znika jedyna słabość v9.

**Dlaczego jeden tokenizer dla rodziny:**
- **draft / dekodowanie spekulacyjne:** mały model proponuje kilka tokenów, duży sprawdza; wymaga **tego samego tokenizera** (słownik zagnieżdżony nie wystarczy, bo duży tnie ten sam tekst dłuższymi tokenami);
- **destylacja na logitach:** wymaga wspólnych ID;
- **wspólne dane i potoki**, rozrost modelu bez przeszczepu słownika (Remek: przeszczep da się zrobić, ale nie polecam).

Stan dziś: SlayLiq (LFM3, 125K) i Slayer (v6/v8) nie mają wspólnego słownika. LFM3 jako rodzinny odpada: polski 3,33 B/token vs 6,12 w 128K Ani, czyli **1,84× więcej tokenów**.

## 🔁 Hipoteza na ławie

**Hipoteza:** „Wybierzmy tokenizer, który daje najlepszy wynik na naszym 1B, i tyle.”
Podważ.

> 🔑 Klucz: (1) optimum dla 1B (64K) nie jest optimum dla 4B i większych (128K tańszy na bajt od ~4B); (2) zmiana tokenizera później = przeszczep albo trening od nowa; (3) draft i destylacja wymagają tego samego tokenizera w całej rodzinie; (4) przesiew 30M/150M rozstrzyga metodę cięcia, nie rozmiar, bo mały model zawsze woli mały słownik. Wniosek: metoda z przesiewu, rozmiar z rachunku dla rodziny; decyzja przed startem modelu 4B. Co by to obaliło: przy 4B koszt na bajt 128K wyższy niż 64K w rzeczywistym pomiarze tempa.

## 🧪 Zadanie

Policz sam z wzoru koszt na bajt dla modelu 3,5B (d = 3072, N ≈ 3,3 mld) przy 64K i 128K. Przewidź znak różnicy przed liczeniem.

## 🥊 Sparing

1. „Wasz przesiew na 30M to zabawka. Co on niby udowodni?”
2. „Czemu nie porównujecie straty, jak wszyscy?”
3. „Po co 128K dla modelu 1B, skoro płaci więcej?”
4. „Czy obecny Slayer1B może być draftem dla nowego 4B?”

> 🔑 (1) Etap 1a rozstrzyga PL i EN (BPB, 3 ziarna, te same bajty) i jest zestawialny 1:1 z wcześniejszym testem A/B; kodu nie rozstrzyga i mówimy to. Po korekcie (Holm) rozstrzygnął tylko „tok64k gorszy na PL”. Ograniczenia mówimy sami: embeddingi to 25,2M z 32–39M parametrów, a Lotz i in. przenoszą wnioski z 350M, nie z 30M; dlatego 150M bez embeddingów. (2) Strata na token zależy od tego, jak drobno tnie tokenizer (Twój test: B niższe bity na token, gorsze bity na bajt); porównujemy BPB na tych samych bajtach. (3) Bo 1B jest jednym z członków rodziny: 1B płaci ~4%, 4B zyskuje ~3%, 11B ~6%, a draft i destylacja wymagają wspólnego tokenizera. (4) Nie: ma tokenizer v6 32K; draftem może być nowy 1B na tokenizerze rodzinnym, np. destylowany z 4B.
