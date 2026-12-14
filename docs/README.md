# Dokumentacja projektu: aplikacja do generowania szumów

React Native i Expo. Sceny dźwiękowe z warstw, kreator w 3 krokach i poprawki zwykłym zdaniem.

| Dokument | Zawartość |
|---|---|
| [01 · Rynek](01-rynek.md) | Konkurencja, wielkość rynku, luka, pozycjonowanie, monetyzacja, ryzyka |
| [02 · Wymagania](02-wymagania.md) | Hipoteza MVP, persony, wymagania funkcjonalne i niefunkcjonalne, miary, plan testów |
| [03 · Kreator](03-kreator.md) | Trzy kroki, słownik ustawień, opcje dla każdego miejsca, poprawki tekstem z przykładami |
| [04 · Architektura](04-architektura.md) | Stack, silnik audio, harmonogram zdarzeń, potok próbek, Luna, backend, koszty, spike |
| [05 · Estetyka](05-estetyka.md) | Kierunek „Nocna głębia”: kolory, typografia, ikony, ruch, ton, nazwa |
| [`scene.schema.json`](scene.schema.json) | Format sceny (kreator, Luna i mikser) |
| [`scene-patch.schema.json`](scene-patch.schema.json) | Format poprawki z Luny (pod Structured Outputs w trybie strict) |
| [`examples/`](examples/) | Domyślna scena dżungli i przykładowa poprawka (zwalidowane schematami) |

## Najważniejsze decyzje

1. **Płaski kreator w 3 krokach, nie drzewo.** Jedyną gałęzią jest miejsce z kroku 1. Scena gra od pierwszego wyboru.
2. **Wspólny format sceny.** Kreator buduje go bez LLM, a Luna z opisu. Poprawki tekstem zwracają *zmiany* (patch) z podsumowaniem i „Cofnij”, a nie nową scenę.
3. **„Co to było?”** Każde zdarzenie podświetla swoją warstwę. Szybkie akcje *Rzadziej · Ciszej · Dalej · Wyłącz* bezpośrednio realizują hipotezę „popraw w kilka sekund to, co przeszkadza”.
4. **Odległość to głośność, filtr i pogłos.** Zdarzenia generujemy blisko i na sucho, a odległość dodaje mikser.
5. **Silnik: react‑native‑audio‑api**, a nie expo‑audio, bo potrzebne są filtry, panorama i planowanie co do próbki. Szum generujemy w aplikacji.
6. **Katalog próbek generujemy z góry i sami go odsłuchujemy.** Generowanie na żądanie to dodatek premium z cache.

## Co potwierdziłem z pierwotnej propozycji, a co zmieniam

| Propozycja | Status |
|---|---|
| GPT‑6 Luna, `reasoning.effort: low`, Responses API i Structured Outputs | ✓ Istnieje, kosztuje $0,10 / $0,50 za 1 mln tokenów. Do function calling OpenAI zaleca Responses API |
| ElevenLabs `eleven_text_to_sound_v3`, do 30 s, `prompt_influence` 0,3 | ✓ Wydany 29.10.2026, w API od 2.11.2026. `loop: true` działa już z v3 (na starcie tylko v2). v2 zniknie 1.03.2027 |
| GPT‑6.2 Sol, medium, do budowania w Codexie | ✓ Domyślny model w Codex CLI od wersji 0.171.0 |
| Płaski kreator w 3 krokach | ✓ Rozpisany w 03. Dodane: opcjonalny cel (*Sen / Skupienie / Odpoczynek*) i inny krok 3 dla „Czystego szumu” |
| 30‑sekundowy podgląd z odsłuchem przy każdym odgłosie | Zmiana: podglądu nie renderujemy, scena gra na żywo od kroku 1. Zostaje „Zagraj teraz” przy każdym zdarzeniu |
| Luna zmienia proporcje istniejącej sceny | ✓ Doprecyzowane: zwraca operacje względne (głośniej, rzadziej o 1 stopień), które aplikacja wykonuje deterministycznie |
| Ślepy test liści: nagranie terenowe kontra SFX v3 | ✓ Rozpisany jako ABX w 02 i rozszerzony o deszcz na szybie |

## Otwarte pytania do Ciebie

1. Najpierw Polska, czy od razu globalnie?
2. iOS i Android razem, czy najpierw iOS?
3. Czy generowanie nowych dźwięków przez użytkownika ma być w MVP, czy dopiero jako pierwszy dodatek płatny?
4. Licencja ElevenLabs na dystrybucję wygenerowanych dźwięków w aplikacji wymaga sprawdzenia prawnego.

## Następny krok

Spike techniczny na 2–3 dni ([04 · Spike](04-architektura.md#spike-techniczny-przed-budową)), równolegle ze ślepym testem liści. Oba zamykają największe ryzyka, zanim powstanie interfejs.
