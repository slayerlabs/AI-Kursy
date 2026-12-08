---
type: nauka-glosariusz
title: "Glosariusz kursu Mid- i post-training (PL ↔ EN)"
status: szkic
author: Arkadiusz Słota
date: 2026-12-06
---

# Glosariusz

| PL | EN | Znaczenie w kursie |
|---|---|---|
| mid-training | mid-training, midtraining | faza między głównym pretreningiem a post-treningiem: lr schodzi do zera, mieszanka podbija dane wysokiej jakości (MP02) |
| wygaszanie lr | learning-rate decay, annealing | obniżanie lr do zera na końcu treningu |
| anneal | anneal | krótki bieg z wygaszaniem lr, zwykle na nowej mieszance |
| microanneal | microanneal | bardzo krótki anneal testujący jedno źródło danych na tle webu |
| WSD | Warmup–Stable–Decay | harmonogram lr: rozgrzewka, długo stały lr, krótkie wygaszanie |
| gałąź kontrolna | control arm | wariant różniący się od testowanego tylko jednym czynnikiem |
| SFT | supervised fine-tuning | dostrajanie na parach polecenie–odpowiedź |
| maskowanie straty | loss masking | liczenie straty tylko na tokenach odpowiedzi asystenta |
| strata sumowana | sum loss | suma strat po tokenach zamiast średniej (Tülu 3) |
| szablon czatu | chat template | format rozmowy z rolami i tokenami specjalnymi |
| dekontaminacja | decontamination | usuwanie z danych treningowych przykładów pokrywających się z evalami |
| preferencje | preference tuning | uczenie, która z dwóch odpowiedzi jest lepsza |
| DPO | Direct Preference Optimization | strata na parach lepsza/gorsza bez modelu nagrody i bez RL |
| DPO znormalizowane długością | length-normalized DPO | DPO z log-prawdopodobieństwami podzielonymi przez długość odpowiedzi |
| APO | Anchored Preference Optimization | wariant DPO ze stabilniejszym celem (SmolLM3) |
| delta learning | delta learning | pary z dużą różnicą jakości (duży vs mały model) |
| model referencyjny | reference model | model, od którego DPO/RL nie powinno odejść za daleko (zwykle punkt startu) |
| β | beta | waga kary za odejście od modelu referencyjnego |
| RLVR | RL with verifiable rewards | RL z nagrodą z automatycznego sprawdzenia poprawności |
| weryfikator | verifier | funkcja sprawdzająca poprawność odpowiedzi |
| GRPO | Group Relative Policy Optimization | wariant PPO bez modelu wartości; przewaga względem średniej grupy |
| przewaga | advantage | o ile nagroda odpowiedzi jest lepsza od punktu odniesienia |
| obejście nagrody | reward hacking | model zdobywa nagrodę bez wykonania zadania |
| destylacja off-policy | off-policy distillation | uczenie na gotowych odpowiedziach nauczyciela |
| destylacja on-policy | on-policy distillation | student generuje, jego logity dopasowuje się do nauczyciela |
| łączenie wag, soup | model merging, model soup | uśrednianie wag kilku checkpointów |
| część niewidziana | unseen / held-out evaluation | eval niepatrzony przy decyzjach, czytany raz na końcu |
| test parowany | paired test | porównanie dwóch modeli na tych samych pytaniach (np. McNemar) |
| hipoteza konkurencyjna | competing hypothesis | jedno z kilku wyjaśnień tego samego wyniku, każde z inną prognozą (Hipotezy.md) |
| eksperyment rozstrzygający | crucial experiment | bieg zaprojektowany tak, by różne wyjaśnienia dały różne wyniki i część z nich odpadła |
| margines równoważności | equivalence margin (δ) | najmniejszy efekt, który nas obchodzi; „brak efektu” tylko gdy cały przedział mieści się w ±δ |
| wynik nierozstrzygnięty | inconclusive result | przedział ani nie wyklucza 0, ani nie mieści się w ±δ → więcej ziaren lub pozycji |
| preregistracja | preregistration | zapis progów, δ, n, miar i tabeli wyjaśnień przed pierwszą liczbą (karta przed biegiem) |
