# 02 · Wymagania produktu (MVP)

## Cel i hipoteza

**Hipoteza MVP:** po odsłuchu użytkownik potrafi w kilka sekund poprawić dokładnie to, co mu przeszkadza, np. „mniej szumu, więcej liści, ptaki rzadziej”, i nie musi przy tym szukać właściwego suwaka.

**Zakres MVP:** trzy miejsca (Dżungla, Deszcz za oknem, Czysty szum) i dwie drogi wejścia (kreator i opis tekstem). Obie kończą się na tym samym ekranie sceny z edytowalnymi warstwami.

## Persony

| | Kto | Kiedy | Co go wkurza |
|---|---|---|---|
| **Ola, lekki sen** | 34 lata, mieszkanie przy ulicy | Wieczorem, telefon na szafce, ekran wygaszony | Biały szum „szumi w głowie”, a w nagraniach natury co chwilę coś głośno krzyczy |
| **Kuba, skupienie** | 28 lat, praca zdalna i open space | W dzień, słuchawki, 2–4 h | Nagłe dźwięki go rozpraszają. Pętla po godzinie jest słyszalna |
| **Marta, wyciszenie** | 41 lat | Wieczorem, 20–40 min, głośnik | Chce „klimatu”, nie suwaków. Chce coś zmienić, ale nie wie, który to dźwięk |

## Zakres

### W MVP

- Kreator w 3 krokach ([03-kreator.md](03-kreator.md)) dla trzech miejsc.
- Opis tekstem, który tworzy nową scenę, oraz poprawka tekstem, która zmienia bieżącą scenę.
- Ekran sceny: warstwy, głośność, „Jak często?”, „Jak daleko?”, rytm, ruch głównego dźwięku i wyciszanie pojedynczych warstw.
- „Co to było?”: podświetlenie warstwy przy każdym zdarzeniu i lista ostatnich zdarzeń.
- Odtwarzanie w tle z ekranem zablokowanym i sterowanie z ekranu blokady.
- Timer z płynnym wyciszeniem.
- Zapisane sceny, lokalnie.
- Język polski i angielski od pierwszego dnia, w interfejsie i w poprawkach tekstem.

### Poza MVP, świadomie

Śledzenie snu, budzik, konta i synchronizacja, udostępnianie scen, dudnienia binauralne, widżety, Apple Watch, HealthKit, tryb dla niemowląt, CarPlay.

## Wymagania funkcjonalne

Priorytety: **M**: musi być w MVP · **S**: powinno być · **C**: miło, jeśli się zmieści.

### Kreator

| ID | Wymaganie | P |
|---|---|---|
| K‑1 | Trzy kroki: **Gdzie?** → **Co na pierwszym planie?** → **Co w tle?** Wybór miejsca decyduje o opcjach w krokach 2 i 3 | M |
| K‑2 | Na każdym kroku można przejść dalej bez wyboru, wtedy obowiązują domyślne. „Gotowe” jest dostępne od kroku 1 | M |
| K‑3 | Wybór w kreatorze dźwięczy od razu. Scena rusza w tle już po kroku 1, a kolejne kroki zmieniają ją na żywo | M |
| K‑4 | Szum syntetyczny (biały, różowy, brązowy) można wybrać niezależnie od charakteru sceny: może być główny, w tle albo wyłączony | M |
| K‑5 | Opcjonalny wybór celu na kroku 1: **Sen · Skupienie · Odpoczynek**. Zmienia domyślne ustawienia (patrz K‑6) | S |
| K‑6 | Cel „Sen” ustawia zdarzenia dalej i rzadziej, limit głośności zdarzeń +3 dB ponad tło, timer 45 min. „Skupienie” wyłącza zdarzenia bliskie i nie ustawia timera | S |
| K‑7 | Kreator nie używa LLM. Wybory mapują się na JSON sceny deterministycznie | M |

### Opis tekstem (Luna)

| ID | Wymaganie | P |
|---|---|---|
| T‑1 | Pole tekstowe na ekranie startowym tworzy nową scenę z opisu w ≤ 3 s (p90) | M |
| T‑2 | Pole poprawki na ekranie sceny zwraca **zmiany** (patch), a nie nową scenę. Ręczne ustawienia użytkownika zostają, jeśli zdanie ich nie dotyczy | M |
| T‑3 | Po każdej poprawce aplikacja pokazuje, co zmieniła, np. „Liście głośniej · Szum ciszej · Ptak: rzadziej”, z przyciskiem **Cofnij** | M |
| T‑4 | Luna wybiera dźwięki z katalogu. Czego nie ma w katalogu, trafia do `unknown_requests` i aplikacja proponuje: „Nie mam jeszcze żab. Wygenerować?” (premium lub limit) | M |
| T‑5 | Luna nie zadaje pytań. Przy niejasności wybiera najmniejszą zmianę i pokazuje ją do cofnięcia | M |
| T‑6 | Działa po polsku i po angielsku, także przy mieszaniu języków i literówkach | M |
| T‑7 | Podpowiedzi pod polem, np. „mniej szumu”, „ptaki rzadziej”, „deszcz bliżej”, dobrane do bieżącej sceny | S |
| T‑8 | Opis, który próbuje wygenerować coś niepokojącego (krzyki, strzały, syreny) w trybie „Sen”, dostaje grzeczną odmowę albo bezpieczny zamiennik | S |

### Scena i mikser

| ID | Wymaganie | P |
|---|---|---|
| S‑1 | Warstwy trzech rodzajów: **tło** (pętla), **szum** (generowany w aplikacji), **zdarzenie** (pojedyncze odgłosy z harmonogramu) | M |
| S‑2 | Każda warstwa: głośność, wycisz, usuń. Tło i szum mają też **Ruch**: Równomiernie · Lekkie podmuchy · Wyraźne fale | M |
| S‑3 | Każde zdarzenie: **Jak często?** (5 stopni), **Jak daleko?** (4 stopnie) i **W jakim rytmie?** (Nieregularnie · Seriami · Równo) | M |
| S‑4 | Przycisk **Zagraj teraz** przy każdym zdarzeniu, żeby sprawdzić np. małpę bez czekania kilku minut | M |
| S‑5 | **Co to było?** Każde zdarzenie delikatnie podświetla swoją warstwę. Pasek ostatnich 5 zdarzeń: stuknięcie otwiera szybkie akcje *Rzadziej · Ciszej · Dalej · Wyłącz* | M |
| S‑6 | Zmiany w mikserze działają natychmiast, bez ponownego generowania dźwięku. Głośność i odległość przechodzą płynnie w ok. 300 ms, bez trzasków | M |
| S‑7 | Scena nie powtarza się dosłownie. Zdarzenia losują wariant próbki, wysokość (±3%), głośność (±2 dB) i panoramę | M |
| S‑8 | Dodaj warstwę z katalogu bieżącego miejsca. Z innych miejsc dopiero w kolejnej wersji | S |
| S‑9 | Barwa całej sceny: Ciemniej ↔ Jaśniej (filtr na sumie) | S |

### Odtwarzanie

| ID | Wymaganie | P |
|---|---|---|
| O‑1 | Gra w tle i przy zablokowanym ekranie co najmniej 8 h bez przerw, na iOS i Androidzie | M |
| O‑2 | Sterowanie z ekranu blokady i z powiadomienia: graj, pauza, nazwa sceny | M |
| O‑3 | Timer: 15 / 30 / 45 / 60 / 90 min / własny. Na koniec wyciszanie przez 60 s | M |
| O‑4 | Przerwania: połączenie lub inna aplikacja audio daje pauzę. Odłączenie słuchawek daje pauzę. Wznawianie tylko po decyzji użytkownika | M |
| O‑5 | Start dźwięku po wyborze sceny z katalogu w ≤ 1 s, gdy próbki są w pamięci podręcznej | M |
| O‑6 | Sceny z katalogu działają offline po pierwszym pobraniu | M |
| O‑7 | Płynne wejście: scena narasta przez 3–5 s, nigdy nie startuje pełną głośnością | M |

### Zapis i ustawienia

| ID | Wymaganie | P |
|---|---|---|
| Z‑1 | Zapisz scenę z nazwą. Nazwa jest proponowana z opisu albo z kreatora | M |
| Z‑2 | Ostatnio grana scena na ekranie startowym jako „Wróć do…” | M |
| Z‑3 | Ustawienia: domyślny timer, limit głośności, język, motyw (zawsze ciemny / systemowy) | S |

## Wymagania niefunkcjonalne

| ID | Obszar | Wymaganie | Jak mierzyć |
|---|---|---|---|
| N‑1 | Pętle | Brak słyszalnego kliknięcia ani przerwy na styku pętli | Test odsłuchowy plus automatyczny skok wartości próbek i różnica widma na styku |
| N‑2 | Głośność | Wszystkie próbki znormalizowane do wspólnej głośności (np. tła −20 LUFS, szczyt −1 dBTP). Na sumie limiter | Skrypt w potoku próbek |
| N‑3 | Bez wybudzania | W trybie „Sen” szczyt zdarzenia ≤ +3 dB względem tła, w pozostałych ≤ +8 dB | Pomiar w teście integracyjnym |
| N‑4 | Bateria | Cel: ≤ 4% na godzinę z wygaszonym ekranem na średnim telefonie, np. iPhone 13 i Pixel 7. Wartość do potwierdzenia w spike'u | Test 8 h |
| N‑5 | Pamięć | Brak wycieków przez 8 h (patrz znany problem react‑native‑audio‑api #1551) | Test 8 h z profilerem |
| N‑6 | Opóźnienie AI | Tekst → scena ≤ 3 s p90. Poprawka ≤ 2 s p90 | Logi backendu |
| N‑7 | Prywatność | Bez konta. Tekst idzie do OpenAI przez Wasz backend, bez identyfikatora osoby. Analityka tylko za zgodą (RODO) | Przegląd |
| N‑8 | Bezpieczeństwo | Klucze API nigdy w aplikacji. Backend z limitami na urządzenie i atestacją (App Attest, Play Integrity) | Przegląd |
| N‑9 | Dostępność | VoiceOver i TalkBack: każda warstwa i każdy suwak mają etykiety. Suwaki działają w krokach. Duża czcionka systemowa. Kontrast ≥ 4,5:1. „Ogranicz ruch” wyłącza pulsowanie | Audyt |
| N‑10 | Jedną ręką, po ciemku | Cele dotyku ≥ 48 px. Główne akcje w dolnej części ekranu | Przegląd projektu |

## Miary sukcesu

| Miara | Cel na start (do kalibracji) |
|---|---|
| Czas od otwarcia do pierwszego dźwięku (kreator) | mediana ≤ 20 s |
| **Czas od „to mi przeszkadza” do poprawki** (test moderowany) | mediana ≤ 10 s |
| Poprawka „trafiona”: brak kolejnej poprawki tej samej warstwy w ciągu 2 min i brak „Cofnij” | ≥ 80% |
| Sesje dłuższe niż 30 min | ≥ 50% sesji |
| Retencja D7 | do ustalenia po pierwszej kohorcie |
| Koszt AI na aktywnego użytkownika miesięcznie | ≤ [KWOTA] (szacunek w [04](04-architektura.md#koszty)) |

## Plan sprawdzenia hipotezy

1. **Test moderowany, 8–10 osób.** Każdy dostaje scenę z celowo wbudowaną „irytacją”: za częsty ptak, za głośny szum, za blisko małpa. Zadanie: popraw to. Mierzymy czas, skuteczność i to, czy wybrali dotyk, czy zdanie.
2. **Ślepy test liści (ABX).** Nagranie terenowe kontra trzy próbki z SFX v3, bo naturalność szelestu zawiodła w pierwszej wersji. Co najmniej 10 słuchaczy, kolejność losowa, słuchawki i głośnik telefonu, cicha nocna głośność. Pytanie: „który brzmi naturalniej?” oraz „który mógłbyś słuchać godzinę?”. Wygrywa źródło, które jest lepsze w obu pytaniach. Ten sam test powtórzyć dla deszczu na szybie.
3. **Zestaw testowy dla Luny.** 80–100 zdań po polsku i angielsku z oczekiwanymi zmianami (patch) jako testy regresji. Poziom `medium` włączać dopiero, gdy `low` regularnie oblewa ten zestaw.

## Otwarte pytania

1. Rynek docelowy: najpierw Polska, czy od razu globalnie po angielsku? To wpływa na kolejność języków, ceny i marketing w sklepach.
2. iOS i Android jednocześnie, czy najpierw iOS? Rynek płacący jest silniejszy na iOS, ale Expo daje oba systemy.
3. Czy w MVP potrzebne jest generowanie nowych dźwięków przez użytkownika, czy wystarczy katalog i poprawki? Rekomendacja: katalog i poprawki w MVP, generowanie jako pierwszy płatny dodatek.
4. Licencja ElevenLabs na dystrybucję wygenerowanych dźwięków w aplikacji: do potwierdzenia prawnie.
