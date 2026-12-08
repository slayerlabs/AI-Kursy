---
type: nauka-sparing
title: "Sparing — pytania, na których masz się zagiąć (i po co to wszystko)"
status: szkic
date: 2026-12-07
author: Arkadiusz Słota
---

# 🥊 Sparing: pytania z sali

**Jak używać:** agent zadaje jedno pytanie, Ty odpowiadasz na głos albo piszesz, dopiero potem odsłania klucz. Ocena: (1) jest liczba, (2) jest źródło, (3) jest uczciwe „nie wiemy” tam, gdzie trzeba, (4) **mówisz, po co** to robimy. Pytania idą od łatwych do takich, na których ma się zagiąć.

Każde pytanie ma pole **„Po co?”**: biznesowy albo badawczy powód, który ma paść w odpowiedzi.

---

## Poziom 1 — „po co w ogóle własny tokenizer?”

**1. „Po co budujecie własny tokenizer, skoro są gotowe: Qwen, Llama, Bielik?”**
Po co? Koszt i jakość polskiego oraz agentów.
> 🔑 Ten sam polski tekst: Qwen3 2,92 B/token, Llama 3 2,85, v9 4,77 (bench2 Ani). Czyli w Qwen polski kosztuje ~1,6× więcej tokenów: 1,6× więcej obliczeń w treningu i inferencji i 1,6× mniej polskiego w tym samym kontekście. Gotowe tokenizery są robione pod angielski i chiński. Bielik dobrze tnie polski, ale na sesjach agentów (JSON, identyfikatory) potrzebuje 54–59% więcej tokenów niż tokenizer z agentami (POC kolegi). My potrzebujemy obu naraz.

**2. „Ile realnie oszczędzacie? Podajcie w pieniądzach.”**
Po co? Przełożenie metryki na decyzję.
> 🔑 Liczba tokenów na ten sam tekst wprost przekłada się na obliczenia przy tej samej liczbie bajtów. v9 vs v8 na naszym zestawie: średnio +5,6% bajtów/token (4,784 vs 4,532), czyli ~5% mniej tokenów na ten sam korpus. [SZAC.] Przy przebiegu za ~2 200 USD to ~110 USD; przy kontekście 4 096 ~5% więcej tekstu w oknie. **Ale:** to oszczędność na tokenach, a nie dowód lepszego modelu (pyt. 6).

**3. „Czemu nie wziąć po prostu tokenizera Ani, skoro jest dobry?”**
Po co? Uczciwość wobec cudzej pracy i nasz wkład.
> 🔑 Metodę podziału bierzemy od niej i mówimy to wprost. Różnice: nasz korpus (agent 15% vs 11%), cyfry po 3 zamiast pojedynczo, wybór wariantu kryterium sprzed liczb. Wynik: EN +5%, agent +3%, matematyka +6% (4,064 vs 3,848), czat +3%; PL −2,4% na FLORES. Remis/wygrana zależy od domeny, a rozstrzyga przesiew na modelu.

---

## Poziom 2 — metoda

**4. „Wybraliście wariant, który wygrał na teście. To dopasowanie.”**
Po co? Wiarygodność wyniku.
> 🔑 Kryterium zapisane przed liczbami (skrypt wyboru wariantu: średnia geometryczna domen, 0 martwych, kod ≥ 98% v8, PL ≥ v9, żadna domena < 99% v9). Wybór na dev. Uczciwie: bench2 dla dwóch pierwszych wariantów v9 widzieliśmy przed kryterium, a bench2 i „testy końcowe” uruchamialiśmy dla kolejnych zwycięzców (v9, potem v9-xd3b), więc stały się dev. Od 8.12 test końcowy to zamrożony cudzy zestaw (KLEJ PL + WikiText, HumanEval, MBPP, GSM8K, BFCL) z sumami kontrolnymi, używany raz, a „≥ v9” ma próg max(połowa przedziału bootstrap, 0,5%) zamiast zera (TK05).

**5. „Skąd wiecie, że tekstów testowych nie było w korpusie tokenizera?”**
Po co? Bez tego każda liczba jest podejrzana.
> 🔑 Rozłączność plików (inne shardy niż w manifestach v8/v9/tok64k) + skan 13-gramów. Przykład: w kodzie walidacji 229 z 1 436 segmentów było skażonych (wspólne pliki i licencje z GitHuba), po filtrze 5. Dla korpusu tok64k mamy tylko rozłączność plików (jej korpusu nie budowaliśmy) i mówimy to.

**6. „Kompresja to nie jakość. Skąd wiecie, że model będzie lepszy?”**
Po co? To jest właściwe pytanie, a nie przeszkoda.
> 🔑 **Nie wiemy.** Dlatego przesiew: ten sam tekst w bajtach (11,77 GB) dla wszystkich ramion, BPB na tych samych bajtach walidacji, 3 ziarna, reguły decyzji przed liczbami (karta TOK-AB-01). Wynik 30M po korekcie (Holm): broni się tylko „tok64k gorszy na PL”; v9.1 vs v8 nierozstrzygnięte, więc wybór v9.1 opiera się na kompresji, nie na modelu (TK06). Literatura daje kierunek: SuperBPE (superwordy) +4,0 pp na 30 zadaniach przy 8B; Schmidt i in. 2024 (64 modele): mniej tokenów ≠ lepszy model. Ale to ich modele, nie nasz.

**7. „Różnica 4,78 vs 4,72 to szum.”**
Po co? Rozumienie, co jest szumem, a co nie.
> 🔑 Kompresja jest deterministyczna **dla stałego pliku**: ten sam plik i ten sam tokenizer dają zawsze tę samą liczbę. Ale dev to próbka (np. FLORES), a inna próbka da inną liczbę. Bootstrap na dev v2 (bloki po 100 linii, 2000 prób) daje przedziały ±0,05–0,5%, więc różnice < ~0,3% są nierozstrzygnięte (np. v8 vs v9.1 na kodzie +0,28% [−0,06; +0,61]). Jeszcze większą niepewność daje źródło danych (przewaga domowa): pOnczek v2 vs v9.1 na naszym dev −1,89%, na cudzym teście tylko −0,4…−0,8%. Dlatego próg: max(połowa przedziału bootstrap, 0,5%), a wynik sprawdzamy na zamrożonym cudzym teście.

---

## Poziom 3 — technika (tu masz się zagiąć)

**8. „Wasz regex jest niestandardowy. Czy v9 w ogóle zadziała w llama.cpp?”**
Po co? Model, którego nie da się uruchomić u ludzi, jest bezwartościowy.
> 🔑 To było realne ryzyko i je zamknęliśmy. llama.cpp ma wbudowane typy pretokenizacji; nowego regexu tam nie ma, więc dołączamy łatkę z typem `slayer-clean-lines-d3` (i `-xd3` dla v9.1). Test zgodności HF vs llama.cpp: **422/422 token w token** (13 zbiorów + 200 napisów z cyframi). Bez łatki llama.cpp potnie tekst inaczej niż w treningu.

**9. „Czemu `<tool_call>` nie jest tokenem specjalnym? Tracicie tokeny w każdym wywołaniu.”**
Po co? Bezpieczeństwo wobec oszczędności.
> 🔑 Tracimy kilka tokenów na wywołanie, świadomie. llama.cpp zamienia napis tokenu dodanego w ten token także w **niezaufanym tekście** (np. w treści strony, którą agent czyta), więc ktoś może wstrzyknąć `<tool_call>` i model weźmie to za prawdziwe wywołanie. W teście Ani Qwen3 dał 12/34 trafień. Tokeny sterujące tylko w formie `<|...|>`, którą da się odfiltrować.

**10. „Cyfry po 3? Przecież pojedyncze cyfry są lepsze dla arytmetyki.”**
Po co? Matematyka w modelu.
> 🔑 Nie tak jednoznacznie. Singh i Strouse 2024: grupowanie **od prawej** po 3 poprawia arytmetykę GPT-3.5/4, bo cyfry składników i wyniku się wyrównują. Do tego kompresja: na matematyce v9 4,064 vs tok64k (pojedyncze) 3,848, czyli +5,6%. Na naszym modelu tego nie zmierzyliśmy, to pytanie do przesiewu 150M (zadania arytmetyczne jako miara pomocnicza).

**10b. „pOnczek ma superwordy przez cyfry (`2026-`, `HTTP 200`) i lepiej kompresuje sesje agentów. Czemu wy nie?”**
Po co? Każda dźwignia ma koszt gdzie indziej.
> 🔑 Sprawdzone (1 800 losowych liczb 4–12 cyfr): cięcie zgodne z „po 3 od prawej” ma v9 w **100%**, pOnczek w **19%** (`3201` → `32|01`), v8 w 32%. Wzięliśmy jego pomysł i zrobiliśmy wersję z warunkiem: superwordy przez liczby do 3 cyfr, dłuższe zawsze po 3 od prawej (`v9-xd3b`): **+2,9% średnio na naszym dev, sesje agentów +2%, R2L 100%, 0 martwych tokenów**. Na cudzym, zamrożonym teście (średnia 10 domen): v9.1 4,62 vs pOnczek v2 4,58 vs tok64k 4,34 B/token. Jego wersja wprost dawała na naszym dev +3,4%, ale R2L 19%.

**10c. „Czyli przepis kolegi był lepszy o 0,5 punktu. Czemu go nie bierzecie?”**
Po co? Reguła sprzed liczb wobec wyniku.
> 🔑 Bo warunek (R2L ≥ 99%) zapisaliśmy przed liczbami, z literatury o arytmetyce. Zmiana reguły po zobaczeniu wyniku to dopasowanie do testu. Bierzemy 87% zysku bez kosztu. Jeśli przesiew 150M pokaże, że R2L nie pomaga arytmetyce naszego modelu, wtedy warunek padnie i `v9-xd` wraca do gry.

**11. „Skąd te 75 martwych tokenów w v8 i czemu to ma znaczenie, skoro działało?”**
Po co? Jakość procesu budowy.
> 🔑 Etap superwordów dostał inny podział niż kodowanie: łączył `·don't`, a regex przy kodowaniu tnie przed `'`. Token nie może powstać z tekstu, więc jego wiersz embeddingów nigdy się nie uczy: zmarnowane miejsce w słowniku. W v9 „każdy token koduje się z własnego tekstu = 0” jest bramką builda.

**12. „Polski w NFD (rozłożone ogonki): co wtedy?”**
Po co? Prawdziwe dane bywają brudne.
> 🔑 Tekst NFD (np. skopiowany z PDF-a na Macu) tnie się inaczej, bo `ą` to dwa znaki. Trzymamy ~20% polskich dokumentów korpusu tokenizera także w NFD, więc tokenizer zna te formy; kara ~1,09× tokenów, tak samo w HF i llama.cpp (v8: FLORES-pl NFD +8,7%). Normalizacji NFC w pliku nie dajemy, bo llama.cpp jej nie stosuje: według Ani ten sam tokenizer z normalizacją dał na zdaniu w NFD 23 tokeny w HF i 48 w llama.cpp. Do pamiętania przy pretreningu: trochę NFD w danych, inaczej ~1,5 tys. takich tokenów się nie wytrenuje.

---

## Poziom 4 — strategia (tu zagina się najwięcej osób)

**13. „Czemu 64K? Duże modele używają 128–200K.”**
Po co? Decyzja na lata, dla całej rodziny.
> 🔑 Przesiew rozstrzyga **metodę** przy 64K. Rozmiar to osobna decyzja: dla rodziny 1B → 4B → większy rachunek kosztu na bajt daje dla 128K: 1B +4%, 4B −3%, 11B −6% [SZAC., wzór Ani]. v9-128K: średnio +10% bajtów/token wobec v9-64K, kod +5% wobec v8. Rekomendacja: 128K, decyzja przed modelem 4B.

**14. „Po co jeden tokenizer dla całej rodziny?”**
Po co? Draft, destylacja, rozrost.
> 🔑 Mały model jako draft dla dużego (dekodowanie spekulacyjne) wymaga **tego samego tokenizera**. Destylacja na logitach wymaga wspólnych ID. SlayLiq (LFM3, 125K) i Slayer nie mają wspólnego słownika, więc już dziś tego nie możemy. LFM3 jako rodzinny odpada: polski kosztuje w nim 1,84× więcej tokenów niż w 128K Ani.

**15. „Co, jeśli przesiew pokaże remis?”**
Po co? Gotowość na wynik, który nie potwierdza tezy.
> 🔑 Reguła zapisana przed biegiem: remis na wszystkich domenach = wybór tokenizera po kompresji i higienie słownika (v9 nadal wygrywa: 0 martwych, −5% tokenów), bez testu ~1B. Remis to też wynik: znaczy, że przy tej skali tokenizer nie jest wąskim gardłem jakości.

**16. „Czy nie lepiej po prostu trenować tokenizer na danych agentowych, skoro agent czyta głównie JSON?”**
Po co? Odpowiedź na POC kolegi.
> 🔑 Zmierzone na jego danych (`test_ood`, ten sam formater, kontrola v6 = jego liczby), w **znakach na token** (nie w bajtach): v9-64K 3,92, jego „tylko trajektorie” 3,27, Qwen3 3,24. Mieszany korpus z ~15% agenta daje więcej niż sam agent, bez kary +32% na polskim. Zastrzeżenie: jego tokenizer ma 32K, nasz 64K.
