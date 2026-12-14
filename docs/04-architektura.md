# 04 · Architektura i stack

## Decyzje w skrócie

| Obszar | Wybór | Dlaczego |
|---|---|---|
| Aplikacja | **Expo SDK 58** (najnowsze stabilne w grudniu 2026, SDK 59 jest w wersji canary), **development build**, nie Expo Go | Silnik audio i płatności wymagają modułów natywnych |
| Silnik audio | **react‑native‑audio‑api** (Software Mansion, Web Audio API dla RN) | Mikser potrzebuje filtrów, panoramy, pogłosu i planowania z dokładnością do próbki. `expo-audio` tego nie ma |
| Szum biały, różowy, brązowy | **Generowany w aplikacji** | Nic nie kosztuje, nie powtarza się i działa offline |
| Tekst → scena, poprawki | **GPT‑6 Luna** (`gpt-6-luna`), `reasoning.effort: "low"`, Responses API i Structured Outputs | Tani ($0,10 / $0,50 za 1 mln tokenów wejścia/wyjścia) i szybki. Format sceny jest ścisły |
| Próbki | **ElevenLabs SFX v3** (`eleven_text_to_sound_v3`): katalog generowany z góry, a nowe dźwięki na żądanie | v3 obsługuje `loop: true` i do 30 s. v2 zniknie 1.03.2027 |
| Backend | **Cloudflare Workers + R2** (alternatywa: Supabase) | Klucze API poza aplikacją, limity i cache wygenerowanych dźwięków. R2 nie pobiera opłat za transfer, co przy plikach audio ma znaczenie |
| Płatności | RevenueCat (`react-native-purchases`) | Standard w Expo, subskrypcje i opcja dożywotnia |
| Budowanie aplikacji w Codexie | **GPT‑6.2 Sol**, medium | Od Codex CLI 0.171.0 to domyślny model. Według OpenAI zbliża się do Astry przy ok. 1/5 kosztu |

## Schemat systemu

```mermaid
flowchart LR
    subgraph App["Aplikacja (Expo, dev build)"]
        W[Kreator]
        TX[Pole tekstowe]
        SC[("Scena JSON")]
        ENG["Silnik: react-native-audio-api"]
        CACHE[("Cache próbek<br/>expo-file-system")]
        OUT(("Głośnik / słuchawki"))
    end
    subgraph BE["Backend (Workers)"]
        API["API: /scene, /patch, /sounds"]
        Q[("Limity, atestacja")]
        PP["Obróbka: normalizacja, przycięcie, kontrola pętli"]
    end
    LUNA["OpenAI · gpt-6-luna"]
    EL["ElevenLabs · SFX v3"]
    R2[("R2 / CDN: katalog i wygenerowane")]

    W --> SC
    TX -->|"tekst + scena"| API
    API -->|"Scene / ScenePatch"| SC
    API --- Q
    SC --> ENG --> OUT
    CACHE --> ENG
    API --> LUNA
    API --> EL --> PP --> R2 --> CACHE
```

## Silnik audio

### Dlaczego react‑native‑audio‑api, a nie expo‑audio

| Potrzeba | expo‑audio | react‑native‑audio‑api |
|---|---|---|
| Wiele warstw naraz | ✓ (wiele odtwarzaczy) | ✓ |
| Pętla bez przerwy | Niepewna: pętla działa przez „dojdź do końca i przewiń do zera”. Bezprzerwowa jest udokumentowana tylko dla playlist | ✓ `AudioBufferSourceNode.loop` oraz własne przenikanie |
| „Dalej” = filtr dolnoprzepustowy | ✗ | ✓ `BiquadFilterNode` |
| Panorama, pogłos | ✗ | ✓ `StereoPannerNode`, `ConvolverNode` |
| Zdarzenie dokładnie o czasie T | ✗ (timery JS) | ✓ `start(when)` na zegarze kontekstu |
| Płynne zmiany głośności | ręcznie | ✓ `setTargetAtTime`, `linearRampToValueAtTime` |
| Tło i ekran blokady | ✓ (na Androidzie trzeba włączyć ekran blokady, inaczej cisza po ok. 3 min) | ✓ plugin Expo: tryb tła iOS, foreground service Android, `PlaybackNotificationManager` |

Ryzyka react‑native‑audio‑api do sprawdzenia w spike'u:

- **Zgłoszenie #1551**: komponent `<Audio>` zostawia ok. 4 MB pamięci przy każdym odtworzeniu pliku do końca. Nie używamy `<Audio>`, tylko zdekodowanych `AudioBuffer` wielokrotnego użytku, ale i tak trzeba to sprawdzić w teście 8 h.
- Expo w listopadzie 2026 wprowadziło `expo-media-session` jako jedynego właściciela sesji audio i ekranu blokady. `expo-audio` jeszcze go nie używa. Trzeba sprawdzić, czy react‑native‑audio‑api z nim nie koliduje, i nie mieszać dwóch bibliotek zarządzających sesją audio.

### Graf audio

```
[tło A] → gain → (ruch: LFO gain + filtr) ─┐
[tło B] → gain → …                         │
[szum]  → gain → filtr barwy → …           ├→ [szyna] → master gain → barwa (shelf) → kompresor/limiter → wyjście
[zdarzenie] → gain → lowpass(odległość) → panner → ┬────────┘
                                                   └→ wysyłka → pogłos (convolver) → [szyna]
```

- **Tło z przenikaniem.** Zamiast `loop = true` na jednym buforze planujemy kolejną kopię (albo inny wariant) na `duration − 2 s` z przenikaniem równej mocy. Daje to trzy rzeczy: (1) padding enkodera MP3 i AAC przestaje powodować przerwę na styku, (2) warianty grają w losowej kolejności, więc pętla nie jest słyszalna nawet po godzinie, (3) nie zależymy od jakości `loop: true` w SFX v3.
- **Szum generowany.** Biały to `random()*2−1`. Różowy liczymy filtrem Paula Kelleta. Brązowy to całkowany biały szum z wyciekiem. Bufor ma ≥ 30 s i nieskorelowane kanały L/P: ludzie wychwytują powtarzający się szum przy krótkich pętlach. Pętlę grają dwa bufory z przenikaniem.
- **Pamięć.** 30 s stereo 44,1 kHz jako float32 zajmuje ok. 10,6 MB po dekodowaniu. Trzymamy najwyżej ok. 8 buforów tła naraz. Zdarzenia są krótkie i tanie.

### Harmonogram zdarzeń

```ts
// Szkic. RNG z ziarnem, żeby testy były deterministyczne.
const INTERVAL_S = {
  very_rare: [240, 480], rare: [90, 240], sometimes: [30, 90],
  often: [10, 30], very_often: [2, 10],
} as const;

function nextOnset(layer: EventLayer, now: number, rng: Rng): number[] {
  const [min, max] = INTERVAL_S[layer.frequency];
  switch (layer.rhythm) {
    case "regular": {                       // równo ±7%
      const period = (min + max) / 2;
      return [now + period * rng.range(0.93, 1.07)];
    }
    case "irregular": {                     // Poisson z minimalną przerwą
      const mean = (min + max) / 2;
      return [now + Math.max(min * 0.5, rng.exponential(mean))];
    }
    case "bursts": {                        // seria 2–4 odgłosów
      const start = now + rng.range(min, max);
      const n = rng.int(2, 4);
      const onsets = [start];
      for (let i = 1; i < n; i++) onsets.push(onsets[i - 1] + rng.range(0.3, 1.5));
      return onsets;
    }
  }
}
```

Każde wystąpienie zdarzenia:

- losuje wariant próbki, inny niż ostatnio zagrany;
- zmienia wysokość o ±3% przez `playbackRate` i głośność o ±2 dB;
- losuje panoramę w zakresie z tabeli odległości;
- przechodzi przez globalny ogranicznik: najwyżej 2 zdarzenia naraz, minimalna przerwa 1,5 s między dowolnymi dwoma zdarzeniami i szczyt ≤ `eventCeilingDb` ponad tło.

**Planowanie z wyprzedzeniem.** Na pierwszym planie sprawdzamy kolejkę timerem JS co ok. 250 ms i planujemy zdarzenia na 2 s do przodu na zegarze `AudioContext`. W tle i przy zablokowanym ekranie timery JS mogą być dławione, dlatego planujemy na **60 s do przodu**: źródła z `start(when)` zagrają nawet wtedy, gdy JS się spóźni. Trzeba to potwierdzić w spike'u na obu systemach.

**Ruch tła** (`gusts`, `waves`): co 2–6 s losujemy nowy cel głośności i odcięcia filtra, a potem dochodzimy do niego płynnie przez `setTargetAtTime`. To wygładzony losowy szum, a nie sinus, bo sinus brzmi mechanicznie.

**Zagraj teraz** (S‑4) wstawia zdarzenie poza kolejką, za 0,1 s, z bieżącymi ustawieniami odległości.

## Próbki: katalog i generowanie

### Katalog (generowany przez Was, z góry)

1. Dla każdego dźwięku z [03 · Kreator](03-kreator.md) generujemy w SFX v3 **wiele kandydatów**: 3–5 dla tła i 6–10 dla zdarzenia.
2. **Słuchamy i wybieramy.** Tła: 2–3 warianty. Zdarzenia: 4–6 wariantów.
3. Dla liści i deszczu za oknem robimy też **ślepy test z nagraniem terenowym** (patrz [02](02-wymagania.md#plan-sprawdzenia-hipotezy)). Wygrywa lepsze źródło, a w katalogu mogą siedzieć oba.
4. Obróbka (skrypt z ffmpeg):
   - zdarzenia: przycięcie ciszy, fade 5–20 ms, normalizacja szczytu do −3 dBFS;
   - tła: normalizacja głośności EBU R128 (np. −20 LUFS, szczyt −1 dBTP) i kontrola styku pętli;
   - kodowanie AAC (`.m4a`), 160 kb/s stereo. Opus albo FLAC dla teł tylko wtedy, gdy spike wykaże problemy z dekodowaniem.
5. `manifest.json` na CDN: id, miejsce, rodzaj, warianty z URL i sumą kontrolną, głośność LUFS oraz domyślne `frequency/distance/rhythm`.

**Szablony promptów dla SFX v3** (do strojenia):

| Rodzaj | Szablon | Parametry |
|---|---|---|
| Tło | `Seamless continuous ambience of {opis}. Steady texture, no distinct events, no music, no voices. Natural stereo field recording.` | `loop: true`, `duration_seconds: 30`, `prompt_influence: 0.3–0.5` |
| Zdarzenie | `A single isolated {opis}, close-miked, dry, no reverb, no background ambience, no music. Silence before and after.` | `loop: false`, `duration_seconds: 2–6`, `prompt_influence: 0.5–0.7` |

**Zdarzenia generujemy blisko i na sucho**, a odległość dodaje mikser. Pogłos „wpieczony” przez model kłóciłby się z ustawieniem „Jak daleko?”.

### Nowe dźwięki na żądanie (premium)

Gdy Luna zwróci `unknown_requests`, aplikacja proponuje wygenerowanie dźwięku. Backend:

1. Najpierw zamienia prośbę na kanoniczny opis, np. „żaby” → `jungle.frogs`. Tę samą prośbę od innych użytkowników obsługuje z cache.
2. Generuje 4 warianty zdarzenia albo 2 tła, a potem przepuszcza je przez obróbkę i automatyczną kontrolę: cisza, przesterowanie, długość.
3. Do czasu gotowości gra najbliższy zamiennik z katalogu.
4. Dobre wyniki trafiają do kolejki „do katalogu”, gdzie człowiek je przegląda.

## Luna: tekst → scena i poprawki

- **Responses API** z `text.format` typu `json_schema` i `strict: true`. Schematy: [`scene.schema.json`](scene.schema.json) (nowa scena) i [`scene-patch.schema.json`](scene-patch.schema.json) (poprawka). Schemat patcha jest napisany pod tryb strict: wszystkie pola są wymagane, brak wartości to `null` i nie ma `oneOf`. Ograniczenia trybu strict trzeba sprawdzić w aktualnej dokumentacji.
- Dokumentacja OpenAI mówi, że z narzędzi i function calling należy korzystać przez Responses API. Chat Completions obsługuje function calling dla tego modelu tylko przy `effort: none`. Function calling i tak nie jest potrzebne, bo wystarcza format odpowiedzi.
- **Kolejność promptu pod cache:** najpierw stała część (zasady, katalog miejsca, przykłady), potem zmienna (scena i zdanie). Wejście z cache kosztuje $0,01 za 1 mln tokenów.
- **Wysiłek:** start od `low`. Sprawdzić też `none` dla poprawek, bo może wystarczyć i będzie szybsze. `medium` tylko wtedy, gdy `low` oblewa zestaw testowy.
- **Walidacja po stronie aplikacji:** patch sprawdzamy schematem. Nieznane `target` ignorujemy i logujemy. Kroki obcinamy do zakresu skali.
- Przykład patcha: [`examples/patch-less-noise-more-leaves.json`](examples/patch-less-noise-more-leaves.json). Dotyczy sceny, w której szum jest włączony.

## Backend: punkty końcowe

| Metoda | Ścieżka | Wejście → wyjście |
|---|---|---|
| POST | `/v1/scene` | `{ text, locale, purpose? }` → `Scene` |
| POST | `/v1/scene/patch` | `{ scene, text, locale }` → `ScenePatch` |
| POST | `/v1/sounds` | `{ request, place, kind }` → `{ jobId }` |
| GET | `/v1/sounds/:jobId` | → `{ status, variants[] }` |
| GET | `cdn/.../manifest.json` | katalog próbek |

Bez kont w MVP. Każde urządzenie ma anonimowy identyfikator, atestację (App Attest, Play Integrity) i limity. Status premium sprawdza RevenueCat po stronie serwera.

## Koszty

> Ceny: Luna według strony modelu OpenAI. ElevenLabs według cennika API ($0,12 za minutę efektów), co zgadza się z ceną u pośredników ($0,002 za sekundę). Osobnej ceny dla v3 nie znalazłem w oficjalnych źródłach. Sprawdźcie ją w panelu rozliczeń przed budżetowaniem.

| Pozycja | Założenie | Koszt |
|---|---|---|
| Poprawka lub opis (Luna) | ok. 3 tys. tokenów wejścia i 300 wyjścia | ≈ $0,0005 za wywołanie, czyli ≈ $0,45 za 1000 wywołań |
| Katalog MVP, jedno przejście | 10 teł × 3 × 30 s + 10 zdarzeń × 6 × 4 s ≈ 19 min | ≈ $2,30 |
| Katalog z selekcją (×10 kandydatów) | j.w. | ≈ $25. Prawdziwy koszt to czas na odsłuch |
| Nowe zdarzenie dla użytkownika | 4 warianty × 4 s | ≈ $0,03 |
| Nowe tło dla użytkownika | 2 × 30 s | ≈ $0,12 |
| Premium, najgorszy przypadek | 20 nowych dźwięków miesięcznie, połowa to tła | ≈ $1,50 na użytkownika miesięcznie (mniej dzięki cache między użytkownikami) |

Wniosek: **Luna praktycznie nic nie kosztuje**, więc limit poprawek w darmowym planie to decyzja produktowa i ochrona przed nadużyciami, a nie oszczędność. Koszt zmienny to wyłącznie generowanie nowych dźwięków.

## Spike techniczny przed budową

Czas: 2–3 dni. Cel: potwierdzić, że silnik udźwignie scenę przez całą noc na obu systemach.

| Test | Kryterium „idziemy dalej” |
|---|---|
| 1 tło z przenikaniem, szum generowany, 3 zdarzenia z filtrem i panoramą | Brak trzasków. Zmiana odległości i głośności płynna |
| Ekran zablokowany przez 8 h, iOS i Android | Gra bez przerw. Zdarzenia pojawiają się zgodnie z harmonogramem (log) |
| Pamięć przez 8 h | Brak stałego wzrostu |
| Bateria | ≤ 4% na godzinę (cel z N‑4) |
| Przerwanie: połączenie, Spotify, odłączenie słuchawek | Pauza, a po decyzji użytkownika poprawne wznowienie |
| Ekran blokady i powiadomienie | Graj, pauza i nazwa sceny działają |
| Dekodowanie `.m4a` | Brak ciszy z paddingu na styku przy przenikaniu |

Jeśli react‑native‑audio‑api nie przejdzie testów w tle: plan B to własny moduł natywny Expo (AVAudioEngine i Oboe) z tym samym API sceny. Kosztuje więcej, ale format sceny i kreator zostają.

## Struktura projektu (propozycja)

```
app/                   # expo-router: (wizard)/step-1..3, scene/[id], settings
src/scene/             # typy, walidacja (schematy z docs/), patch → scena
src/engine/            # graf audio, tło z przenikaniem, szum, harmonogram, ruch
src/catalog/           # manifest, pobieranie, cache
src/api/               # klient backendu
backend/               # Workers: /scene, /patch, /sounds, limity
tools/samples/         # skrypty: generowanie w SFX v3, ffmpeg, manifest
docs/                  # te dokumenty
```

## Testy

- **Jednostkowe:** harmonogram z ziarnem RNG (rozkłady odstępów i serie), zastosowanie patcha, mapowanie kreatora na scenę.
- **Zestaw Luny:** 80–100 zdań → oczekiwane operacje. Uruchamiany przy każdej zmianie promptu albo modelu.
- **Audio:** automatyczne wykrywanie trzasku na styku przenikania (skok próbek i różnica widma) oraz test 8 h na urządzeniach.

## Źródła

- [OpenAI: GPT‑6 Luna](https://developers.openai.com/api/docs/models/gpt-6-luna), [cennik](https://developers.openai.com/api/docs/pricing)
- [9to5Mac: GPT‑6.2 Astra i Sol](https://9to5mac.com/2026/11/17/openai-upgrades-chatgpt-and-codex-with-new-gpt-6-2-astra-and-sol-models/), [OpenAI Community: GPT‑6.2](https://community.openai.com/t/gpt-6-2-astra-and-sol-are-now-available/1417531)
- [ElevenLabs: SFX v3 dla deweloperów](https://elevenlabs.io/blog/sfx-v3-for-developers), [modele](https://elevenlabs.io/docs/overview/models), [changelog 2.11.2026](https://elevenlabs.io/docs/changelog/2026/11/2), [API Create sound effect](https://elevenlabs.io/docs/api-reference/text-to-sound-effects/convert), [cennik API](https://elevenlabs.io/pricing/api)
- [Expo: expo‑audio](https://docs.expo.dev/versions/latest/sdk/audio/), [expo‑media‑session](https://docs.expo.dev/versions/unversioned/sdk/media-session.md), [SDK 58](https://expo.dev/changelog/sdk-58)
- [react‑native‑audio‑api: AudioBufferSourceNode](https://docs.swmansion.com/react-native-audio-api/docs/sources/audio-buffer-source-node/), [dobre praktyki](https://docs.swmansion.com/react-native-audio-api/docs/next/fundamentals/best-practices/), [PlaybackNotificationManager](https://docs.swmansion.com/react-native-audio-api/docs/system/playback-notification-manager), [zgłoszenie #1551](https://github.com/software-mansion/react-native-audio-api/issues/1551)
- [Rork Lab: expo‑audio milknie po 3 minutach](https://rorklab.net/en/articles/rork-dev/expo-audio-screen-lock-stop-three-layer-diagnosis), [LogRocket: Track Player vs expo‑audio](https://blog.logrocket.com/react-native-track-player-vs-expo-audio/)
