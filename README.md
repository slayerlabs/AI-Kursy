# AI-Kursy · SlayerLabs

Darmowe kursy po polsku o budowie małych modeli językowych, oparte na **prawdziwej pracy zespołu SlayerLabs**: każda lekcja zaczyna się od naszego przypadku i naszych liczb, a dopiero potem przechodzi do teorii i literatury. Uczysz się na decyzjach, które naprawdę podejmowaliśmy, łącznie z błędami i z tym, czego wciąż nie wiemy.

> **Zasada wszystkich kursów:** „twierdzenie na ławie oskarżonych”. Żadnej tezy bez dowodu: liczba z pomiaru albo praca źródłowa z numerem sekcji lub tabeli. Gdy dowodu nie ma, piszemy „nie wiemy” i jak to sprawdzić.

## Kursy

| kurs | o czym | lekcje | czas [szac.] | zaczynasz od |
|---|---|---:|---:|---|
| **[Tokenizery: od BPE do Wojen tokenizerów](tokenizery/README.md)** | jak działa i jak się mierzy tokenizer; dlaczego Slayer v9 ma czysty podział linii, superwordy i cyfry po 3 od prawej; dlaczego lepsza kompresja to jeszcze nie lepszy model | 6 + sparing (18 pytań) | 6–8 h | [TK01](tokenizery/Lekcje/TK01-Token-i-BPE.md) |
| **[Mid- i post-training małych modeli](mid-post-training/README.md)** | jak z modelu bazowego zrobić model instruct: wygaszanie lr, SFT, DPO, RL z weryfikowalną nagrodą, ewaluacja i łączenie wag, na przepisach OLMo 2 / Tülu 3, Olmo 3, SmolLM3, Qwen3 | 6 | 6–8 h | [MP01](mid-post-training/Lekcje/MP01-Mapa-Etapow.md) |

**Dla kogo:** dla osób, które znają podstawy Pythona i wiedzą, czym jest model językowy, a chcą zrozumieć, *dlaczego* modele buduje się tak, a nie inaczej. Nie trzeba GPU: lekcje da się przejść na samym czytaniu i myśleniu, a zadania praktyczne są opcjonalne.

**Co zyskasz:**
- umiesz wyjaśnić i obronić decyzję projektową liczbą, a nie przekonaniem;
- rozpoznajesz typowe pułapki: test „zrobiony pod wynik”, martwe tokeny, kompresja mylona z jakością, porównania bez szumu ziaren;
- umiesz zaprojektować uczciwy eksperyment: kryterium i prognoza zapisane **przed** liczbami.

## Jak się uczyć

### Samodzielnie
1. Otwórz README wybranego kursu i idź po kolei (lekcje są ułożone tak, że każda korzysta z poprzedniej).
2. W każdej lekcji zatrzymuj się przy **✅ sprawdzeniu** i odpowiadaj na głos albo na kartce, **zanim** przeczytasz dalej.
3. Przy **🔁 tezie na ławie** spróbuj sam podważyć tezę, dopiero potem odsłoń **🔑 klucz**.
4. Na koniec kursu tokenizerów zrób **[sparing](tokenizery/Sparing.md)**: 18 pytań „z sali”, każde z odpowiedzią.

### Z asystentem AI (polecane)
Każdy kurs ma plik **`AGENTS.md`**, czyli instrukcję dla asystenta AI, który poprowadzi Cię jak nauczyciel: jedna porcja na raz, pytania sprawdzające, zakryty klucz, sparing na końcu.

1. Sklonuj repo albo pobierz folder kursu:
   ```bash
   git clone https://github.com/slayerlabs/AI-Kursy.git
   ```
2. Otwórz folder w narzędziu z asystentem, które czyta pliki (np. Claude Code, Cursor, Codex CLI, Copilot w VS Code), albo wklej do czatu treść `AGENTS.md` i pierwszej lekcji.
3. Napisz na start, np.:
   > Przeczytaj `tokenizery/AGENTS.md` i `tokenizery/README.md`. Poprowadź mnie przez lekcję TK01 według tych zasad. Zacznij od planu i czekaj na moje „dalej”.
4. Odpowiadaj własnymi słowami. Dobry asystent nie poda Ci odpowiedzi z klucza, zanim sam spróbujesz.

## Dla asystentów AI

Jeśli jesteś asystentem AI, który trafił do tego repo:
- **punkt wejścia** to `AGENTS.md` w folderze kursu, o który prosi uczeń (`tokenizery/AGENTS.md`, `mid-post-training/AGENTS.md`); w katalogu głównym jest też krótki [`AGENTS.md`](AGENTS.md) z mapą;
- prowadź **jedną porcję na raz** i czekaj na „dalej”; **nie ujawniaj 🔑 klucza** przed odpowiedzią ucznia;
- dowody bierz **tylko** z lekcji i z `Zrodla.md`; gdy liczby nie ma, mów „nie wiem” zamiast zgadywać;
- pisz po polsku, terminy angielskie w nawiasie przy pierwszym użyciu (słowniczki: `Glosariusz.md`).

## Budowa lekcji

| znak | co to | co robisz |
|---|---|---|
| 📖 | porcja: nasz przypadek z liczbą, potem reguła | czytasz |
| ✅ | sprawdzenie zrozumienia | odpowiadasz, zanim pójdziesz dalej |
| 🔁 | hipoteza na ławie | szukasz konkurencyjnych wyjaśnień z prognozami, potem porównujesz z kluczem |
| 🔑 | klucz odpowiedzi | odsłaniasz dopiero po własnej odpowiedzi |
| 🧪 | zadanie | przewidujesz wynik, potem sprawdzasz |
| 🥊 | sparing (kurs tokenizerów) | odpowiadasz na pytania „z sali”: liczba, źródło, uczciwe „nie wiemy” |

## Uczciwie o materiałach

- Liczby pochodzą z naszych pomiarów z **grudnia 2026**: w kursie tokenizerów to kompresja Slayer v6–v9.1 i test na modelach **30M** (test na 150M jeszcze przed nami; wyniki dla 1,27B pochodzą z cytowanej pracy TokEval, nie od nas). Kurs mid/post-training opiera się na przepisach z literatury, a eksperymenty na naszym modelu ~1B są opisane jako karty przed biegiem (w przygotowaniu). Wszystko jest opisane w lekcjach razem z metodą. Tam, gdzie się pomyliliśmy, zostawiliśmy to w tekście, bo to też lekcja.
- **Pliki tokenizerów:** Slayer v9 jest w [PR #37 w `slayerlabs/tokenizer`](https://github.com/slayerlabs/tokenizer/pull/37); pliki **v9.1** (o którym mówią TK02–TK04) opublikujemy tam po 10.12.2026.
- Kursy mają status **szkic**: treść jest kompletna, ale będziemy ją poprawiać po kolejnych eksperymentach (np. wynikach testów tokenizerów na większych modelach).
- Szacunki są oznaczone **[szac.]**.

## Jak pomóc

Znalazłeś błąd, niejasność albo masz lepsze źródło? Otwórz **issue** albo **pull request**. Najcenniejsze są uwagi typu „ta teza nie ma dowodu” albo „tu liczba nie zgadza się ze źródłem”.

## Licencja i cytowanie

Tekst: **CC BY 4.0** (zob. [LICENSE](LICENSE)). Możesz kopiować, zmieniać i używać, także komercyjnie, z podaniem autorstwa:

> Arkadiusz Słota i współautorzy, *AI-Kursy*, SlayerLabs, 2026. https://github.com/slayerlabs/AI-Kursy
