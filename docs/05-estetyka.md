# 05 · Estetyka: kierunek „Nocna głębia”

Makiety ekranów (kreator, scena, warstwa, poprawka) są na kanwie projektu. Link podaję w wiadomości. Ten dokument opisuje zasady, a kanwa pokazuje, jak wyglądają.

## Idea w jednym zdaniu

**Scena wygląda jak krajobraz z warstw we mgle: im dalej dźwięk, tym bledszy, mniejszy i bardziej rozmyty.** Interfejs pokazuje dokładnie to, co robi mikser. „Jak daleko?” to dosłownie głębokość obrazu.

Dlaczego tak, a nie inaczej:

- Konkurencja wygląda podobnie: siatka okrągłych ikon i suwaków (Noisli, BetterSleep, Dark Noise) albo abstrakcyjne gradienty (Endel). Krajobraz z warstw jest od nich wyraźnie inny, a to ma znaczenie także przy wytycznej App Store 4.3.
- Warstwy obrazu odpowiadają warstwom sceny: pierwszy plan, tło i zdarzenia w głębi. Model mentalny jest gotowy, nie trzeba go tłumaczyć.
- To działa po ciemku. Płaskie, przyciemnione plamy koloru nie świecą w oczy.

## Zasady

1. **Ciemno domyślnie.** Tło prawie czarne, z odcieniem miejsca. Nigdy czysta biel: najjaśniejszy tekst to ciepła złamana biel `#ECE6DA`. Po 10 s bez dotyku ekran sceny przygasa do samej sylwetki i przycisku pauzy.
2. **Głębia oznacza odległość.** Dalsze warstwy są jaśniejsze, bo zlewają się z mgłą, mają mniejszy kontrast i mniejsze glify. Zmiana „Jak daleko?” przesuwa glif zdarzenia w głąb obrazu.
3. **Dźwięk widać, gdy gra.** Gdy zdarzenie się odzywa, jego glif delikatnie pulsuje (pierścień, 800 ms). To fundament funkcji „Co to było?”.
4. **Spokojny ruch.** Animacje ≥ 400 ms z wygładzeniem na wejściu i wyjściu. Oddech sylwetki (ruch tła) w cyklu 6–12 s. Bez sprężyn, konfetti i błysków. „Ogranicz ruch” zatrzymuje pulsowanie i oddech.
5. **Słowa zamiast liczb.** „Rzadko”, „Daleko”, „Lekkie podmuchy”. dB i Hz nigdy nie trafiają do interfejsu.
6. **Jedna ręka, po ciemku.** Akcje na dole ekranu. Cele dotyku ≥ 48 px. Delikatne haptyki na krokach suwaków.

## Kolor

### Baza (wspólna)

| Token | Wartość | Użycie |
|---|---|---|
| `bg` | `#0D1013` | tło aplikacji |
| `surface` | `#161B20` | karty, arkusze |
| `surface-2` | `#1E252C` | pola, nieaktywne segmenty |
| `line` | `#2B333C` | obramowania, podziałki |
| `text` | `#ECE6DA` | tekst główny (kontrast ok. 15:1) |
| `text-2` | `#A9A397` | tekst pomocniczy (ok. 7,6:1) |
| `text-3` | `#8C887F` | etykiety drugorzędne (≥ 4,9:1 na `surface`) |
| `accent` | `#E2A75A` | aktywny wybór, przycisk główny, puls zdarzenia. Ciepły bursztyn, mało niebieskiego światła |
| `on-accent` | `#1A1206` | tekst na bursztynie |

### Odcień miejsca (5 planów: od najdalszego do najbliższego)

| Miejsce | Daleko → blisko |
|---|---|
| Dżungla | `#4E6E5F` · `#355246` · `#233B32` · `#142620` · `#0B1713` |
| Deszcz za oknem | `#4D5F74` · `#34445A` · `#23303F` · `#151E28` · `#0C1218` |
| Czysty szum | `#6E5A49` · `#4E4035` · `#352C25` · `#221D19` · `#141110` |

### Kolory szumu (próbki w kreatorze)

Biały `#ECE9E2` · Różowy `#E3B1A6` · Brązowy `#8A5A3B`. Tutaj kolor jest informacją, więc zawsze stoi przy nim podpis.

## Typografia

- **Manrope** (Google Fonts, pełne polskie znaki): nagłówki 600, interfejs 500, tekst 400. Spokojna, szeroka, czytelna w półmroku.
- Skala: 32 / 24 / 18 / 16 / 14 / 12 px. Interlinia 1,3 w nagłówkach i 1,5 w tekście.
- Timer: cyfry tabelaryczne (`tabular-nums`). Trzeba sprawdzić, czy Manrope je ma. Jeśli nie, liczby składamy w Inter.
- Nagłówki kreatora to pytania pisane po ludzku: „Gdzie chcesz się znaleźć?”, nie „Wybierz lokalizację”.

## Ikony i ilustracja

- **Glify dźwięków:** linia 1,75 px, zaokrąglone końce, siatka 24 px. Liść, kropla, ptak, małpa, grzmot, żaba, fala szumu, szyba. Bez emoji i bez realistycznych zdjęć.
- **Sylwetki miejsc:** płaskie warstwy (korony drzew, linia okna i kropli, łagodne fale szumu) w 5 tonach z palety miejsca. Bez gradientowych przejść: głębię daje schodkowanie tonów, jak w sitodruku.
- **Ikona aplikacji:** trzy warstwy sylwetki w tonach dżungli i mała bursztynowa kropka (świetlik albo księżyc).

## Ruch i dźwięk w interfejsie

| Moment | Ruch |
|---|---|
| Start sceny | sylwetki wyłaniają się z mgły od najdalszej (3–5 s), równo z narastaniem dźwięku (O‑7) |
| Zdarzenie | bursztynowy pierścień wokół glifu: 0 → 1 → 0 w 800 ms |
| Lekkie podmuchy, fale | najbliższa sylwetka przesuwa się o 2–6 px w rytmie modulacji |
| Zmiana odległości | glif płynnie odjeżdża w głąb przez 400 ms. Dźwięk zmienia się w tym samym czasie |
| Poprawka tekstem | karta „Zmieniono…” wysuwa się od dołu, a zmienione warstwy krótko się podświetlają |
| Timer kończy się | całość ciemnieje razem z wyciszaniem (60 s) |

Interfejs nie wydaje własnych dźwięków (kliknięć itp.), bo każdy z nich psułby scenę.

## Ton tekstów

Po polsku, na „ty”, krótko i spokojnie, bez wykrzykników. Mówimy, co się stanie: „Ptak będzie odzywał się rzadziej”. Nie: „Super! Zmieniono ustawienia!”. Po angielsku tak samo.

## Nazwa (robocza, do sprawdzenia znaków towarowych)

| Propozycja | Za | Przeciw |
|---|---|---|
| **Podszyt** / *Understory* | Dolna warstwa lasu: pasuje do warstw i natury | Słowo mało znane |
| **Zacisze** | Ciepłe, „moje miejsce” | Trudne dla obcokrajowców |
| **Gąszcz** | Krótkie, mocne, dżunglowe | Szeleszczące „gąsz” dla obcokrajowców |
| **Hushscape** | Działa globalnie, mówi, czym jest | Brzmi generycznie |

## Motyw jasny

Na późniejszy tryb „Skupienie w dzień”: ta sama struktura warstw na papierowym tle (`#F3EFE6`), z tonami miejsca rozjaśnionymi o 3 stopnie. W MVP aplikacja jest zawsze ciemna.
