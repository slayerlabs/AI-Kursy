# Wojny tokenizerów: ściąga przed debatą (stan na 7.12.2026)

Stan na 7.12.2026, 15:50; **sekcja 2b dopisana 21:15** (v9.1 = `v9-xd3b`, wieczór). Wszystkie liczby z naszych pomiarów. Co jest szacunkiem, jest oznaczone.

## 1. Teza w trzech zdaniach

1. **Slayer v9 = czysty podział tekstu + superwordy w obrębie linii + cyfry grupami po 3, uczony na naszym korpusie** (udziały bajtów: PL 30% / EN 28% / kod 23% / matematyka 4% / agent 15%; tok64k Ani ma agenta 11%). Metodę podziału wzięliśmy od Ani (tok64k), korpus i wybór wariantu są nasze.
2. Na **czterech niezależnych zestawach** (nasz, bench2 Ani, sesje agentów kolegi, odłożone dane Arka) v9 koduje tekst oszczędniej niż v8 i zwykle niż tok64k, i nie ma ani jednego martwego tokenu.
3. **To kompresja, a nie jeszcze jakość modelu.** Jakość rozstrzyga przesiew na małych modelach (Glint 32M, potem 150M), który właśnie rusza.

## 2. Liczby do pokazania (bajty albo znaki na token, więcej = lepiej)

**Nasz zestaw** (FLORES PL/EN, 10 języków kodu, 4 pliki agentowe; skrypt wyboru wariantu):

| tokenizer | PL | EN | kod | agent | średnia | martwe tokeny |
|---|---:|---:|---:|---:|---:|---:|
| v8 | 4,99 | 5,22 | **3,72** | 4,35 | 4,53 | 75 |
| tok64k (Ania) | **5,38** | 5,28 | 3,66 | 4,76 | 4,72 | 0 |
| **v9-64K** | 5,25 | **5,55** | 3,65 | **4,92** | **4,78** | **0** |
| v9-128K | 6,04 | 6,14 | 3,92 | 5,31 | 5,27 | 0 |

**Teren przeciwnika: sesje agentów kolegi** (`gangel/agent-sbx-slayer-tool-calling`, test_ood, renderowane `chatfmt` Slayera; skrypt pomiaru sesji):

| tokenizer | znaki/token |
|---|---:|
| Slayer1B v6 (kontrola, zgodna z jego POC) | 2,89 |
| jego „tylko trajektorie” 32K | 3,27 |
| Qwen3 152K | 3,24 |
| v8 | 3,42 |
| **v9-64K** | **3,92 (+20% vs jego)** |
| v9-128K | 4,22 |

**Na ich tablicy „CEL (PL/EN/kod)”** prowadzi tok64k 4,370 przed v8 4,334 (różnica 0,8%); **v9 jeszcze tam nie wpisany**. Na naszym zestawie w tym samym układzie (średnia PL/EN/kod): v9 4,82, tok64k 4,78, v8 4,64 [liczone przez nas; ich zestaw jest inny, porównujemy tylko kolejność].

## 2b. v9.1 na czwartek (wieczór 7.12; publikacja dopiero w czwartek)

**Co nowego:** superwordy łączą słowa także przez **krótkie liczby po niecyfrze** (`HTTP 200`, `Art. 1`), a liczby 4+ cyfr dalej tniemy **po 3 od prawej** (100% zgodności). Pomysł z pOnczka (Olek), z naszym warunkiem, żeby nie zepsuć cyfr. Jedna łatka trenera daje 64K i 128K, oba odtworzone bit w bit, a llama.cpp tnie token w token jak Hugging Face (422/422).

Zestaw dev v2 (6 domen; średnia geometryczna):

| tokenizer | PL | EN | kod | agent | matma | czat | **średnia** | sesje agentów |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| v8 | 4,99 | 5,22 | 3,72 | 4,35 | 3,89 | 4,77 | 4,46 | 3,42 |
| v9 (PR #37) | 5,26 | 5,51 | 3,66 | 4,95 | 4,15 | 4,79 | 4,67 | 3,94 |
| pOnczek-64K (Olek) | — | — | — | — | — | — | 4,65 | **4,19** |
| **v9.1-64K** | 5,29 | 5,56 | **3,71** | **5,16** | **4,46** | **4,93** | **4,81 (+2,9%)** | 4,02 |
| v9-128K | 6,04 | 6,14 | 3,92 | 5,31 | 4,36 | 5,26 | 5,10 | 4,22 |
| **v9.1-128K** | **6,10** | **6,17** | **3,99** | **5,62** | **4,84** | **5,45** | **5,30 (+3,9%)** | **4,36** |

Testy końcowe (raz, tylko dla zwycięzców): v9.1-64K vs v9: matma +8,4%, czat PL +2,9%, czat EN +3,1%; v9.1-128K vs v9-128K: matma +12,1%, czat PL +3,4%, czat EN +3,9%.
**Uczciwie o pOnczku:** na sesjach agentów (jego teren) v9.1-64K jest **−4%** za nim, a na plikach konfiguracyjnych i logach −4%. Za to ma 0 martwych tokenów (on 83) i cięcie liczb 100% (on 19%). v9.1-128K wyprzedza go na sesjach (+4%).
**Czego próbowaliśmy i nie zadziałało (22 warianty w jeden dzień, wszystkie z kryterium sprzed liczb; dziennik wariantów):** więcej i dłuższe superwordy, domieszki PL (literatura, urzędowy, rozmowy, bez ogonków), łacina, struktura przy 64K. Przy 64K domieszki to suma zerowa; działa tylko lepszy podział tekstu.
**Tokenizery dużych modeli ogólnych** (ten sam zestaw dev, średnia z 6 domen; PL w nawiasie): PLLuM 8B / Llama 3 (128K) 3,98 (PL 2,92), LFM3 (~125K) 3,98 (3,33), Qwen3 (151K) 3,94 (3,08), Gemma 3 (262K) 3,90 (3,65), wobec **v9.1-64K 4,81 (5,29)** i **v9.1-128K 5,30 (6,10)**. Na polskim są słabsze o 31–45% (Gemma 31%, Qwen3 42%, PLLuM 45%) mimo 2–4× większego słownika; na angielskim i kodzie blisko. Bielik v3 (SentencePiece) wymaga osobnej metody liczenia, więc go tu nie ma.
**Kontrola przewagi domowej (cudzy polski zestaw KLEJ: tweety, opinie, wiadomości, pytania Wiki; 8.12):** tok64k 4,82, **v9.1-64K 4,79**, pOnczek 4,75, v8 4,61; przy 128K v9.1 5,40 vs tok128k 5,39. **Na polskim to remis z najlepszymi polskimi tokenizerami** (różnice ≤ 1,5%); średnią na naszym dev wygrywamy dzięki angielskiemu, agentom i matematyce. Duże modele ogólne zostają w tyle o 26–39% także tutaj (Gemma 26%, Qwen3 37%, PLLuM 39%; specjalizacja, nie metoda). Prognoza była zapisana przed liczbami i się sprawdziła.
**Cudze zestawy poza polskim (WikiText EN, HumanEval, MBPP, GSM8K, BFCL agent; 8.12):** pOnczek 4,46, **v9.1-64K 4,45** (remis), tok64k 3,91, v8 3,72; 128K: v9.1 4,80 vs tok128k 4,14. pOnczek wygrywa agenta BFCL (+9%: szkielet JSON `role": "` w jednym tokenie, częściowo zapamiętane opisy API, czyli też przewaga domowa), my kod MBPP i matmę. Przewaga nad dużymi modelami poza polskim pochodzi z superwordów przez spacje i cyfr po trzy, czyli z innej jednostki liczenia. **Wersja na czwartek:** przy 64K czołówka razem z pOnczkiem; od tok64k lepsi poza polskim, na polskim remis.
**Czy da się wycisnąć więcej przy 64K (8.12, wszystkie z prognozą przed liczbami):** sztuczki regexu (nowa linia z interpunkcją/wcięciem, klucze JSON) wycofane przed budową, bo badania pokazują szkodę dla modelu (Meister 2026: MBPP 0,086 vs 0,230; DOMINO: −11 pp); wymiana rzadkich tokenów +0,25% (próg +0,5%, odrzucona). **Ta sama próbka 30 MB, dev v2, średnia B/token: nasz przepis 4,71 > Length-MAX 4,43 > zwykłe BPE 3,91** (Length-MAX +13,3% nad zwykłym BPE, czyli wynik z ich pracy się powtarza; nasz przepis +6,3% nad Length-MAX, +20,4% nad zwykłym BPE). Zastrzeżenia: Length-MAX na ustawieniach domyślnych; zwykłe BPE tnie cyfry pojedynczo. Literatura 2023–2026: brak metody z ≥ 5% wobec bazy z regexem GPT-4o i superwordami. Odtworzenie v9.1 bit w bit na innej maszynie: potwierdzone.

## 3. Dlaczego to ma prawo działać (mechanizmy)

| element | co robi | dlaczego pomaga |
|---|---|---|
| **czysty podział** | znak nowej linii nigdy nie skleja się z interpunkcją ani z wcięciem | model nie musi zgadywać „połówek” linii; ablacje z literatury (memo Ani) łączą sklejanie `\n`+wcięcie z błędami wcięć w generowanym kodzie |
| **superwordy w linii** | tokeny łączące kilka słów z interpunkcją i spacjami, ale nigdy przez nową linię | częste frazy i szablony JSON (`": {"type": "`) to jeden token, stąd duży zysk na agencie |
| **cyfry po 3** | liczby dzielone od prawej po 3 cyfry | krótsze sekwencje dla dat, kwot, ID; koszt: arytmetyka (pojedyncze cyfry są w literaturze lepsze), więc to świadomy wybór |
| **0 martwych tokenów** | każdy token da się zakodować z jego własnego tekstu | v8 miał 75 tokenów nieosiągalnych (skróty z apostrofem): zmarnowane wiersze tablicy embeddingów; w v9 jest to bramka builda |
| **miks z ~15% agenta** | definicje narzędzi, wywołania, wyniki w docelowym formacie | w sesji agenta definicje narzędzi to ~43% tekstu zapytania, a zwykły tekst ~5% (dane kolegi) |

## 4. Pytania, którymi nas zaatakują (i odpowiedzi)

| pytanie | odpowiedź |
|---|---|
| „Kompresja to nie jakość.” | Zgoda. Dlatego przesiew na modelach: ten sam tekst w bajtach, BPB na tych samych bajtach, 3 ziarna, progi zapisane przed liczbami (karta TOK-AB-01). |
| „Wybraliście wariant, który wygrał na teście.” | Kryterium (średnia geometryczna z 4 domen, 0 martwych tokenów, kod ≥ 98% v8) zapisaliśmy **przed** liczbami nowych wariantów; bench2 Ani liczony tylko dla zwycięzcy jako kontrola (dla dwóch pierwszych wariantów widzieliśmy go wcześniej i mówimy to wprost). |
| „Test na danych z korpusu.” | Walidacja rozłączna na poziomie plików z korpusami v8/v9/tok64k + skan 13-gramów (kod: z 229 skażonych segmentów zostało 5 po filtrze). |
| „v9 to kopia tok64k.” | Metoda podziału tak (i mówimy to); różnice: korpus, cyfry, wybór wariantu. Wynik: EN +5%, agent +3%, PL −2,4% wobec tok64k. |
| „Dlaczego nie 128K?” | Dla rodziny 1B → 4B → większe rekomendujemy 128K (rachunek: 1B +4% kosztu na bajt, 4B −3%, 11B −6%); przesiew rozstrzyga **metodę** przy 64K, rozmiar to osobna decyzja przed 4B. |
| „Kod gorszy niż v8.” | v9: −1,7%. **v9.1-64K: 99,7% v8**, czyli praktycznie remis; w 128K kod jest **+7%** wobec v8. |
| „Olek ma superwordy przez cyfry i lepiej kompresuje. Czemu nie?” | Wzięliśmy pomysł, ale z warunkiem: jego wersja wprost daje +3,4%, ale tnie liczby po 3 od prawej tylko w 19% (`1234567` → `12345|67`). Nasza wersja bierze 87% zysku przy 100% zgodności. Warunek zapisaliśmy przed liczbami, z literatury o arytmetyce (Singh i Strouse 2024). |
| „Tokeny `<tool_call>` jako specjalne oszczędzą tokeny.” | Tak, ale llama.cpp zamienia napis tokenu dodanego w token także w niezaufanym tekście, czyli otwiera drogę do wstrzyknięć. Świadomy kompromis (decyzja o tokenach specjalnych, TK04). |
| „Mały model nic nie pokaże.” | Wszystkie ramiona mają 64K, więc tablica embeddingów jest identyczna; przepis Glint 32M daje wynik zestawialny z wcześniejszym testem Arka (0,4–0,9% różnicy BPB). Kodu przy tej skali nie rozstrzygamy i mówimy to. |

## 5. Czego nie wiemy (powiedzieć sami, zanim zapytają)

- **Przesiew 30M (3 ziarna, 8.12):** v9.1 wygrywa z v8 na EN (−0,59% BPB), remisuje na PL (−0,11%), nie jest gorszy w żadnej domenie i potrzebuje 5,4% mniej kroków; v7 wygrywa na EN (−0,94%), ale przegrywa na kodzie (+1,16%); v9 (PR #37) same remisy; tok64k przegrywa na PL (+1,24%). **Nie wiemy jeszcze**, czy to się utrzyma przy 150M (test v9.1 / v7 / v8 przed nami).
- Porównania 32K vs 32K z tokenizerem „tylko trajektorie” nie ma (nasze są większe).
- Cyfry po 3 vs pojedynczo: wybór kompresja vs arytmetyka nie jest zmierzony na modelu.
- **Zewnętrzny zestaw TokEval (EPFL, COLM 2026)** potwierdza nasze mocne strony (cyfry od prawej: jedyne F1 = 1,00; wcięcia 2× lepsze niż v8; 0 martwych), ale pokazuje też **niższe dopasowanie tokenów do granic składni kodu (AST) niż v8** (0,43 vs 0,52), bo superwordy sklejają elementy składni. W TokEval ta miara przewidywała MBPP. Nie wiemy, czy wygra lepsza obsługa nowych linii, czy to; rozstrzyga przesiew 150M.
- Rozmiar słownika rodziny (64K vs 128K) to rachunek i literatura, nie pomiar.

## 6. Plan sesji przygotowawczej (ok. 45 min)

1. 10 min: jak działa BPE, regex podziału i superwordy (na żywo: jedno wywołanie narzędzia cięte przez v8, tok64k, v9).
2. 10 min: jak mierzymy (B/token, martwe tokeny, round-trip, rozłączność, skan 13-gramów) i dlaczego „kompresja ≠ jakość”.
3. 10 min: przesiew na modelu: BPB na tych samych bajtach, równe bajty, ziarna, reguły decyzji.
4. 15 min: sparing: prowadzący zadaje pytania z sekcji 4, uczestnik odpowiada.
