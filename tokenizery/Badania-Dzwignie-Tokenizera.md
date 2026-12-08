---
typ: notatka badawcza + nitki dialektyczne
temat: "Co ruszyć, żeby tokenizer był lepszy niezależnie od tego, kto go testuje"
data: 2026-12-07
stan: v0.1 (przed liczbami wariantów sw24k/sw32k/agent20/pl2)
---

# Dźwignie tokenizera: research i nitki dialektyczne

> Zapis historyczny z 7–8.12.2026 w starej formie (teza/antyteza). Od 8.12 nowe badania prowadzimy metodą silnego wnioskowania: konkurencyjne wyjaśnienia z prognozami i eksperyment rozstrzygający.
>
> **Errata po recenzji (8.12.2026):** „testy końcowe” z tego zapisu użyliśmy dla kolejnych zwycięzców, więc stały się dev (TK05); „+2,9%” to wynik na naszym dev; „v9” to dwa artefakty: `7cede60c` (wynik 15:13Z, N11) i `1136fd93` (PR #37, baza N13). Lista zmian: [README kursu](README.md).

**Zasada Arka (7.12, 15:01Z):** „Robimy pod kompetencje tokenizera i jego sprawność niezależnie, kto testuje”. Przekładam to na trzy reguły pomiaru, zanim ruszymy jakąkolwiek dźwignię:

1. **Najgorsza domena się liczy.** Raportujemy średnią i **minimum** po domenach i zestawach. Wariant, który podnosi średnią kosztem jednej domeny, nie jest „kompetentniejszy”.
2. **Wiele niezależnych zestawów, wybór na jednym.** Dev = nasz zestaw. Testy końcowe (bench2 Ani, sesje agentów kolegi, odłożone dane Arka) dotykamy raz, dla zwycięzcy.
3. **Miary poza kompresją**, bo sama kompresja da się „wyhodować” (literatura niżej): martwe i niedouczone tokeny, równomierność rozkładu (Rényi), odporność (NFD, granica promptu), na końcu BPB modelu.

## Co mówi literatura (krótko, ze źródłami)

| praca | wynik | co znaczy dla nas |
|---|---|---|
| Liu i in. 2025, *SuperBPE* (arXiv 2503.13423) | superwordy przez spacje: do 33% mniej tokenów przy 200K; 8B od zera **+4,0 pp średnio na 30 zadaniach (MMLU +8,2)** przy tym samym modelu, słowniku i obliczeniach, 27% mniej obliczeń przy inferencji | superwordy (nasza metoda v9) mają dowód na poziomie modelu, a nie tylko kompresji |
| Schmidt i in. 2025, *BoundlessBPE* (arXiv 2504.00178) | pretokenizacja przekrzywia rozkład w stronę całych częstych słów, więc większy słownik daje coraz mniej; łagodzenie granic pretokenów pomaga | to samo zjawisko widzimy przy 64K→128K; argument za superwordami w 128K |
| Schmidt i in. 2024, *Tokenization Is More Than Compression* (EMNLP) | mniej tokenów ≠ lepiej; pretokenizacja ma znaczenie | nie optymalizujemy samej kompresji |
| Zouhar i in. 2023, *Tokenization and the Noiseless Channel* (ACL) | efektywność Rényiego (karze bardzo nierówny rozkład tokenów) koreluje z jakością lepiej niż kompresja | dodajemy Rényi (α=2,5) jako miarę obok B/token |
| Land i Bartolo 2024, *Fishing for Magikarp* (EMNLP) | tokeny niedouczone/nieosiągalne psują zachowanie modelu („glitch tokens”) | bramka 0 martwych tokenów to minimum; warto też liczyć tokeny bardzo rzadkie w korpusie |
| Singh i Strouse 2024, *Tokenization counts* (arXiv 2402.14903) | grupowanie cyfr **od prawej** (R2L) poprawia arytmetykę GPT-3.5/4 przez wyrównanie składników i wyniku | nasze „cyfry po 3 od prawej” mają argument także za arytmetyką, nie tylko za kompresją; do sprawdzenia na modelu |
| Tao i in. 2024 (prawa skalowania słownika) | optymalny słownik rośnie z modelem | rodzina 1B→4B→większe: 128K |
| Lotz i in. 2025, *Beyond Text Compression* (ACL) | 350M przewiduje różnice tokenizerów widoczne przy 2,7B; w ustawieniach wielojęzycznych różnice są trwałe | nasz przesiew ma sens; PL+EN to ustawienie wielojęzyczne |

## Nitki

### N8. Superwordy: więcej (24K/32K) czy dość (16K)?
**Teza.** Więcej superwordów = mniej tokenów, zwłaszcza w JSON i definicjach narzędzi (SuperBPE: zysk rośnie z udziałem superwordów).
**Antyteza.** Każdy superword zabiera miejsce tokenom bazowym; rzadkie superwordy będą niedouczone (Magikarp), a kod traci, bo ma mniej powtarzalnych fraz międzysłownych.
**Test (przed liczbami).** `v9-sw24k`, `v9-sw32k` wobec `v9` (16K): kryterium ze średniej geometrycznej + **minimum domen** + PL ≥ v9 + kod ≥ 98% v8; dodatkowo liczba superwordów użytych < 10 razy na 191 MB korpusu.
**Prognoza.** Agent +3–6%, kod −1–2%, PL ±1%; 24K przejdzie, 32K oblewa kod.

### N9. Źródła polskiego: proporcja czy różnorodność?
**Teza.** tok64k bije v9 na FLORES-pl (+2,4%) przy podobnym udziale PL, bo ma więcej rodzajów polskiego (Wikipedia, prawo, urzędowe, PDF).
**Antyteza.** Różnica może wynikać z regexu i budżetu superwordów, a nie z korpusu (te są prawie takie same, więc mniej prawdopodobne), albo z dopasowania do FLORES (tekst encyklopedyczny jak Wikipedia).
**Test.** `v9-pl2` (te same udziały, dodane źródła PL) **na trzech polskich zestawach naraz**: FLORES-pl, walidacja FineWeb-2 (TOK-AB), Wolne Lektury/Dziennik Ustaw z odłożonych danych Arka. Kompetencja = poprawa na co najmniej 2 z 3 i bez straty > 1% na trzecim.
**Prognoza.** +1–2% na FLORES i Dzienniku, ~0 na FineWeb-2.

### N10. Udział agenta: 15% → 20%?
**Teza.** Definicje narzędzi to ~43% tekstu zapytania agenta; więcej agenta w korpusie = lepsza kompresja tego, co model faktycznie czyta.
**Antyteza.** v9 już bije tokenizer „tylko z trajektorii” o 20% na jego terenie; dalszy udział agenta to malejący zysk i realny koszt dla PL/EN, które są fundamentem jakości modelu.
**Test.** `v9-agent20`; kompetencja tylko jeśli agent rośnie ≥ 3% i żadna inna domena nie traci > 1%.
**Prognoza.** Agent +2%, PL/EN −1%: nie przejdzie.

### N11. Kompresja czy równomierność (Rényi)?
**Teza.** Ważna jest liczba tokenów (koszt, kontekst).
**Antyteza.** Zouhar i in.: przy tej samej kompresji lepszy jest tokenizer o bardziej równomiernym rozkładzie; superwordy mogą robić rozkład bardziej skośny.
**Test.** Rényi (α=2,5) na wszystkich wariantach obok B/token; jeśli wariant wygrywa B/token, a traci Rényi > 1%, oznaczamy go jako ryzykowny przed przesiewem na modelu.

### N12. Cyfry: po 3 od prawej czy pojedynczo?
**Teza (dotychczasowa).** Pojedyncze cyfry są najlepsze dla arytmetyki (memo Ani).
**Antyteza.** Singh i Strouse 2024: **grupy po 3 od prawej** poprawiają arytmetykę, bo wyrównują cyfry składników i wyniku; do tego lepsza kompresja dat, kwot i ID.
**Synteza (robocza).** Cyfry po 3 od prawej są obronne z obu stron; pojedyncze cyfry tracą kompresję bez pewnego zysku. Rozstrzyga test na modelu: zadania arytmetyczne PL/EN w przesiewie 150M (dodać do karty jako miarę pomocniczą).

## Kolejność (proponowana)

1. Dopisać do skryptu wyboru wariantu: minimum domen, Rényi, rzadkie superwordy (bez zmiany kryterium głównego).
2. Zmierzyć `sw24k`, `sw32k`, `agent20` (gotowe za ~10 min), potem `pl2`.
3. Zwycięzca → testy końcowe raz → przesiew na modelu.
4. 128K tym samym przepisem dla zwycięzcy (decyzja rodzinna Arka).

## Wynik (7.12.2026 15:13Z, dev = nasz zestaw)

| wariant | średnia geom. | zmiana vs v9 | warunki |
|---|---:|---:|---|
| v9 (16K superwordów, `7cede60c`) | 4,784 | — | spełnia |
| sw24k | 4,789 | +0,1% | PL < v9 |
| sw32k | 4,789 | +0,1% | PL < v9 |
| agent20 | 4,775 | −0,2% | PL < v9 |
| pl2 | 4,791 | +0,1% | kod 97,96% v8 (< 98%) |

- **N8 (superwordy):** prognoza agent +3–6%, wynik +0,4%. Etap superwordów nasyca się: sw32k ma tylko +543 tokenów ze spacją w środku więcej niż sw24k. **Zamknięte: 16K wystarcza przy 64K.**
- **N9 (źródła PL):** prognoza PL +1–2%, wynik +0,3% na FLORES. **Zamknięte: przy 64K różnorodność źródeł daje mało;** przewaga tok64k na FLORES-pl ma inne źródło (do sprawdzenia: różnice regexu albo dopasowanie korpusu Ani do tekstu encyklopedycznego).
- **N10 (agent 20%):** prognoza „nie przejdzie”, trafiona; zysk agenta +0,1%.
- **N11 (Rényi, α = 2,5, nasz dev v1: PL, EN, kod, agent):** v9 (`7cede60c`) 0,4779 > tok64k 0,4716 > v8 0,4530; warianty w granicach ±0,001. Bez sygnału ostrzegawczego.
- **Wniosek:** przy 64K metoda jest wyciśnięta. Duże dźwignie to rozmiar słownika (128K: +10% średnio) i wynik na modelu (przesiew).
- **N8, hipoteza konkurencyjna (15:14Z):** nasycenie może wynikać z **małej próbki etapu superwordów** (`--stage2-every 4`, ~575 MB), a nie z braku fraz. Test: `v9-s2all` (etap 2 na całej próbce ~2,3 GB), mierzony tym samym kryterium. Jeśli też < 0,5%, N8 zamknięte na dobre. **N8 otwarte do tego wyniku.**

## Wieczór 7.12.2026: kolejne dźwignie (baza `v9-math8-pl30`, dev v2)

### N13. Superwordy przez liczby (pomysł Olka z pOnczka)
**Teza (Olek).** Etap superwordów bez blokady na cyfrach uczy się `HTTP 200`, `Art. 1`, `2026-` i lepiej kompresuje sesje agentów.
**Antyteza (my).** Sklejanie cyfr według kolejności scaleń niszczy cięcie liczb po 3 od prawej (R2L), z którego bierze się argument arytmetyczny (Singh i Strouse 2024).
**Kryterium dopisane przed liczbami:** R2L ≥ 99% na 1 800 losowych liczbach 4–12 cyfr w trzech kontekstach.

| wariant | średnia 6 dev | kod / v8 | R2L | nieosiągalne | werdykt |
|---|---:|---:|---:|---:|---|
| v9-math8-pl30 (PR #37, `1136fd93`) | 4,673 | 98,3% | 100% | 0 | baza |
| `v9-xd` (czysty przepis Olka) | 4,831 (+3,4%) | 100% | **19%** | 0 | odpada na R2L (uczy się całych liczb: `1234567` → `12345|67`) |
| `v9-xd3` (superwordy tylko przez liczby ≤ 3 cyfr po niecyfrze) | 4,813 | 99,8% | 100% | **283** | odpada: tokeny zaczynające się od cyfry (`1,`, `0x`) nie powstaną samodzielnie, bo regex nigdy nie zaczyna kawałka od cyfry |
| **`v9-xd3b`** (jak xd3 + odrzucone superwordy zaczynające się od cyfry) | **4,810 (+2,9%)** | **99,7%** | **100%** | **0** | **zwycięzca** |

**+2,9% to wynik na naszym dev v2.** Na cudzym, zamrożonym teście (KLEJ PL + WikiText, HumanEval, MBPP, GSM8K, BFCL; średnia 10 domen, B/token): v9.1-64K 4,62 vs pOnczek v2 4,58 vs tok64k 4,34.

Testy „końcowe” `v9-xd3b` (wobec bazy; errata: te zestawy były już użyte dla v9, więc to dev): matematyka +8,4%, czat PL +2,9%, czat EN +3,1%, sesje agentów +2,0%. Zgodność z llama.cpp 422/422 (nowy typ `slayer-clean-lines-xd3`). Ramię F w przesiewie 30M (dopisane po starcie; wynik eksploracyjny, po korekcie nierozstrzygnięty wobec v8, TK06).
**Lekcja:** ten sam mechanizm co 75 martwych tokenów w v8: etap uczenia dopuszcza połączenia, których kodowanie nie zrobi. Bramka „0 nieosiągalnych” złapała to od razu.

### N14. Inne rejestry polszczyzny (literatura, urzędowy, rozmowy)
**Teza.** v9 zyskuje dużo na polskim z sieci (FLORES +6,4% vs v8), mało na literaturze (+2,1%) i promptach (+0,7%); korpus PL to prawie sama sieć, więc ~1/4 PL z innych rejestrów to poprawi.
**Kryterium:** literatura i prompty PL ≥ +2%, reszta jak dev v2. **Prognoza:** literatura +3–5%, prompty +1–2%, FLORES −0,5%.
**Wynik `v9-rejestry`:** literatura **+2,8%**, prompty **−0,2%**, PL med −0,9%, FLORES −0,15%. **Odrzucony.** Prognoza promptów chybiona.
**Wniosek:** słaby wynik polskich promptów nie bierze się z braku polskich tekstów (to samo pokazał wariant „bez ogonków”); prompty są krótkie, potoczne, z literówkami.

### N15. Wpadka metodyczna: spalony plik testu końcowego
Plik literatury użyty w kryterium N14 (`pl_wolne_lektury`, 1 500 fragmentów) okazał się **tym samym plikiem co w zestawie odłożonym Arka**. Wolne Lektury w zestawie odłożonym nie są już testem „nieoglądanym”; pozostałe pliki zestawu nietknięte. Reguła na przyszłość: przed pomiarem na nowym pliku sprawdzić jego źródło (repo/plik/wiersze) wobec manifestu zestawu odłożonego.
