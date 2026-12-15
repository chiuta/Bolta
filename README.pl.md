# Bolta — planetarium offline

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Wersja:** 2.5.3 · **Ostatnia aktualizacja:** 22.11.2026

**Status:** stabilna (tryb czujników jest nowy i eksperymentalny na urządzeniach bez kompasu absolutnego) · **Offline:** w pełni (łącze do Eclipsa-2027 wymaga internetu, tylko po kliknięciu)

Języki interfejsu: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Bolta pokazuje niebo dla dowolnego miejsca na Ziemi i dowolnej chwili między rokiem 1900 a 2100: Słońce, Księżyc (z poprawnie narysowaną fazą), planety, 1627 gwiazd do wielkości gwiazdowej 5,0, gwiazdozbiory (z nazwami rumuńskimi i angielskimi), ekliptykę, równik, siatki współrzędnych i stylizowaną Drogę Mleczną. Oblicza wschód, górowanie i zachód, potrafi wypisać pobliskie zjawiska (fazy Księżyca, koniunkcje, opozycje, elongacje, pory roku, zaćmienia) z eksportem do `.ics` i ma osobną stronę poświęconą całkowitemu zaćmieniu Słońca z 2 sierpnia 2027 r., z warunkami lokalnymi, odliczaniem, symulacją tarcz i diagramem pasa całkowitości. Wszystko działa w przeglądarce, bez sieci.

![screenshot](screenshot.en.png)

Zrzut ekranu pokazuje rzeczywisty stan aplikacji dla Bukaresztu, 14 października 2026, 20:30 (UTC+3), z wybranym Saturnem; wszystkie wartości są liczone lokalnie, nic nie jest symulowane.

**Na żywo:** https://chiuta.github.io/apps/Bolta/

## Jak z niej korzystać

1. **Niebo.** Wybierz miejsce (wewnętrzna lista 282 miast, wpisane współrzędne — także w postaci `44°25′36″ N` — lub przycisk GPS) i chwilę (pole data/godzina, „Teraz”, kroki w przód/w tył, animacja od ×1 do ×100000, opcjonalnie odwrócona). Strefa czasowa pochodzi z `Intl`; dla współrzędnych wpisanych ręcznie można ją zmienić.
2. **Widok.** „Całe niebo” pokazuje całą półkulę (zenit pośrodku, północ u góry, wschód po lewej, jak mapa nieba oglądana od dołu); w przeciwnym razie widać okno o zmiennym polu widzenia. Rzut stereograficzny lub azymutalny równoodległościowy. Kółko myszy lub szczypanie powiększa, przeciąganie przesuwa widok. Sekcja „Wyświetlanie” włącza i wyłącza strony świata, horyzont, nazwy gwiazd i gwiazdozbiorów, linie, Drogę Mleczną, ekliptykę, równik, siatki horyzontalną i równikową, Neptuna/Plutona, atmosferę (niebo dzienne i zmierzch), refrakcję oraz graniczną wielkość gwiazdową.
3. **Obiekty.** Kliknij/dotknij obiekt lub szukaj po nazwie (także po rumuńskich nazwach gwiazdozbiorów): panel z rektascensją i deklinacją pozorną, wysokością, azymutem, wielkością gwiazdową, odległością, elongacją, fazą, wschodem/górowaniem/zachodem; „Pokaż mi” wyśrodkowuje widok, „Śledź” utrzymuje go wyśrodkowanym.
4. **Zjawiska.** Wybierasz przedział i kategorie; Bolta liczy w tle (bez blokowania strony), pokazuje tabelę w czasie lokalnym miejsca, „Przejdź do chwili” przenosi niebo do tej chwili, „Eksport .ics” pobiera kalendarz RFC 5545.
5. **Prognoza lokalna (nowość w 2.0).** Dla miejsca z karty Niebo Bolta przeszukuje wybrany okres (od 30 dni do 2 lat) w poszukiwaniu koniunkcji Księżyca z planetami i jasnymi gwiazdami zodiakalnymi, **zakryć** (Księżyc zakrywa planetę lub gwiazdę: czasy zniknięcia i ponownego pojawienia się, odpowiedni brzeg, wysokość Księżyca i stan nieba) oraz koniunkcji planeta–planeta; filtruj według widoczności (Księżyc nad horyzontem, Słońce poniżej −6°), progu i wielkości gwiazdowej gwiazd. „Pokaż na niebie” przechodzi do tej chwili, wybiera Księżyc i podąża za nim; „Eksport .ics” pobiera zjawiska. Paralaksa Księżyca jest uwzględniana dla Twojego miejsca, więc wyniki różnią się między miastami.
5b. **Tor i odtwarzanie nocy (nowość w 2.0).** Obok paska czasu „Tor” rysuje ślad wybranego Słońca, Księżyca lub planety wśród gwiazd (±6 h … ±180 dni, z czasem/datą na obu końcach i pośrodku); „Noc” przeskakuje do zachodu Słońca i odtwarza automatycznie aż do wschodu.
6. **Zaćmienie 2027.** Na początku ostrzeżenia dotyczące bezpieczeństwa; potem warunki lokalne (C1, maksimum, C4, wielkość, stopień zakrycia, wysokość Słońca, a w pasie całkowitości także C2/C3 z czasem trwania całkowitości), odliczanie, symulacja tarczy Księżyca na Słońcu, diagram pasa i tabela stopnia zakrycia obliczona dla miast Rumunii.
6. **Niebo słowami.** Tekstowy opis nieba i tabela z obiektami uporządkowanymi według wysokości, każdy z „Pokaż na niebie”.
7. **Miejsca i dane.** Zapisane miejsca, kopia zapasowa `.fff.json`, import, „Usuń wszystko”.
8. **Czerwony tryb nocny** (wybór motywu): wszystkie kolory, także na płótnie, stają się czerwone. Są też motyw jasny i ciemny (domyślnie zgodnie z systemem).
9a. **Tryb czujników (2.1.0, 📱 w prawym górnym rogu nieba).** Na telefonie lub tablecie niebo podąża za kierunkiem, w który kierujesz urządzenie: kierunek tylnej strony urządzenia jest obliczany z czujników orientacji (kompas i żyroskop, W3C `deviceorientation`), widok przełącza się z „całego nieba” na okno i jest przywracany po wyłączeniu trybu. **Nie używa aparatu ani sieci**; w iOS przeglądarka prosi o zgodę na czujniki ruchu po naciśnięciu przycisku. Jeśli urządzenie nie przesyła orientacji (np. komputer stacjonarny), tryb wyłącza się sam po 2,5 s. Ograniczenia: kompas podaje północ magnetyczną (bez korekty deklinacji), dokładność wynosi kilka stopni i zależy od kalibracji; jeśli urządzenie nie ma kompasu absolutnego, północ jest tylko przybliżona (informuje o tym komunikat). **Nie jest** to nakładka rzeczywistości rozszerzonej na obraz z aparatu (zob. „Niezaimplementowane” w `CHANGELOG.md`).
9b. **Szybki czerwony tryb nocny (2.1.0, 🔴).** Przycisk obok ⌂ włącza i wyłącza czerwony motyw (przywraca poprzedni motyw); sam czerwony motyw istniał już w wyborze motywu.
9c. **Korekta północy i tryb aparatu (2.2.0).** W trybie czujników pod niebem pojawia się panel: suwak −180°…+180° koryguje źle wskazujący kompas lub deklinację magnetyczną (nie jest korygowana automatycznie), a „Wyrównaj do Słońca/Księżyca” ustawia korektę na podstawie ciała nad horyzontem (skieruj na nie tył telefonu; nigdy nie patrz bezpośrednio na Słońce). „📷 Aparat (AR)” pokazuje tylny aparat pod przezroczystym płótnem nieba (aparat uruchamia się dopiero po kliknięciu, nic nie jest nagrywane ani wysyłane; pole widzenia ustawia się ręcznie, 20°–100°, więc zgodność z niebem jest przybliżona). Zatrzymanie AR lub trybu czujników kończy ścieżki aparatu.
9c. **Zobacz także: Eclipsa-2027.** Karta zaćmienia odsyła do [Eclipsa-2027](https://chiuta.github.io/Eclipsa-2027/), innej aplikacji o tym samym zaćmieniu (mapa pasa całkowitości). Obie aplikacje są różne i nie zostały połączone; Eclipsa-2027 odsyła z powrotem.
9. **Drukowanie i eksport.** „Drukuj” używa mapy jako wektorowego SVG; można pobrać SVG i PNG (z opcją odwróconych kolorów na papier).
10. **Klawiatura.** Płótnem można w pełni sterować: strzałki (przesuwanie widoku), `+`/`−`, `Home`, `Space` (animacja), `N` (teraz), `,` i `.` (krok), `F` (całe niebo), `G` (siatka), `C` (gwiazdozbiory), `0`–`8` (Słońce, Księżyc, planety), `Enter`, `Esc`, a karty przełącza się strzałkami.

## Czego NIE robi, i ograniczenia

- **To nie jest przyrząd nawigacyjny** i nie nadaje się do precyzyjnej astrofotografii ani do czasowych obserwacji zakryć: czasy w Prognozie są orientacyjne, na krawędzi pasa widoczności wynik zależy od kilku kilometrów i od profilu brzegu Księżyca (takie zjawiska są oznaczane „blisko granicy”), a wysokości są geometryczne, bez refrakcji.
- **Dokładność** jest taka, jak zadeklarowano w `fff-kit/docs/ephem.md`: pozycje pozorne Słońca i planet ≤ 3″ (Neptun ≤ 5″), Księżyc ≤ 1,5″, wschód/zachód Słońca ≤ 6 s i Księżyca ≤ 25 s względem modelu odniesienia, fazy Księżyca ≤ 30 s, w latach 1900–2100. Przyszłe ΔT jest niepewne (sekundy do 2035, minuty ku 2100). Aberracja dobowa, paralaksa gwiazdowa i lokalne ukształtowanie terenu nie są modelowane.
- **Gwiazdy:** tylko te o wielkości ≤ 5,0 (1627, z Hipparcosa); **nie ma obiektów NGC/Messiera**, komet, planetoid ani satelitów. Nazwy własne to nazwy IAU (156 gwiazd ≤ 3,0).
- **Droga Mleczna jest stylizowana** (model z macierzy galaktycznej, nie fotografia) i służy tylko do orientacji. Kolor nieba o zmierzchu, jasność i graniczna wielkość gwiazdowa w funkcji Słońca są przybliżeniami wizualnymi, a nie modelem fotometrycznym. Kolor gwiazd pochodzi ze wskaźnika B−V (przybliżenie).
- **Współrzędne miast** są zaokrąglone (≈ 0,01°); nie wymyślałem współrzędnych: lista zawiera tylko znane miasta. Aby uzyskać dokładność, wpisz własne współrzędne. Strefa czasowa pochodzi z bazy danych przeglądarki (`Intl`), więc strefy z nowymi zasadami mogą być nieaktualne w starych przeglądarkach.
- **Refrakcja** (Sæmundsson, 1010 hPa, 10 °C) jest opcjonalna i przybliżona przy horyzoncie.
- **Zjawiska:** koniunkcje Księżyc–planeta są geocentryczne (paralaksa Księżyca może przesunąć zbliżenie nawet o ~1° dla obserwatora); zaćmienia, poza tym z 2027 r., są tylko **oznaczane**, gdy nów/pełnia jest blisko węzła (|β| < 1,58°), bez typu i widoczności; zaćmienia Księżyca nie są szczegółowo obliczane. Zaćmienie 2027 jest jedynym liczonym z warunkami lokalnymi.
- **Zaćmienie 2027:** wartości są obliczone przez Boltę, **nie są oficjalne**; nie polegaj na nich przy zdejmowaniu filtra. Dla Rumunii margines błędu zadeklarowany w `docs/ephem.md`: kontakty i maksimum ≈ ±3 s względem niezależnego obliczenia odniesienia; stopień zakrycia ≤ 0,05 punktu procentowego (maks. 0,01 względem odniesienia) plus niepewność ΔT (≈ ±1 s ⇒ ±0,01 p.p.). Diagram pasa nie ma mapy podkładowej (tylko siatkę współrzędnych i miejscowości orientacyjne); granice strefy częściowej nie są obliczane. Symulacja tarcz ma charakter ilustracyjny (korona jest stylizowana).
- **Bezpieczeństwo:** nie patrz na Słońce bez filtrów z certyfikatem ISO 12312-2; w Rumunii zaćmienie jest tylko częściowe, więc filtr jest potrzebny przez cały czas.
- Przedział czasu jest ograniczony do 1900–2100; skanowanie zjawisk do najwyżej ~20 lat naraz.
- Tłumaczenia są automatyczne (zob. niżej).

## Prywatność

Działa lokalnie i niczego nie wysyła. CSP blokuje wszelkie połączenia sieciowe (`connect-src 'none'`). Pozycja GPS jest żądana **tylko** po naciśnięciu przycisku „Użyj mojej lokalizacji (GPS)” (z wcześniejszym wyjaśnieniem), jest używana jednorazowo i nie jest przesyłana. Lokalnie (localStorage, klucze `fff.bolta.*`) przechowywane są tylko język, motyw, opcje wyświetlania, ostatnie miejsce i zapisane miejsca. „Usuń wszystko” usuwa wszystko.

## Formaty

- **Wejście:** kopia zapasowa `.fff.json` (`{"format":"fff-bundle","schema":1,"app":"Bolta",…}`) z zapisanymi miejscami; współrzędne dziesiętne lub stopnie–minuty–sekundy (`44°25′36″ N`, `12.5 W`).
- **Wyjście:** `.ics` (RFC 5545: CRLF, wiersze składane co 75 bajtów UTF-8, escapowanie, unikalne UID), SVG, PNG, `.fff.json`, drukowanie.

## Techniczne

Jeden plik `index.html` (≈ 575 KiB), bez zewnętrznych bibliotek ani czcionek zewnętrznych. Moduły astronomiczne `ephem.js` i `ephem-stars.js` z `fff-kit` są **skopiowane inline, bez zmian**, aby aplikacja pozostała samowystarczalna; zestaw nie jest wstrzykiwany i nie jest modyfikowany.

- **Rysowanie:** płótno 2D. Rzut stereograficzny (k = 2/(1+Z)) lub azymutalny równoodległościowy (k = θ/sin θ) na ortonormalnej bazie widoku; w trybie „całego nieba” widok jest w zenicie (188,8° stereograficzny / 195,6° równoodległościowy). Horyzont jest próbkowanym wielokątem koła wielkiego alt = 0, a ziemia jest wypełniana regułą parzysty–nieparzysty.
- **Gwiazdy:** pozycje pochodzą z `starPosition` biblioteki (ruch własny, precesja, nutacja, aberracja). Dla szybkości w każdej klatce obliczana jest macierz obrotu z 3 wywołań bazowych oraz wektor aberracji pierwszego rzędu; różnica względem bezpośredniego wywołania dla każdej gwiazdy wynosi ≤ 0,16″ dla 4660 gwiazd w poniższych testach.
- **Niebo:** tło dzień/zmierzch/noc to obraz o niskiej rozdzielczości w funkcji wysokości Słońca; graniczna wielkość gwiazdowa w dzień spada; Droga Mleczna to model we współrzędnych galaktycznych.
- **Faza Księżyca:** terminator jest elipsą; orientacja to kierunek ku Słońcu po kole wielkim, na ekranie.
- **Zjawiska:** Księżyc próbkowany co 4 h, planety codziennie z interpolacją Catmulla–Roma, dopracowanie przez wyszukiwanie trójkowe/bisekcję; wykonanie w asynchronicznych porcjach. Pory roku przez bisekcję po długości Słońca.
- **Zaćmienie:** warunki lokalne z `E.eclipse.local` (elementy Bessela obliczane bezpośrednio z efemeryd); symulacja używa pola części wspólnej dwóch kół z topocentrycznym promieniem Księżyca (k = 0,2725076).
- **CSP:** `default-src 'none'; script-src` z haszami sha256 (przeliczonymi za pomocą `fff-kit/lib/csp.mjs`, 6 skryptów inline); `style-src 'unsafe-inline'` (styl jest inline w pliku); `img-src data: blob:` (wyeksportowany PNG, ikona); `worker-src blob:` i `media-src data: blob:` pozostają ze wspólnego szablonu, nieużywane; `connect-src 'none'`. Bez `eval`, bez inline handlerów. Bez poluzowania względem szablonu.
- **Testy** (`tests/test.mjs`, Playwright, sieć zablokowana, CSP zastosowane) porównują wyświetlane pozycje z biblioteką odniesienia w 20 chwilach/miejscach, sprawdzają rzut (gwiazda w zenicie pośrodku, rzut/odwrotność), fazy Księżyca 2026–2027 względem niezależnej implementacji Meeusa (rozdz. 49) i względem danych opublikowanych, znane opozycje/elongacje/pory roku, poprawność `.ics` (własny walidator i `icalendar` Pythona), zaćmienie 2027 (maksimum 10:07:50 TD, Luksor całkowite 380 s, Bukareszt 51,2%), axe-core (0 naruszeń w 3 motywach × 6 kartach), klawiaturę, urządzenia mobilne 360 px, eksport/import i wydajność renderowania.

**Zmierzona wydajność** (headless Chromium, renderowanie programowe, komputer współdzielony z innymi procesami, więc liczby są orientacyjne): 1627 gwiazd z liniami, nazwami i Drogą Mleczną, płótno 864×548: mediana pełnej klatki (obliczenia + rysowanie) ≈ 3,3 ms (≈ 300 klatek/s teoretycznie), średnia ≈ 15 ms z powodu sporadycznych przerw obciążonej maszyny; w pętli `requestAnimationFrame` z animacją zmierzono pod obciążeniem ≈ 48 klatek/s. Cel 60 klatek/s jest osiągany na medianie, nie jest gwarantowany na obciążonym urządzeniu.

## Podmioty trzecie

Wbudowany kod astronomiczny pochodzi z `fff-kit` (źródła i licencje w `fff-kit/THIRD-PARTY.md`):

- **VSOP87D** (Bretagnon & Francou 1988; CDS VI/81), wyodrębniony przez `astronomia` (Sonia Keys, commenthol) — wolne dane naukowe; pakowanie na licencji MIT.
- **ELP/MPP02** (Chapront & Francou 2002) i tablice **Meeusa** (*Astronomical Algorithms*, wyd. 2: Księżyc, nutacja, Pluton) — współczynniki liczbowe z cytowaniem; transkrypcja z `astronomia` (MIT).
- **ΔT:** wielomiany Espenaka–Meeusa (NASA TP-2006-214141, publiczne) i tabela IERS 1973–2027 (dane publiczne).
- **Katalog gwiazd:** Hipparcos, nowa redukcja (van Leeuwen 2007; ESA — dane publiczne), przez `hipparcos-catalog` (MIT); V, B−V, oznaczenia, figury gwiazdozbiorów z **d3-celestial** (Olaf Frohn, BSD-3-Clause), pochodzące z XHIP i listy IAU WGSN.
- Rumuńskie nazwy gwiazdozbiorów są zwyczajowe/proponowane, **nie są oficjalną nomenklaturą**.

Teksty licencji, wymagane przy redystrybucji:

```
astronomia — The MIT License (MIT)
Copyright (c) 2013 Sonia Keys
Copyright (c) 2016 Commenthol

Permission is hereby granted, free of charge, to any person obtaining a copy of
this software and associated documentation files (the "Software"), to deal in
the Software without restriction, including without limitation the rights to
use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of
the Software, and to permit persons to whom the Software is furnished to do so,
subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS
FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER
IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

```
d3-celestial — BSD-3-Clause
Copyright (c) 2015, Olaf Frohn
All rights reserved.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

Hipparcos (ESA) jest rozpowszechniany jako dane publiczne; JPL DE421/DE423 posłużyły tylko do weryfikacji biblioteki (w `fff-kit`), nie są dołączone.

## Tłumaczenia

Interfejs ma 8 języków: rumuński (domyślny) i angielski, napisane przez autora; francuski, włoski, hiszpański, portugalski, węgierski i niemiecki to tłumaczenia automatyczne, niezweryfikowane przez native speakerów. Nazwy gwiazdozbiorów podano po rumuńsku i angielsku.

## Licencja

MIT — zob. plik `LICENSE` w katalogu głównym repozytorium. Składniki podmiotów trzecich pozostają na własnych licencjach, wymienionych powyżej.

## Historia

- **2.2.0 — 2026-10-27** (poprzednia: v2.1.0): korekta północy (suwak, wyrównanie do Słońca/Księżyca) i tryb aparatu (AR). Zob. `CHANGELOG.md`.
- **2.1.0 — 2026-10-27** (poprzednia: v1.1.2): tryb czujników (📱), szybki czerwony tryb nocny (🔴), łącze do Eclipsa-2027. Zob. `CHANGELOG.md`.
- **1.1.2 — 2026-10-19:** przycisk „← wróć do <source>” dla `from=terra|orarium|vatra|fieldobserver|nota-zero` (8 języków; inne wartości są ignorowane). Parametr `from` nie jest zapisywany.
- **1.1.1 — 2026-10-18:** miejsce z łącza obowiązuje tylko w sesji, `#t&ll` bez karty, rzeczywista walidacja daty.
- **1.1.0 — 2026-10-18:** głębokie łącze `#sky&t=&ll=`.
- **1.0.0 — 2026-10-14:** pierwsza wersja.

## Głębokie łącza

`#sky&t=2087-05-17T02:35:00Z&ll=59.9139,10.7522` otwiera niebo we wskazanej chwili (UTC, 1900–2100) i miejscu; nieprawidłowe parametry (w tym nieistniejące daty, jak 2026-02-31) są ignorowane, z komunikatem. Miejsce z łącza obowiązuje tylko w bieżącej sesji: nie jest zapisywane i nie zastępuje Twojego miejsca (używana jest strefa czasowa urządzenia). Łącze działa także bez nazwy karty (`#t=…&ll=…`). `#<tab>` (sky, events itd.) pozostaje ważne.
- **2.0.0 — 2026-10-26:** „Niebo w czasie”: karta Prognoza (koniunkcje Księżyc–planeta/gwiazda, zakrycia ze zniknięciem i ponownym pojawieniem się, koniunkcje planeta–planeta, dla wybranego miejsca, z paralaksą Księżyca), tor wśród gwiazd dla wybranego obiektu oraz przycisk „Noc” (zachód → wschód Słońca odtwarzany automatycznie).
