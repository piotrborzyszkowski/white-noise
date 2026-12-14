# 03 · Kreator i poprawki tekstem

## Decyzja: płaski kreator w 3 krokach, nie drzewo

Rozważałem pełne drzewo decyzyjne, np. *dżungla → spokojna → natura główna → regularnie → …*. Odradzam je z trzech powodów:

1. **Każda decyzja i tak jest edytowalna** na ekranie sceny. Drzewo zmusza do decyzji, zanim ktoś cokolwiek usłyszy, a płaski kreator gra od pierwszego kroku.
2. **Drzewo rośnie wykładniczo.** 3 miejsca × 2 charaktery × 2 role natury × 3 rytmy daje 36 liści do zaprojektowania i przetestowania. Płaski kreator to 3 ekrany z listami zależnymi od miejsca.
3. **Osie są niezależne.** „Spokojnie” opisuje charakter, a „biały szum” to źródło dźwięku. W drzewie jedna gałąź wyklucza drugą, a w płaskim kreatorze można wybrać delikatne liście, odległe ptaki i szum ustawiony na zero.

Jedyna gałąź to **miejsce z kroku 1**: decyduje, jakie opcje pokażą kroki 2 i 3. Dla „Czystego szumu” krok 3 dotyczy ruchu i barwy, bo zdarzeń tam nie ma.

```mermaid
flowchart TD
    A([Start]) --> B["Krok 1 · Gdzie chcesz się znaleźć?<br/>Dżungla · Deszcz za oknem · Czysty szum<br/><i>opcjonalnie: Sen · Skupienie · Odpoczynek</i>"]
    B -->|Dżungla / Deszcz| C["Krok 2 · Co ma być na pierwszym planie?<br/>dźwięk główny · tło · szum syntetyczny"]
    B -->|Czysty szum| CN["Krok 2 · Jaki szum?<br/>biały · różowy · brązowy · drugi kolor w tle"]
    C --> D["Krok 3 · Co ma się odzywać w tle?<br/>Samo tło · Pojedyncze odgłosy · Dużo się dzieje<br/>+ lista zdarzeń wł./wył."]
    CN --> DN["Krok 3 · Jak ma się zmieniać?<br/>Równo · Lekkie podmuchy · Wyraźne fale<br/>+ barwa: ciemniej ↔ jaśniej"]
    D --> S[["Scena: odsłuch na żywo i warstwy"]]
    DN --> S
    T["Opis tekstem<br/>„dżungla po deszczu, ptaki daleko”"] -->|"Luna: nowa scena"| S
    S -->|"Dostosuj dotykiem"| S
    S -->|"Poprawka tekstem (Luna, patch)"| S
```

Zasady przejść:

- **Scena gra od kroku 1.** Każdy wybór zmienia ją na żywo (K‑3). Kreator działa jak strojenie sceny, a nie jak formularz.
- Na każdym kroku jest **Gotowe**, więc można pominąć resztę z wartościami domyślnymi.
- **Wstecz** nie kasuje wyborów z dalszych kroków, o ile nadal pasują do miejsca.

## Słownik ustawień (wspólny dla kreatora, miksera i Luny)

### Jak często? (zdarzenia)

| Poziom | Etykieta | Odstęp między zdarzeniami (losowo w zakresie) |
|---|---|---|
| `very_rare` | Bardzo rzadko | co 4–8 min |
| `rare` | Rzadko | co 1,5–4 min |
| `sometimes` | Czasem | co 30–90 s |
| `often` | Często | co 10–30 s |
| `very_often` | Bardzo często | co 2–10 s |

### Jak daleko? (zdarzenia)

| Poziom | Etykieta | Głośność | Filtr dolnoprzepustowy | Pogłos | Panorama |
|---|---|---|---|---|---|
| `near` | Blisko | 0 dB | brak (20 kHz) | 5% | szeroko (±0,7) |
| `mid` | Średnio | −8 dB | 8 kHz | 15% | ±0,5 |
| `far` | Daleko | −16 dB | 3,5 kHz | 30% | ±0,35 |
| `very_far` | Bardzo daleko | −24 dB | 1,8 kHz | 45% | ±0,2 |

Wartości liczbowe to punkt startowy do strojenia na ucho. Daleki dźwięk jest nie tylko cichszy, ale też ciemniejszy, bardziej rozmyty i bliżej środka. Dlatego „dalej” brzmi naturalniej niż samo „ciszej”.

### W jakim rytmie? (zdarzenia)

| Poziom | Etykieta | Zachowanie |
|---|---|---|
| `irregular` | Nieregularnie | Proces Poissona: losowe odstępy w zakresie z „Jak często?”, z minimalną przerwą |
| `bursts` | Seriami | Seria 2–4 odgłosów co 0,3–1,5 s, potem cisza z „Jak często?”. Tak odzywają się ptaki i żaby |
| `regular` | Równo | Stały odstęp ±7%. Tak kapie rynna |

### Ruch (tło i szum)

| Poziom | Etykieta | Zachowanie |
|---|---|---|
| `steady` | Równomiernie | Bez modulacji |
| `gusts` | Lekkie podmuchy | Powolne, losowe wahania ±3 dB i lekko barwy, okres 8–20 s |
| `waves` | Wyraźne fale | Wahania ±7 dB, okres 10–30 s, „oddech” jak fale morza |

## Krok po kroku: treść i opcje

### Krok 1 · Gdzie chcesz się znaleźć?

> **Gdzie chcesz się znaleźć?**
> Wybierz miejsce. Wszystko da się potem zmienić.

| Kafel | Podpis | Co podsuwa dalej |
|---|---|---|
| **Dżungla** | Liście, krople, odległe ptaki | liście, deszcz na liściach, strumień, owady, krople, ptaki, małpa |
| **Deszcz za oknem** | Szyba, parapet, cichy pokój | deszcz o szybę, parapet, ulewa, rynna, grzmot, samochód |
| **Czysty szum** | Biały, różowy, brązowy | kolory szumu, ruch, barwa |

Pod kaflami, opcjonalnie: **Do czego?** `Sen` · `Skupienie` · `Odpoczynek` (domyślnie *Sen* wieczorem, *Skupienie* w dzień).

| Cel | Wpływ na domyślne ustawienia |
|---|---|
| Sen | zdarzenia o 1 stopień dalej i rzadziej, limit zdarzeń +3 dB ponad tło, timer 45 min, barwa „ciemniej” |
| Skupienie | zdarzenia nie bliżej niż `far`, bez `bursts`, bez timera |
| Odpoczynek | bez zmian, timer 30 min |

### Krok 2 · Co ma być na pierwszym planie?

> **Co ma być na pierwszym planie?**
> Ten dźwięk usłyszysz najwyraźniej.

**Dżungla**

| Sekcja | Opcje | Domyślnie |
|---|---|---|
| Dźwięk główny | Szelest liści · Deszcz na liściach · Strumień · *Szum (biały / różowy / brązowy)* | Szelest liści |
| Tło | Nocne owady · Wiatr w koronach drzew · Bez tła | Nocne owady, cicho |
| Szum syntetyczny | Wyłączony · Cichutko · Wyraźnie, plus kolor | Wyłączony |

Jeśli dźwiękiem głównym jest szum, natura przechodzi do roli tła. Tak powstaje wariant „różowy szum na pierwszym planie, liście w tle”.

**Deszcz za oknem**

| Sekcja | Opcje | Domyślnie |
|---|---|---|
| Dźwięk główny | Deszcz o szybę · Deszcz na parapecie · Ulewa · *Szum* | Deszcz o szybę |
| Tło | Cichy pokój · Miasto w oddali · Bez tła | Cichy pokój |
| Szum syntetyczny | Wyłączony · Cichutko · Wyraźnie, plus kolor | Wyłączony |

**Czysty szum** (krok 2 w innej postaci)

> **Jaki szum?**
> Brązowy jest najniższy i najcieplejszy, biały najjaśniejszy.

| Sekcja | Opcje | Domyślnie |
|---|---|---|
| Kolor główny | Biały · Różowy · Brązowy | Brązowy |
| Drugi kolor w tle | Brak · Biały · Różowy · Brązowy | Brak |

### Krok 3 · Co ma się odzywać w tle?

> **Co ma się odzywać w tle?**
> Pojedyncze odgłosy pojawiają się co jakiś czas. Możesz je włączać i wyłączać.

Preset, czyli trzy duże przyciski:

| Preset | Działanie |
|---|---|
| **Samo tło** | wszystkie zdarzenia wyciszone (zostają na liście, więc da się je włączyć) |
| **Pojedyncze odgłosy** | domyślny zestaw miejsca z domyślnymi wartościami |
| **Dużo się dzieje** | wszystkie zdarzenia włączone, każde o 1 stopień częściej i 1 stopień bliżej |

Pod presetem lista zdarzeń z przełącznikiem i przyciskiem ▶ *Zagraj teraz*:

**Dżungla**

| Zdarzenie | W „Pojedynczych odgłosach” | Często | Daleko | Rytm |
|---|---|---|---|---|
| Krople z liści | ✓ | często | średnio | nieregularnie |
| Ptak śpiewający | ✓ | czasem | daleko | seriami |
| Małpa w oddali | ✓ | bardzo rzadko | bardzo daleko | nieregularnie |
| Żaby | – | czasem | daleko | seriami |
| Fala cykad | – | rzadko | daleko | nieregularnie |
| Odległy grzmot | – | bardzo rzadko | bardzo daleko | nieregularnie |

**Deszcz za oknem**

| Zdarzenie | W „Pojedynczych odgłosach” | Często | Daleko | Rytm |
|---|---|---|---|---|
| Krople z rynny | ✓ | bardzo często | średnio | równo |
| Odległy grzmot | ✓ | rzadko | bardzo daleko | nieregularnie |
| Samochód po mokrej jezdni | – | rzadko | daleko | nieregularnie |
| Podmuch wiatru o szybę | ✓ | czasem | blisko | nieregularnie |

**Czysty szum**: krok 3 zmienia się w pytanie **Jak ma się zmieniać?** z opcjami *Równo · Lekkie podmuchy · Wyraźne fale* i suwakiem barwy *Ciemniej ↔ Jaśniej*.

### Dostosuj (na ekranie sceny)

Dwa poziomy, zgodnie z Twoją propozycją:

- **Dźwięk główny i tło:** Głośność · Ruch (*Równomiernie / Lekkie podmuchy / Wyraźne fale*) · Barwa.
- **Każde zdarzenie:** Głośność · **Jak często?** · **Jak daleko?**, a w rozwinięciu **W jakim rytmie?**.

Plus **Co to było?** (S‑5): gdy coś się odezwie, jego warstwa delikatnie się podświetla, a na dole ekranu przez kilka sekund widać np. „Małpa · bardzo daleko”. Stuknięcie otwiera szybkie akcje: *Rzadziej · Ciszej · Dalej · Wyłącz*. To bezpośrednio realizuje hipotezę „popraw w kilka sekund dokładnie to, co przeszkadza”, bo nie trzeba wiedzieć, jak nazywa się dźwięk.

## Domyślna scena dżungli

Dźwięk główny: lekkie podmuchy w liściach. Kilka kropli na minutę, ptak co kilkadziesiąt sekund, małpa bardzo daleko, raz na kilka minut. JSON w [`examples/jungle-default.json`](examples/jungle-default.json), schemat w [`scene.schema.json`](scene.schema.json).

## Poprawki tekstem

Luna dostaje **bieżącą scenę** i **zdanie użytkownika**. Zwraca **listę operacji** (patch) w formacie z [`scene-patch.schema.json`](scene-patch.schema.json). Aplikacja wykonuje operacje deterministycznie i pokazuje podsumowanie z przyciskiem Cofnij.

Zasady dla modelu (fragment promptu systemowego):

- Zmieniaj tylko to, o czym mówi zdanie. Wszystko inne zostaje.
- Głośność zmieniaj krokami względnymi: `louder`, `much_louder`, `quieter` i `much_quieter`. Aplikacja zamienia je na ±3 dB i ±6 dB. Nigdy nie podawaj liczb.
- Zmiany „Jak często?” i „Jak daleko?” to przesunięcie o 1 stopień. „Dużo rzadziej” to 2 stopnie.
- Gdy ktoś narzeka na dźwięk („X mnie budzi”), najpierw go oddal i zrzadź, ale nie wyłączaj. Wyłącz dopiero przy wyraźnej prośbie („bez X”, „wyłącz X”).
- Dźwięki tylko z katalogu. Czego nie ma, wpisz do `unknown_requests`.
- `summary` to krótkie zdanie w języku użytkownika, np. „Liście głośniej, szum ciszej, ptak rzadziej”.

| Zdanie | Oczekiwane operacje |
|---|---|
| „mniej szumu, więcej liści, ptaki rzadziej” | `noise: quieter` · `leaves: louder` · `bird: frequency −1` |
| „małpa mnie budzi” | `monkey: distance +1` · `monkey: frequency −1` (bez wyłączania) |
| „bez małpy” | `monkey: mute` |
| „krople bliżej i bardziej równo” | `drops: distance −1` · `drops: rhythm = regular` |
| „ciszej wszystko” | `master: quieter` |
| „jak po burzy” | `rain_on_leaves: quieter` · `drops: frequency +1` · `thunder: unmute` (domyślnie bardzo daleko i bardzo rzadko) |
| „bez nagłych dźwięków” | każde zdarzenie bliżej niż `far` przesuń do `far`, a `bursts` zamień na `irregular` |
| „dodaj żaby” | `add_layer: jungle.frogs`, a gdy go nie ma w katalogu: `unknown_requests: ["żaby"]` |
| „more birds please” | `bird: frequency +1` (odpowiedź po angielsku) |

Ten zestaw to zaczątek testów regresji Luny (patrz [02 · Plan sprawdzenia](02-wymagania.md#plan-sprawdzenia-hipotezy)).

## Opis tekstem, który tworzy nową scenę

Ten sam model i ten sam format sceny, tylko na wejściu nie ma bieżącej sceny. Przykład: *„deszcz za oknem, ale cieplej i bez grzmotów, do czytania”*. Wynik: `place: rain_window` · cel `relax` · barwa ciemniej · grzmot wyciszony. Zanim aplikacja zacznie grać, pokazuje wynik jako listę warstw („Tak to zrozumiałem”). Scena rusza od razu, a lista jest edytowalna.
