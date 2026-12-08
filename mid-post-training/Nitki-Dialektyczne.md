---
type: nauka-nitki
title: "Nitki dialektyczne kursu Mid- i post-training"
status: szkic
author: Arkadiusz Słota
date: 2026-12-06
tags: [nauka, mid-training, post-training, dialektyka, bramki]
---

# Nitki dialektyczne

Każda nitka: **Teza ↔ Antyteza (steelman) → Synteza ze zmienną kontekstową i kryterium obalenia**, plus stan czterech bramek (0 definicje · 1 rozumienie · 2 pomiar · 3 rama). Fakty mają odnośnik do `Zrodla.md` (źródło, sekcja/tabela). Bramka 2 jest zamknięta tylko wtedy, gdy mamy **własny pomiar** na naszym modelu; samo źródło zewnętrzne to „kierunek”.

| # | Teza | Synteza (skrót) | Lekcja | Eksperyment |
|---|---|---|---|---|
| N1 | Wiedza powstaje w pretreningu, post-trening uczy tylko formy | Zależy od budżetu tokenów etapu i od tego, czy wynik da się sprawdzić | MP01, MP03 | A/B/C/D na 1/3/10 mln tok. |
| N2 | Wygaszanie lr daje większość zysku na końcu pretreningu | Rozdziela je gałąź kontrolna: to samo wygaszanie na starych i na nowych danych | MP02 | MP02-E1 (wygaszanie vs stały lr) |
| N3 | DPO wystarczy, RL jest zbędny | RL pomaga na zadaniach weryfikowalnych i po DPO; zysk zależy od siły startu | MP04, MP05 | mały DPO, potem GRPO |
| N4 | Mały model (1–2B) lepiej uczyć destylacją niż RL | Dla 8B destylacja wygrywa kosztem i wynikiem; dla 1–2B brak porównania z pełnym przepisem | MP05 | GRPO vs SFT na odpowiedziach nauczyciela |
| N5 | Wystarczy mierzyć na tych evalach, na których się wybiera | Bez części niewidzianej wynik jest zawyżony | MP06 | podział dev / niewidziane |

---

## N1 — „Wiedza powstaje w pretreningu, post-trening uczy tylko formy”

**Teza.** Model 65B dostrojony na 1 000 starannie dobranych przykładach dobrze uczy się formatów odpowiedzi; autorzy wnioskują, że prawie cała wiedza pochodzi z pretreningu (LIMA, abstrakt).

**Antyteza (steelman).**
1. Mid-training 50 mld tokenów podnosi OLMo 2 1B z średniej 31,9 do 43,7, w tym MMLU 26,9 → 44,3 i GSM8K 3,3 → 43,8 (OLMo 2, Tabela 9, sprawdzone w tekście). To etap po głównym pretreningu i daje skok większy niż wiele miesięcy pretreningu.
2. Dla 1B etapy SFT → DPO → RLVR podnoszą średnią 36,9 → 40,6 → 42,7 (OLMo 2, Tabela 16): zmienia się nie tylko forma, ale wyniki na zadaniach z matematyki.
3. Destylacja on-policy podnosi pass@64 na AIME’24 (90,0 → 93,3), czego RL nie robi (Qwen3, Tabela 21, model 8B). Przynajmniej część „umiejętności” przechodzi z nauczyciela w post-treningu.

**Synteza.** Granica nie leży między „pretreningiem” a „post-treningiem”, tylko w **budżecie tokenów etapu i rodzaju sygnału**. Mało przykładów (tysiące, miliony tokenów) zmienia głównie formę; dziesiątki miliardów tokenów albo sygnał z weryfikacji i z nauczyciela zmieniają też wyniki na zadaniach.

**Kryterium obalenia (dla nas).** Krótki SFT na pytaniach z literą A/B/C/D (1 / 3 / 10 mln tokenów) na checkpoincie Slayer/SlayLiq. Jeśli trafność „po literze” na MMLU-PL i Belebele-PL wyrośnie do poziomu trafności „po całej odpowiedzi” (cloze), a trafność cloze się nie zmieni, to SFT nauczył formy, nie wiedzy (teza się broni). Jeśli wzrośnie też cloze o więcej niż szum (próg z n przykładów), teza jest za mocna.

**Bramki.** 0 ✅ terminy zdefiniowane („forma” = format odpowiedzi, „wiedza” = trafność cloze). 1 ✅. 2 ⏳ czeka na eksperyment. 3 ⏳ pytanie, czy „wiedza” i „forma” to dobry podział dla modeli 1–2B.

---

## N2 — „Wygaszanie lr daje większość zysku na końcu pretreningu”

**Teza.** Już sam anneal na mieszance pretreningowej, bez nowych danych, podnosi OLMES z 69,6 do 74,0 (OLMo 2, Tabela 11). Harmonogram WSD pozwala odbić gałąź z wygaszaniem w dowolnym momencie (MiniCPM, abstrakt; SmolLM3, pełny tekst).

**Antyteza (steelman).**
1. Ten sam anneal na danych pretreningowych **obniża** GSM* z 28,5 do 27,0, a dodanie danych matematycznych podnosi go do 52,0 (OLMo 2, Tabela 11): w umiejętnościach specjalistycznych zysk daje dane, nie lr.
2. Microanneale 10/90 domena/web dają GSM* 61,0 wobec 63,5 przy 35/65 (OLMo 2, Tabela 12): niewielki udział dobrych danych wystarcza, czyli liczy się ich obecność.
3. Mid-training pomaga głównie domenom odległym od webu, a mieszanki ogólne dają niewiele (Midtraining Bridges, §4).

**Synteza.** Zmienna kontekstowa: **rodzaj umiejętności**. Dla ogólnych miar (BPB, HellaSwag) większość zysku z końca treningu może dawać samo wygaszanie; dla matematyki i kodu decydują dane. Rozdziela to dopiero gałąź kontrolna.

**Kryterium obalenia (dla nas).** MP02-E1 (karta przed biegiem): dwie gałęzie od tego samego checkpointu SlayLiq, te same wiersze danych, 2 000 kroków, A stały lr, B liniowo do 0. Jeśli B poprawi BPB EN o mniej niż próg 0,010, teza (dla naszego modelu i ogólnych miar) upada. Druga para (w przyszłości): wygaszanie na starych vs na nowych danych przy tym samym harmonogramie.

**Bramki.** 0 ✅. 1 ✅. 2 ⏳ MP02-E1. 3 ✅ (pytanie dobrze postawione: rozdziela harmonogram od danych).

---

## N3 — „DPO wystarczy, RL jest zbędny”

**Teza.** DPO zastępuje model nagrody i PPO prostą stratą klasyfikacyjną, jest stabilniejsze i tańsze (DPO, abstrakt). W kontrolowanym porównaniu Tülu 3 PPO daje podobną, nieco niższą średnią przy ok. 28 h na dwóch węzłach wobec ok. 4 h DPO (Tülu 3, §5.4.1). Dla 1–13B największy skok daje DPO (OLMo 2, Tabela 16).

**Antyteza (steelman).**
1. RLVR po DPO na 8B: GSM8K 84,3 → 87,6, MATH 42,0 → 43,7 (Tülu 3, Tabela 23). Na zadaniach sprawdzalnych RL dokłada ponad DPO.
2. W Olmo 3 (7B) SFT+DPO+RLVR = 74,1 wobec 72,7 bez RL (Tabela 22).
3. RL korzysta z nagrody, której nie da się zebrać w parach preferencji (testy kodu, wynik matematyczny), więc uczy rzeczy, których DPO nie widzi.

**Synteza.** Zmienna kontekstowa: **weryfikowalność zadania i siła punktu startu**. DPO daje największy skok tanio i jest lepszym startem dla RL niż samo SFT (Olmo 3, Tabela 22; Tülu 3, B.4). RL dokłada kilka punktów tam, gdzie nagroda jest sprawdzalna.

**Kryterium obalenia (dla nas).** Na naszym modelu instruct: DPO → +GRPO na zadaniach z automatycznym sprawdzeniem. Jeśli GRPO nie poprawi trafności na niewidzianej części tych zadań ponad szum, a poprawi tylko nagrodę treningową, teza „RL zbędny” broni się dla naszej skali.

**Bramki.** 0 ✅. 1 ⏳. 2 ⏳. 3 ⏳ (czy przy 1–2B RL ma w ogóle sygnał: patrz N4).

---

## N4 — „Mały model (1–2B) lepiej uczyć destylacją niż RL”

**Teza.** Qwen3 uczy modele 0,6–14B destylacją od dużego nauczyciela zamiast pełnego potoku RL. Dla 8B destylacja on-policy daje AIME’24 74,4 wobec 67,6 po RL, przy 1 800 wobec 17 920 GPU-godzin (Qwen3, Tabela 21).

**Antyteza (steelman).**
1. Porównanie dotyczy 8B i tylko matematyki oraz kodu; dla 1–2B nie ma otwartego porównania z pełną recepturą (Zrodla.md, Luki).
2. OLMo 2 1B przeszedł RLVR (GRPO) i zyskał 40,6 → 42,7 średniej (OLMo 2, Tabela 16): RL działa też na 1B.
3. Destylacja wymaga mocnego nauczyciela w tym samym języku; dla polskiego takiego nauczyciela trzeba najpierw mieć albo wynająć, co zmienia rachunek kosztów.

**Synteza.** Zmienna: **dostępność dobrego nauczyciela i koszt**. Gdy jest mocny nauczyciel, destylacja jest tańsza i lepsza; RL na małym modelu ma sens tam, gdzie nagroda jest sprawdzalna, a nauczyciela brak.

**Kryterium obalenia (dla nas).** Ten sam budżet GPU: (a) SFT na odpowiedziach nauczyciela vs (b) GRPO na tych samych zadaniach. Wynik na niewidzianej części zadań; próg z liczby przykładów.

**Bramki.** 0 ✅. 1 ⏳. 2 ⏳. 3 ⏳ (rama: może pytanie brzmi „ile kosztuje 1 pkt”, a nie „która metoda”).

---

## N5 — „Wystarczy mierzyć na tych evalach, na których się wybiera”

**Teza.** Szybciej i taniej mieć jeden zestaw evali do wszystkiego.

**Antyteza (steelman).**
1. Tülu 3 dzieli ewaluację na development i unseen i wykrywa przeuczenie do IFEval (duża luka IFEval vs IFEval-OOD) oraz do formatowania LaTeX w MATH (Tülu 3, §7.4).
2. OLMo 2 decyzje o mieszance podejmuje na 200 z 1 319 przykładów GSM8K, a wynik raportuje na pozostałych 1 119 (OLMo 2, §4.4.2).
3. Krótkie eksperymenty potrafią dać odwrotny wniosek niż długie: krzywe dwóch lr przecinają się dopiero po ponad 200 mld tokenów (OLMo 2, §4.1).

**Synteza.** Zmienna: **czy liczba służy do wyboru, czy do raportu**. Do wyboru wystarczy część deweloperska; raport wymaga części niewidzianej, czytanej raz.

**Kryterium obalenia (dla nas).** Dla każdej lekcji z eksperymentem: wynik na części deweloperskiej i niewidzianej. Jeśli różnica między nimi jest w szumie we wszystkich eksperymentach kursu, teza jest dla nas nieszkodliwa; jeśli choć raz kolejność wariantów się odwraca, podział jest konieczny.

**Bramki.** 0 ✅. 1 ✅. 2 ⏳. 3 ✅.
