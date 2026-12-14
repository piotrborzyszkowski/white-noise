# 01 · Rynek i konkurencja

> Stan na grudzień 2026. Ceny i funkcje konkurencji pochodzą z wyszukiwania: ze stron sklepów, porównywarek i blogów. Nie instalowałem tych aplikacji. Przed decyzjami cenowymi sprawdź je w App Store i Google Play.

## Najważniejsze wnioski

1. **Biblioteka dźwięków, mikser i timer to już standard.** Oferuje je dziś prawie każda aplikacja z szumami, w tym darmowe i open source (Noice, Moodist). Sama ich obecność nie wyróżni produktu.
2. **„Opisz dźwięk, AI go wygeneruje” też przestaje być nowością.** LumaSleep, SleepFlow, Ohra, Uyqu i Scapeso już to robią. Generują jednak *pojedynczy klip*, najczęściej 30‑sekundowy, a nie scenę, którą da się potem poprawiać.
3. **Wolne miejsce: scena, którą poprawiasz jednym zdaniem.** Nie znalazłem nikogo, kto łączy (a) scenę z warstw z harmonogramem zdarzeń („ptak rzadko, daleko, seriami”) i (b) poprawki zwykłym językiem, które zmieniają istniejącą scenę bez ponownego generowania dźwięku. To jest wasz wyróżnik i hipoteza do sprawdzenia w MVP.
4. **Drugi wyróżnik, łatwy do pominięcia: brak powtarzalności.** Przy 8 godzinach odtwarzania pętla 30‑sekundowa robi się słyszalna. Harmonogram zdarzeń z wariantami próbek wprost rozwiązuje problem, na który narzekają użytkownicy prostych odtwarzaczy pętli.
5. **Ryzyko sklepu:** Apple od czerwca 2026 ostrzej stosuje wytyczną 4.3(b) wobec „nasyconych kategorii”. Aplikacja z szumami musi od pierwszego ekranu wyglądać na coś innego niż kolejny odtwarzacz pętli.

## Wielkość rynku

Raporty firm badawczych mocno się różnią, bo każda inaczej definiuje kategorię. Traktuj je jako rząd wielkości, nie jako fakt.

| Zakres | Szacunek | Źródło |
|---|---|---|
| Aplikacje z dźwiękami do snu, szeroko | ok. 1,9 mld USD (2026), CAGR ~16,6% do 2035 | Market Reports World |
| To samo, inna metodologia | 2,87 mld USD (2025), CAGR 11,7% do 2033 | Allied / DataHorizzon |
| Wąsko: aplikacje z białym szumem | 675,5 mln USD (2025), CAGR 11,5% do 2032 | PMarket Research |
| Udział subskrypcji w przychodach | 74,9% (2025) | PMarket Research |
| Nisza: szum dla niemowląt | ok. 0,3 mld USD (2025) | Market Intelo |

Wniosek praktyczny: rynek jest duży i dojrzały, a przychód pochodzi głównie z subskrypcji. Nowy gracz nie zawalczy ceną. Musi mieć wyraźnie inny sposób użycia.

## Mapa konkurencji

### Klasyczne odtwarzacze i miksery

| Aplikacja | Model i cena (orientacyjnie) | Mocna strona | Słabość, czyli Wasza szansa |
|---|---|---|---|
| **myNoise** | Web za darmo z dotacjami, aplikacje płatne | Najgłębsza kontrola, suwaki pasm częstotliwości, kalibracja | Interfejs dla „majsterkowiczów”, przytłacza. Bez języka naturalnego |
| **Noisli** | Freemium, Pro ok. 8–10 €/mies. | Prosty mikser do pracy i skupienia | Darmowy plan: 16 dźwięków, 1,5 h dziennie. Statyczne pętle |
| **Dark Noise** (iOS) | Jednorazowo ok. 6–10 USD | Kolory szumu, automatyzacje Apple, brak subskrypcji | Tylko iOS. Pętle bez logiki zdarzeń |
| **BetterSleep** | ok. 60 USD/rok lub 10 USD/mies. | Ponad 300 dźwięków, 12 warstw, śledzenie snu | Przeładowana, agresywny paywall, trudno znaleźć „swój” dźwięk |
| **White Noise Lite** (TMSOFT) | Darmowa z reklamami | Klasyk, często polecany jako „domyślny” | Przestarzała, mało kontroli |
| **Calm / Headspace** | Subskrypcja (pejzaże dźwiękowe jako dodatek) | Marka, treści prowadzone | Pejzaże są dodatkiem, nie produktem |

### Generatywne i „AI”

| Aplikacja | Co robi | Uwagi |
|---|---|---|
| **Endel** | Adaptacyjna muzyka generatywna (pora dnia, tętno). Od 35 do 120 USD/rok, dożywotnio ok. 125 USD | To muzyka, a nie natura. Użytkownik niewiele kontroluje |
| **LumaSleep** | „AI Sound Studio”: wpisujesz opis, dostajesz 30‑sekundowy klip do biblioteki | Najbliżej Waszego pomysłu, ale wynikiem jest klip, nie scena |
| **SleepFlow** | Opisz dźwięk, AI generuje ścieżkę ambient | j.w. |
| **Ohra** | Własne pejzaże z opisu atmosfery | j.w. |
| **Uyqu** | „AI Compose” w planie Pro. Za darmo 7 generacji na 7 dni | Pokazuje, że darmowe generacje trzeba limitować |
| **AI Sleep Sounds & White Noise** | Atmosfera, warstwa, intensywność i ton Hz | Kreator „klikany”, bez języka naturalnego |
| **Scapeso** (iOS/Android) | Mikser plus generowanie efektów z tekstu | Najbliżej „mikser + AI”, ale nastawiony na ogólny ambient |
| **Noiz** (web, B2B) | Soundscape z opisu, pętle i stemy | Dla twórców gier i wideo, nie dla konsumentów |

### Open source (dobre źródło inspiracji i benchmark funkcji)

- **Noice** (Android, GPL‑3.0, freemium): miksowanie, timer, presety, płatne klipy offline.
- **Moodist** (web): 54 dźwięki, prosty mikser, licencja do sprawdzenia (źródła podają różnie MIT i GPL‑3.0).
- **Blanket**, **SoundAura**: proste miksery.

> Uwaga licencyjna: kod na GPL‑3.0 (Noice) możecie czytać dla inspiracji. Kopiowanie go do zamkniętej aplikacji wymusza otwarcie Waszego kodu.

## Gdzie jest luka

| Potrzeba użytkownika | Jak rozwiązuje to rynek | Co możecie zrobić lepiej |
|---|---|---|
| „Chcę konkretne miejsce, nie suwak z 40 ikonami” | Siatka ikon i suwaków | Kreator w 3 krokach, który kończy się gotową sceną |
| „Ten ptak mnie wkurza” | Szukasz suwaka, nie wiesz, który to | Zdarzenie podświetla swoją warstwę. Lista „Co to było?” i poprawka jednym dotknięciem lub zdaniem |
| „Mniej szumu, więcej liści, ptaki rzadziej” | Trzy osobne suwaki | Jedno zdanie zmienia scenę. Aplikacja pokazuje, co dokładnie zmieniła, i pozwala cofnąć |
| „Po godzinie słyszę, że to pętla” | Pętla 30 s – 3 min | Tło jako pętla i zdarzenia z harmonogramu z wariantami. Scena nie powtarza się dosłownie |
| „Nie chcę, żeby coś mnie wybudziło” | Głośność ustawiasz sam | Tryb „Sen”: zdarzenia mają limit głośności względem tła, a odległe są łagodniejsze |

## Pozycjonowanie (propozycja)

**Jedno zdanie:** *Opisz miejsce, w którym chcesz zasnąć. Potem popraw je jednym zdaniem.*

Kim są pierwsi użytkownicy:

1. **Lekki sen w hałaśliwym mieście.** Chce zagłuszyć ulicę i sąsiadów, ale biały szum go męczy. Chce czegoś naturalnego.
2. **Praca w skupieniu** w domu albo w open space. Chce tła bez nagłych dźwięków, które rozpraszają.
3. **Wieczorny relaks i wyciszenie.** Ceni klimat sceny, np. dżunglę po deszczu, i lubi się nią bawić.

Świadomie *nie* na start:

- **Szum dla niemowląt.** Oczekiwania dotyczące bezpieczeństwa są tu wysokie, a aplikacje z szumem bywają najgłośniejsze. Szczegóły w sekcji ryzyk.
- **Szumy uszne i tinnitus.** To grozi deklaracjami medycznymi. Zostawcie tę grupę na później, po konsultacji.

## Monetyzacja (propozycja do walidacji)

Rynek płaci w subskrypcjach, ale spora grupa ludzi świadomie szuka aplikacji bez subskrypcji (Dark Noise, artykuły „no subscription alternatives”). Koszt AI jest u Was zmienny, bo generowanie dźwięków kosztuje, więc limity są potrzebne.

| | Darmowo | Premium |
|---|---|---|
| Miejsca z katalogu (na MVP: Dżungla, Deszcz za oknem, Czysty szum) | ✓ wszystkie | ✓ |
| Kreator i pełny mikser | ✓ | ✓ |
| Timer, odtwarzanie w tle | ✓ | ✓ |
| Poprawki zdaniem (Luna) | np. 20 dziennie (koszt jest pomijalny, a limit chroni przed nadużyciami) | bez limitu (z ochroną przed nadużyciami) |
| Nowe dźwięki spoza katalogu (ElevenLabs) | ✗ albo 1 na tydzień na próbę | np. 20 miesięcznie |
| Zapisane sceny | 3 | bez limitu |
| Pobieranie offline | katalog | katalog i własne dźwięki |

Ceny do testów: [CENA MIES.] / [CENA ROK] / [CENA DOŻYWOTNIA]. Dla odniesienia: Noisli Pro ok. 8–10 €/mies., BetterSleep ok. 60 USD/rok, Endel do 120 USD/rok, Dark Noise jednorazowo 6–10 USD.

Koszt AI na użytkownika liczę w [04-architektura.md](04-architektura.md#koszty). Luna kosztuje ułamki centa, a jedynym realnym kosztem jest generowanie nowych dźwięków.

## Ryzyka

| Ryzyko | Skąd | Co robić |
|---|---|---|
| **Odrzucenie w App Store (4.3 Spam)** | Apple od 06.2026 ostrzej traktuje aplikacje w nasyconych kategoriach. Na forach są przypadki odrzuceń mimo unikalnych funkcji | Unikalność widoczna od pierwszego ekranu: kreator, scena, poprawka zdaniem. Notatki dla recenzenta z nagraniem ekranu. Żadnego szablonowego UI |
| **Deklaracje zdrowotne** | Badanie Penn Medicine (*Sleep*, 2026): różowy szum na poziomie 50 dB skrócił sen REM o ok. 19 min. Próba była mała (25 osób), a badanie trwało 7 nocy w laboratorium | Żadnych obietnic typu „lepszy sen”. Rozsądne domyślne głośności. Timer z wyciszaniem. Szum syntetyczny domyślnie wyłączony w scenach natury |
| **Głośność, zwłaszcza przy dzieciach** | Badania Erbele i in.: część urządzeń i aplikacji z szumem osiąga do 85 dB, a aplikacje bywały najgłośniejsze. AAP zaleca jak najmniejszą głośność i jak największą odległość | Limit głośności zdarzeń względem tła. Ostrzeżenie przy wysokiej głośności w trybie „Sen”. Nie reklamować dla niemowląt w MVP |
| **Licencja na dźwięki z AI** | ElevenLabs: wygenerowane efekty są royalty‑free do użytku komercyjnego tylko na płatnym planie. Regulamin zakazuje używania wyników do budowy „konkurencyjnych produktów” | Płatny plan od pierwszego dnia. **Przed startem sprawdzić z prawnikiem**, czy aplikacja z biblioteką wygenerowanych dźwięków nie podpada pod ten zakaz |
| **Model wycofany w trakcie** | SFX v2 będzie wyłączony 1 marca 2027 | Budować tylko na `eleven_text_to_sound_v3`. Katalog generować z góry i trzymać u siebie |
| **Kopiowanie przez dużych** | Calm albo BetterSleep mogą dodać „AI” | Szybkość, jakość edycji sceny, dobra marka. Ich przewaga to treści, Wasza to interakcja |

## Źródła

- [Sleep Foundation: best white noise apps](https://www.sleepfoundation.org/best-sleep-apps/best-white-noise-apps)
- [Knowledgelib: Best White Noise and Sleep Sound Apps (2026)](https://knowledgelib.io/home/sleep/white-noise-apps/2026)
- [Mindful Suite: Soundscape Apps 2026](https://www.mindfulsuite.com/reviews/best-soundscape-apps)
- [Goals and Progress: White Noise Focus Apps 2026](https://goalsandprogress.com/white-noise-focus-apps/)
- [getseam: Noisli alternatives](https://getseam.app/blog/noisli-alternative), [Endel alternatives](https://getseam.app/blog/endel-alternative)
- [Toolfinder: Endel alternatives](https://toolfinder.com/alternatives/endel)
- [myNoise w App Store](https://apps.apple.com/us/app/-/id1523675125)
- [LumaSleep](https://www.lumasleep.ai/), [Ohra](https://apps.apple.com/us/app/ohra-ai-generated-soundscapes/id6749785767), [Uyqu](https://apps.apple.com/ng/app/uyqu-ai-sleep-sounds-composer/id6791084417), [AI Sleep Sounds & White Noise](https://apps.apple.com/us/app/ai-sleep-sounds-white-noise/id6758606177), [Scapeso](https://scapeso.com/), [SleepFlow](https://www.tinykit.app/sleepflow), [Noiz](https://noiz.ai/use-cases/en/soundscape-generator)
- [Noice (GitHub)](https://github.com/ashutoshgngwr/noice), [AlternativeTo: Moodist](https://alternativeto.net/software/moodist-ambient-sounds/)
- Rynek: [Market Reports World](https://www.marketreportsworld.com/market-reports/sleep-sound-app-market-14728888), [DataHorizzon](https://datahorizzonresearch.com/sleep-sound-music-apps-market-78491), [Verified Market Research](https://www.verifiedmarketresearch.com/product/white-noise-apps-market/), [Allied Market Research](https://www.alliedmarketresearch.com/sleep-sound-app-market-A117321), [Market Intelo](https://marketintelo.com/report/nursery-white-noise-app-market)
- App Store: [MacRumors, 06.2026: stricter rules for low-quality apps](https://macrumors.com/2026/06/09/app-store-guidelines-low-quality-apps/), [Apple Developer Forums: 4.3(b)](https://developer.apple.com/forums/thread/821663)
- Zdrowie: [Penn Medicine: pink noise reduces REM sleep](https://www.pennmedicine.org/news/pink-noise-reduces-rem-sleep-and-may-harm-sleep-quality), [Axios](https://www.axios.com/2026/03/06/pink-noise-sound-baby-sleep-study), [Consumer Reports: white noise for babies](https://www.consumerreports.org/babies-kids/bassinets/white-noise-for-babies-its-confusing-a3417127276), [WebMD](https://www.webmd.com/parenting/baby/news/20240716/cm/white-noise-for-babies-sleep-aid-or-potential-hazard)
- ElevenLabs: [cennik API](https://elevenlabs.io/pricing/api), [Sound Effects](https://elevenlabs.io/sound-effects)
