# Bolta — planetarij bez interneta

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzija:** 2.5.3 · **Posljednje ažuriranje:** 2026-11-22

**Stanje:** stabilno (način rada sa senzorima nov je i eksperimentalan na uređajima bez apsolutnog kompasa) · **Bez interneta:** potpuno (poveznica na Eclipsa-2027 treba internet, samo kad kliknete na nju)

Jezici sučelja: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Bolta prikazuje nebo za bilo koje mjesto na Zemlji i bilo koji trenutak između 1900. i 2100.: Sunce, Mjesec (s ispravno nacrtanom mijenom), planete, 1627 zvijezda do prividne magnitude 5,0, zviježđa (s rumunjskim i engleskim nazivima), ekliptiku, ekvator, mreže i stiliziranu Mliječnu stazu. Izračunava izlazak, prolaz kroz meridijan i zalazak, može ispisati obližnje događaje (mijene Mjeseca, konjunkcije, opozicije, elongacije, godišnja doba, pomrčine) s izvozom u `.ics` te ima posebnu stranicu za potpunu pomrčinu Sunca 2. kolovoza 2027., s lokalnim okolnostima, odbrojavanjem, simulacijom diskova i dijagramom pojasa potpunosti. Sve radi u pregledniku, bez mreže.

![screenshot](screenshot.en.png)

Snimka zaslona prikazuje stvarno stanje aplikacije za Bukurešt, 14. listopada 2026., 20:30 (UTC+3), s odabranim Saturnom; sve se vrijednosti izračunavaju lokalno, ništa nije simulirano.

**Uživo:** https://chiuta.github.io/apps/Bolta/

## Kako se koristi

1. **Nebo.** Odaberite mjesto (interni popis od 282 grada, koordinate koje upišete — i u obliku `44°25′36″ N` —, ili gumb za GPS) i trenutak (polje datuma/vremena, „Sada”, koraci naprijed/natrag, animacija od ×1 do ×100000, po želji obrnuta). Vremenska zona dolazi iz `Intl`; za ručno unesene koordinate možete je promijeniti.
2. **Prikaz.** „Cijelo nebo” prikazuje cijelu hemisferu (zenit u sredini, sjever gore, istok lijevo, kao nebeska karta gledana odozdo); inače vidite prozor s promjenjivim vidnim poljem. Stereografska ili azimutna ekvidistantna projekcija. Kotačić miša ili stezanje prstima mijenja povećanje, povlačenje pomiče prikaz. Odjeljak „Prikaz” uključuje i isključuje strane svijeta, horizont, nazive zvijezda i zviježđa, linije, Mliječnu stazu, ekliptiku, ekvator, azimutno-visinsku i ekvatorsku mrežu, Neptun/Pluton, atmosferu (dnevno nebo i sumrak), refrakciju i graničnu magnitudu.
3. **Objekti.** Kliknite/dodirnite objekt ili pretražujte po nazivu (uključujući rumunjske nazive zviježđa): ploča s prividnom rektascenzijom i deklinacijom, visinom, azimutom, magnitudom, udaljenošću, elongacijom, mijenom, izlaskom/prolazom/zalaskom; „Pokaži mi” centrira prikaz, „Prati” ga drži centriranim.
4. **Događaji.** Birate razdoblje i kategorije; Bolta računa u pozadini (bez blokiranja stranice), prikazuje tablicu u lokalnom vremenu mjesta, „Skoči na trenutak” vodi nebo na taj trenutak, „Izvezi .ics” preuzima kalendar prema RFC-u 5545.
5. **Lokalna prognoza (novo u 2.0).** Za mjesto s kartice Nebo Bolta u odabranom razdoblju (od 30 dana do 2 godine) traži konjunkcije Mjeseca s planetima i svijetlim zodijačkim zvijezdama, **zakrivanja** (Mjesec zakriva planet ili zvijezdu: trenuci nestanka i ponovnog pojavljivanja, zahvaćeni rub, visina Mjeseca i stanje neba) i konjunkcije planet–planet; filtrirajte prema vidljivosti (Mjesec iznad horizonta, Sunce ispod −6°), pragu i magnitudi zvijezde. „Prikaži na nebu” skače na trenutak, odabire Mjesec i prati ga; „Izvezi .ics” preuzima događaje. Paralaksa Mjeseca primjenjuje se za vaše mjesto, pa se rezultati razlikuju od grada do grada.
5b. **Putanja i reprodukcija noći (novo u 2.0).** Pokraj trake vremena „Putanja” crta trag odabranog Sunca, Mjeseca ili planeta među zvijezdama (±6 h … ±180 dana, s vremenom/datumom na oba kraja i u sredini); „Noć” skače na zalazak i automatski reproducira do izlaska.
6. **Pomrčina 2027.** Prvo dolaze sigurnosna upozorenja; zatim lokalne okolnosti (C1, maksimum, C4, magnituda, zaklonjenost, visina Sunca, a u pojasu potpunosti i C2/C3 s trajanjem potpunosti), odbrojavanje, simulacija diska Mjeseca preko Sunca, dijagram pojasa i tablica zaklonjenosti izračunate za gradove Rumunjske.
6. **Nebo riječima.** Tekstualni opis neba i tablica s objektima poredanima po visini, svaki s „Prikaži na nebu”.
7. **Mjesta i podaci.** Spremljena mjesta, sigurnosna kopija `.fff.json`, uvoz, „Izbriši sve”.
8. **Crveni noćni način** (odabir teme): sve boje, uključujući one u platnu (canvas), postaju crvene. Postoje i svijetla i tamna tema (prema zadanim postavkama prati sustav).
9a. **Način rada sa senzorima (2.1.0, 📱 gore desno na nebu).** Na telefonu ili tabletu nebo prati kamo usmjerite uređaj: smjer stražnje strane uređaja izračunava se iz senzora orijentacije (kompas i žiroskop, W3C `deviceorientation`), prikaz se s „cijelog neba” prebacuje na prozor i vraća se kad isključite način rada. Ne koristi **ni kameru ni mrežu**; na iOS-u preglednik traži dopuštenje za senzore kretanja kad pritisnete gumb. Ako uređaj ne šalje orijentaciju (npr. stolno računalo), način rada sam se isključuje nakon 2,5 s. Ograničenja: kompas daje magnetski sjever (bez korekcije deklinacije), točnost je nekoliko stupnjeva i ovisi o kalibraciji; ako uređaj nema apsolutni kompas, sjever je samo približan (poruka to navodi). **Nije** to sloj proširene stvarnosti na slici kamere (vidi „Not implemented” u `CHANGELOG.md`).
9b. **Brzi crveni noćni način (2.1.0, 🔴).** Gumb pokraj ⌂ uključuje i isključuje crvenu temu (vraća prethodnu temu); sama crvena tema već je postojala u odabiru teme.
9c. **Korekcija sjevera i način rada s kamerom (2.2.0).** U načinu rada sa senzorima ispod neba pojavljuje se ploča: klizač −180°…+180° ispravlja neprecizan kompas ili magnetsku deklinaciju (ne ispravlja se automatski), a „Poravnaj sa Suncem/Mjesecom” postavlja korekciju prema tijelu iznad horizonta (usmjerite stražnju stranu telefona prema njemu; nikada ne gledajte izravno u Sunce). „📷 Kamera (AR)” prikazuje stražnju kameru ispod prozirnog platna (canvas) neba (kamera se pokreće samo na klik, ništa se ne snima niti šalje; vidno se polje postavlja ručno, 20°–100°, pa je podudaranje s nebom približno). Zaustavljanje AR-a ili načina rada sa senzorima prekida tokove kamere.
9c. **Vidi i: Eclipsa-2027.** Kartica pomrčine povezuje na [Eclipsa-2027](https://chiuta.github.io/Eclipsa-2027/), drugu aplikaciju o istoj pomrčini (karta pojasa potpunosti). Dvije su aplikacije različite i nisu spojene; Eclipsa-2027 povezuje natrag.
9. **Ispis i izvoz.** „Ispis” koristi kartu kao vektorski SVG; SVG i PNG mogu se preuzeti (s mogućnošću obrnutih boja za papir).
10. **Tipkovnica.** Platnom (canvas) može se u potpunosti upravljati: strelice (pomicanje prikaza), `+`/`−`, `Home`, `Space` (animacija), `N` (sada), `,` i `.` (korak), `F` (cijelo nebo), `G` (mreža), `C` (zviježđa), `0`–`8` (Sunce, Mjesec, planeti), `Enter`, `Esc`, a kartice se mijenjaju strelicama.

## Što NE radi, i ograničenja

- **Nije navigacijski instrument** i nije prikladna za preciznu astrofotografiju ni za vremenski točna promatranja zakrivanja: vremena u prognozi su okvirna, na rubu pojasa vidljivosti ishod ovisi o nekoliko kilometara i o profilu ruba Mjeseca (takvi su događaji označeni „blizu granice”), a visine su geometrijske, bez refrakcije.
- **Preciznost** je onakva kakva je navedena u `fff-kit/docs/ephem.md`: prividni položaji Sunca i planeta ≤ 3″ (Neptun ≤ 5″), Mjesec ≤ 1,5″, izlazak/zalazak Sunca ≤ 6 s i Mjeseca ≤ 25 s u odnosu na referentni model, mijene Mjeseca ≤ 30 s, u razdoblju 1900–2100. Budući ΔT je nesiguran (sekunde do 2035., minute prema 2100.). Dnevna aberacija, zvjezdana paralaksa i lokalni teren nisu modelirani.
- **Zvijezde:** samo one s magnitudom ≤ 5,0 (1627, iz Hipparcosa); **nema NGC/Messierovih objekata**, kometa, asteroida ni satelita. Vlastiti nazivi su IAU-ovi (156 zvijezda ≤ 3,0).
- **Mliječna staza je stilizirana** (model iz galaktičke matrice, a ne fotografija) i služi samo za orijentaciju. Boja sumračnog neba, svjetlina i granična magnituda u ovisnosti o Suncu vizualne su aproksimacije, a ne fotometrijski model. Boja zvijezda dolazi iz indeksa B−V (aproksimacija).
- **Koordinate gradova** zaokružene su (≈ 0,01°); nisam izmišljao koordinate: popis sadrži samo poznate gradove. Za preciznost unesite vlastite koordinate. Vremenska zona dolazi iz baze podataka preglednika (`Intl`), pa zone s novim pravilima mogu biti zastarjele u starim preglednicima.
- **Refrakcija** (Sæmundsson, 1010 hPa, 10 °C) neobavezna je i približna blizu horizonta.
- **Događaji:** konjunkcije Mjesec–planet geocentrične su (paralaksa Mjeseca može pomaknuti približavanje do ~1° za promatrača); pomrčine, osim one iz 2027., samo se **označavaju** kad je mlađak/uštap blizu čvora (|β| < 1,58°), bez vrste i vidljivosti; pomrčine Mjeseca ne računaju se detaljno. Pomrčina 2027. jedina je izračunata s lokalnim okolnostima.
- **Pomrčina 2027.:** vrijednosti je izračunala Bolta, **nisu službene**; ne oslanjajte se na njih da biste skinuli filtar. Za Rumunjsku, granica pogreške navedena u `docs/ephem.md`: kontakti i maksimum ≈ ±3 s u odnosu na neovisni referentni izračun; zaklonjenost ≤ 0,05 postotnih bodova (maks. 0,01 u odnosu na referentnu vrijednost) plus nesigurnost ΔT (≈ ±1 s ⇒ ±0,01 p.b.). Dijagram pojasa nema podlogu karte (samo koordinatnu mrežu i orijentirna naselja); granice djelomične zone nisu izračunate. Simulacija diskova je ilustrativna (korona je stilizirana).
- **Sigurnost:** ne gledajte u Sunce bez filtara s certifikatom ISO 12312-2; u Rumunjskoj je pomrčina samo djelomična, pa je filtar potreban cijelo vrijeme.
- Vremenski raspon ograničen je na 1900–2100; pretraga događaja na najviše ~20 godina odjednom.
- Prijevodi su automatski (vidi dolje).

## Privatnost

Radi lokalno i ništa ne šalje. CSP blokira svaku mrežnu vezu (`connect-src 'none'`). GPS položaj traži se **samo** kad pritisnete gumb „Koristi moju lokaciju (GPS)” (uz prethodno objašnjenje), koristi se jednom i ne prenosi se. Lokalno (localStorage, ključevi `fff.bolta.*`) čuvaju se samo jezik, tema, opcije prikaza, posljednje mjesto i spremljena mjesta. „Izbriši sve” uklanja sve.

## Formati

- **Ulaz:** sigurnosna kopija `.fff.json` (`{"format":"fff-bundle","schema":1,"app":"Bolta",…}`) sa spremljenim mjestima; decimalne koordinate ili stupnjevi–minute–sekunde (`44°25′36″ N`, `12.5 W`).
- **Izlaz:** `.ics` (RFC 5545: CRLF, retci prelomljeni na 75 UTF-8 bajtova, izbjegavanje znakova, jedinstveni UID-ovi), SVG, PNG, `.fff.json`, ispis.

## Tehnički podaci

Jedna datoteka `index.html` (≈ 575 KiB), bez vanjskih biblioteka ili vanjskih fontova. Astronomski moduli `ephem.js` i `ephem-stars.js` iz `fff-kit` **kopirani su ugrađeno, neizmijenjeni**, kako bi aplikacija ostala samostalna; komplet se ne ubacuje i ne mijenja se.

- **Crtanje:** 2D platno (canvas). Stereografska projekcija (k = 2/(1+Z)) ili azimutna ekvidistantna (k = Θ/sin Θ) na ortonormiranoj bazi prikaza; u načinu „cijelo nebo” prikaz je u zenitu (188,8° stereografska / 195,6° ekvidistantna). Horizont je uzorkovani poligon velike kružnice alt = 0, a tlo se popunjava pravilom parno–neparno (even–odd).
- **Zvijezde:** položaji dolaze iz funkcije `starPosition` biblioteke (vlastito gibanje, precesija, nutacija, aberacija). Radi brzine, u svakom se okviru izračunava rotacijska matrica iz 3 osnovna poziva i vektor aberacije prvog reda; razlika u odnosu na izravni poziv za svaku zvijezdu iznosi ≤ 0,16″ na 4660 zvijezda u testovima u nastavku.
- **Nebo:** pozadina dan/sumrak/noć slika je niske razlučivosti kao funkcija visine Sunca; granična magnituda danju pada; Mliječna staza je model u galaktičkim koordinatama.
- **Mijena Mjeseca:** terminator je elipsa; orijentacija je smjer prema Suncu na velikoj kružnici, na zaslonu.
- **Događaji:** Mjesec se uzorkuje svaka 4 h, planeti dnevno, s Catmull–Rom interpolacijom, doradom ternarnim pretraživanjem/bisekcijom; izvođenje u asinkronim odsječcima. Godišnja doba bisekcijom po longitudi Sunca.
- **Pomrčina:** lokalne okolnosti iz `E.eclipse.local` (Besselovi elementi izračunati izravno iz efemerida); simulacija koristi površinu preklapanja dviju kružnica s topocentričnim polumjerom Mjeseca (k = 0,2725076).
- **CSP:** `default-src 'none'; script-src` s hashevima sha256 (ponovno izračunatima pomoću `fff-kit/lib/csp.mjs`, 6 ugrađenih skripti); `style-src 'unsafe-inline'` (stil je ugrađen u datoteku); `img-src data: blob:` (izvezeni PNG, ikona); `worker-src blob:` i `media-src data: blob:` ostali su iz zajedničkog predloška, neiskorišteni; `connect-src 'none'`. Bez `eval`, bez ugrađenih rukovatelja. Bez ublažavanja u odnosu na predložak.
- **Testovi** (`tests/test.mjs`, Playwright, mreža blokirana, CSP primijenjen) uspoređuju prikazane položaje s referentnom bibliotekom u 20 trenutaka/mjesta, provjeravaju projekciju (zvijezda u zenitu u sredini, projekcija/inverz), mijene Mjeseca 2026.–2027. prema neovisnoj implementaciji Meeusa (pogl. 49) i prema objavljenim podacima, poznate opozicije/elongacije/godišnja doba, valjanost `.ics` (vlastiti validator i Pythonov `icalendar`), pomrčinu 2027. (maksimum 10:07:50 TD, Luksor potpuna 380 s, Bukurešt 51,2%), axe-core (0 povreda u 3 teme × 6 kartica), tipkovnicu, mobilni zaslon 360 px, izvoz/uvoz i performanse iscrtavanja.

**Izmjerene performanse** (headless Chromium, softversko iscrtavanje, računalo dijeljeno s drugim procesima, pa su brojke okvirne): 1627 zvijezda s linijama, nazivima i Mliječnom stazom, platno (canvas) 864×548: medijan cijelog okvira (izračun + crtanje) ≈ 3,3 ms (≈ 300 okvira/s teoretski), prosjek ≈ 15 ms zbog povremenih prekida opterećenog računala; u petlji `requestAnimationFrame` s animacijom izmjereno je ≈ 48 okvira/s pod opterećenjem. Cilj od 60 okvira/s postiže se po medijanu, ali nije zajamčen na opterećenom uređaju.

## Treće strane

Ugrađeni astronomski kôd potječe iz `fff-kit` (izvori i licencije u `fff-kit/THIRD-PARTY.md`):

- **VSOP87D** (Bretagnon & Francou 1988; CDS VI/81), izdvojen putem `astronomia` (Sonia Keys, commenthol) — slobodni znanstveni podaci; pakiranje pod MIT-om.
- **ELP/MPP02** (Chapront & Francou 2002) i tablice **Meeusa** (*Astronomical Algorithms*, 2. izd.: Mjesec, nutacija, Pluton) — numerički koeficijenti s citiranjem; transkripcija iz `astronomia` (MIT).
- **ΔT:** polinomi Espenak–Meeus (NASA TP-2006-214141, javni) i tablica IERS-a 1973.–2027. (javni podaci).
- **Katalog zvijezda:** Hipparcos, nova redukcija (van Leeuwen 2007; ESA — javni podaci), putem `hipparcos-catalog` (MIT); V, B−V, oznake, likovi zviježđa iz **d3-celestial** (Olaf Frohn, BSD-3-Clause), izvedeni iz XHIP-a i popisa WGSN-a IAU-a.
- Rumunjski nazivi zviježđa uobičajeni su/predloženi, **nisu službena nomenklatura**.

Tekstovi licencija, potrebni za redistribuciju:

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

Hipparcos (ESA) distribuira se kao javni podaci; JPL DE421/DE423 poslužili su samo za provjeru biblioteke (u `fff-kit`), nisu uključeni.

## Prijevodi

Sučelje ima 8 jezika: rumunjski (zadani) i engleski, koje je napisao autor; francuski, talijanski, španjolski, portugalski, mađarski i njemački automatski su prijevodi, koje izvorni govornici nisu provjerili. Nazivi zviježđa navedeni su na rumunjskom i engleskom.

## Licencija

MIT — vidi datoteku `LICENSE` u korijenu repozitorija. Komponente trećih strana ostaju pod vlastitim licencijama, navedenima gore.

## Povijest

- **2.2.0 — 2026-10-27** (prethodna: v2.1.0): korekcija sjevera (klizač, poravnanje sa Suncem/Mjesecom) i način rada s kamerom (AR). Vidi `CHANGELOG.md`.
- **2.1.0 — 2026-10-27** (prethodna: v1.1.2): način rada sa senzorima (📱), brzi crveni noćni način (🔴), poveznica na Eclipsa-2027. Vidi `CHANGELOG.md`.
- **1.1.2 — 2026-10-19:** gumb „← natrag na <izvor>” za `from=terra|orarium|vatra|fieldobserver|nota-zero` (8 jezika; ostale se vrijednosti zanemaruju). Parametar `from` se ne sprema.
- **1.1.1 — 2026-10-18:** mjesto iz poveznice vrijedi samo za sesiju, `#t&ll` bez kartice, prava provjera datuma.
- **1.1.0 — 2026-10-18:** duboka poveznica `#sky&t=&ll=`.
- **1.0.0 — 2026-10-14:** prva verzija.

## Duboke poveznice

`#sky&t=2087-05-17T02:35:00Z&ll=59.9139,10.7522` otvara nebo u navedenom trenutku (UTC, 1900–2100) i mjestu; nevaljani parametri (uključujući nepostojeće datume poput 2026-02-31) zanemaruju se, uz poruku. Mjesto iz poveznice vrijedi samo za trenutnu sesiju: ne sprema se i ne zamjenjuje vaše mjesto (koristi se vremenska zona uređaja). Poveznica radi i bez naziva kartice (`#t=…&ll=…`). `#<tab>` (sky, events itd.) ostaje valjan.
- **2.0.0 — 2026-10-26:** „Nebo kroz vrijeme”: kartica Prognoza (konjunkcije Mjesec–planet/zvijezda, zakrivanja s nestankom i ponovnim pojavljivanjem, konjunkcije planet–planet, za odabrano mjesto, s paralaksom Mjeseca), putanja među zvijezdama za odabrani objekt i gumb „Noć” (zalazak → izlazak, automatski reproducirano).
