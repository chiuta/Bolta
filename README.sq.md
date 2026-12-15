# Bolta — planetar jashtë linje

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versioni:** 2.5.3 · **Përditësuar së fundi:** 22 nëntor 2026

**Statusi:** i qëndrueshëm (modaliteti me sensorë është i ri dhe eksperimental në pajisjet pa busull absolute) · **Jashtë linje:** i plotë (lidhja me Eclipsa-2027 kërkon internet, vetëm kur klikohet)

Gjuhët e ndërfaqes: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Bolta shfaq qiellin për çdo vend në Tokë dhe çdo moment midis 1900 dhe 2100: Diellin, Hënën (me fazën e vizatuar saktë), planetët, 1627 yje deri në shkëlqimin 5.0, yjësitë (me emra rumunë dhe anglezë), ekliptikën, ekuatorin, rrjetat dhe një Udhë të Qumështit të stilizuar. Llogarit lindjen, kalimin në meridian dhe perëndimin, mund të listojë ngjarjet e afërta (faza hënore, konjuksione, kundërvënie, elongacione, stinë, eklipse) me eksport `.ics`, dhe ka një faqe të veçantë për eklipsin e plotë diellor të 2 gushtit 2027, me rrethana lokale, numërim mbrapsht, një simulim të disqeve dhe një diagram të brezit të plotësisë. Gjithçka funksionon në shfletues, pa rrjet.

![screenshot](screenshot.en.png)

Pamja e ekranit tregon gjendjen reale të aplikacionit për Bukureshtin, 14 tetor 2026, ora 20:30 (UTC+3), me Saturnin të zgjedhur; të gjitha vlerat llogariten lokalisht, asgjë nuk simulohet.

**Live:** https://chiuta.github.io/apps/Bolta/

## Si përdoret

1. **Qielli.** Zgjidhni vendin (një listë e brendshme me 282 qytete, koordinata që i shkruani ju — edhe në formën `44°25′36″ N` —, ose butoni GPS) dhe momentin (fusha e datës/orës, "Tani", hapa përpara/mbrapa, animacion nga ×1 deri në ×100000, opsionalisht në të kundërt). Zona kohore vjen nga `Intl`; për koordinatat e futura me dorë mund ta ndryshoni.
2. **Pamja.** "Gjithë qielli" shfaq gjithë hemisferën (zeniti në qendër, veriu lart, lindja majtas, si një hartë qielli e parë nga poshtë); përndryshe shihni një dritare me fushë të ndryshueshme. Projeksion stereografik ose azimutal ekuidistant. Rrotulla e miut ose pinçimi bën zmadhimin, tërheqja e lëviz pamjen. Seksioni "Shfaqja" aktivizon ose çaktivizon pikat kardinale, horizontin, emrat e yjeve dhe të yjësive, vijat, Udhën e Qumështit, ekliptikën, ekuatorin, rrjetat alt-azimutale dhe ekuatoriale, Neptunin/Plutonin, atmosferën (qielli i ditës dhe muzgu), thyerjen dhe shkëlqimin kufi.
3. **Objektet.** Klikoni/prekni mbi një objekt ose kërkoni sipas emrit (përfshirë emrat rumunë të yjësive): një panel me ngjitjen e drejtë dhe deklinacionin e dukshëm, lartësinë, azimutin, shkëlqimin, distancën, elongacionin, fazën, lindjen/kalimin/perëndimin; "Më trego" e qendëron pamjen, "Ndiq" e mban të qendëruar.
4. **Ngjarjet.** Zgjidhni intervalin dhe kategoritë; Bolta llogarit në prapaskenë (pa bllokuar faqen), shfaq tabelën në orën lokale të vendit, "Shko te momenti" e çon qiellin në atë moment, "Eksporto .ics" shkarkon një kalendar RFC 5545.
5. **Parashikim lokal (i ri në 2.0).** Për vendin në skedën Qielli, Bolta kërkon në periudhën e zgjedhur (30 ditë deri në 2 vjet) konjuksione të Hënës me planetët dhe me yjet e ndritshëm zodiakalë, **okultime** (Hëna mbulon një planet ose një yll: kohët e zhdukjes dhe të rishfaqjes, buza e përfshirë, lartësia e Hënës dhe gjendja e qiellit) dhe konjuksione planet–planet; filtroni sipas dukshmërisë (Hëna mbi horizont, Dielli nën −6°), pragut dhe shkëlqimit të yllit. “Shfaq në qiell” shkon te momenti, zgjedh Hënën dhe e ndjek; “Eksporto .ics” shkarkon ngjarjet. Paralaksa e Hënës zbatohet për vendndodhjen tuaj, prandaj rezultatet ndryshojnë nga një qytet në tjetrin.
5b. **Shtegu dhe nata e riluajtur (e re në 2.0).** Pranë shiritit të kohës, “Shtegu” vizaton gjurmën e Diellit, të Hënës ose të planetit të zgjedhur midis yjeve (±6 h … ±180 ditë, me orën/datën në të dy skajet dhe në mes); “Nata” kalon te perëndimi i Diellit dhe luan automatikisht deri në lindje.
6. **Eklipsi 2027.** Paralajmërimet e sigurisë vijnë të parat; pastaj rrethanat lokale (C1, maksimumi, C4, magnituda, errësimi, lartësia e Diellit, dhe në brezin e plotësisë edhe C2/C3 me kohëzgjatjen e plotësisë), numërimi mbrapsht, simulimi i diskut të Hënës mbi Diell, diagrami i brezit dhe tabela e errësimit të llogaritur për qytetet e Rumanisë.
6. **Qielli me fjalë.** Një përshkrim me tekst i qiellit dhe një tabelë me objektet e renditura sipas lartësisë, secili me "Shfaq në qiell".
7. **Vendet dhe të dhënat.** Vendet e ruajtura, kopje rezervë `.fff.json`, importim, "Fshi gjithçka".
8. **Modaliteti i kuq i natës** (zgjedhësi i temës): të gjitha ngjyrat, përfshirë ato në kanavacë, kthehen në të kuqe. Ka edhe temën e çelët dhe atë të errët (si parazgjedhje ndjek sistemin).
9a. **Modaliteti me sensorë (2.1.0, 📱 lart djathtas në qiell).** Në telefon ose tabletë qielli ndjek drejtimin ku e drejtoni pajisjen: drejtimi i pjesës së pasme të pajisjes llogaritet nga sensorët e orientimit (busulla dhe xhiroskopi, W3C `deviceorientation`), pamja kalon nga "gjithë qielli" në një dritare dhe rikthehet kur e çaktivizoni modalitetin. **Nuk përdor kamerë dhe as rrjet**; në iOS shfletuesi kërkon lejen për sensorët e lëvizjes kur shtypni butonin. Nëse pajisja nuk dërgon orientim (p.sh. një kompjuter desktop), modaliteti çaktivizohet vetë pas 2.5 s. Kufizime: busulla jep veriun magnetik (pa korrigjim të deklinacionit), saktësia është disa gradë dhe varet nga kalibrimi; nëse pajisja nuk ka busull absolute, veriu është vetëm i përafërt (një mesazh e thotë këtë). **Nuk** është një mbivendosje e realitetit të shtuar mbi imazhin e kamerës (shih "Nuk është realizuar" te `CHANGELOG.md`).
9b. **Modaliteti i shpejtë i kuq i natës (2.1.0, 🔴).** Një buton pranë ⌂ e aktivizon dhe e çaktivizon temën e kuqe (e rikthen temën e mëparshme); vetë tema e kuqe ekzistonte tashmë në zgjedhësin e temave.
9c. **Korrigjimi i veriut dhe modaliteti i kamerës (2.2.0).** Në modalitetin me sensorë shfaqet një panel nën qiell: një rrëshqitës −180°…+180° korrigjon një busull të çregulluar ose deklinacionin magnetik (nuk korrigjohet automatikisht), dhe “Shtrije me Diellin/Hënën” vendos korrigjimin nga një trup mbi horizont (drejtojeni pjesën e pasme të telefonit nga ai; mos e shikoni kurrë drejtpërdrejt Diellin). “📷 Kamera (AR)” shfaq kamerën e pasme nën një kanavacë qielli transparente (kamera nis vetëm me klikim, asgjë nuk regjistrohet e nuk dërgohet; fusha e pamjes caktohet me dorë, 20°–100°, prandaj përputhja me qiellin është e përafërt). Ndalimi i AR-së ose i modalitetit me sensorë mbyll pistat e kamerës.
9c. **Shih edhe: Eclipsa-2027.** Skeda e eklipsit lidhet me [Eclipsa-2027](https://chiuta.github.io/Eclipsa-2027/), një aplikacion tjetër për të njëjtin eklips (harta e brezit të plotësisë). Të dy janë aplikacione të ndryshme dhe nuk janë bashkuar; Eclipsa-2027 lidhet përsëri këtu.
9. **Printimi dhe eksporti.** "Printo" përdor hartën si SVG vektoriale; SVG dhe PNG mund të shkarkohen (me një opsion për ngjyra të përmbysura për letër).
10. **Tastiera.** Kanavaca kontrollohet plotësisht: shigjetat (lëvizin pamjen), `+`/`−`, `Home`, `Space` (animacioni), `N` (tani), `,` dhe `.` (hap), `F` (gjithë qielli), `G` (rrjeta), `C` (yjësitë), `0`–`8` (Dielli, Hëna, planetët), `Enter`, `Esc`, ndërsa skedat ndërrohen me shigjetat.

## Çfarë NUK bën, dhe kufizimet

- **Nuk është instrument navigimi** dhe nuk është i përshtatshëm për astrofotografi precize ose për vëzhgime okultimesh me kohë të matur: kohët e Parashikimit janë orientuese, në skajin e brezit të dukshmërisë rezultati varet nga disa kilometra dhe nga profili i buzës hënore (ngjarje të tilla shënohen “afër kufirit”), dhe lartësitë janë gjeometrike, pa thyerje.
- **Saktësia** është ajo e deklaruar në `fff-kit/docs/ephem.md`: pozicionet e dukshme të Diellit dhe të planetëve ≤ 3″ (Neptuni ≤ 5″), Hëna ≤ 1.5″, lindja/perëndimi i Diellit ≤ 6 s dhe i Hënës ≤ 25 s në lidhje me modelin e referencës, fazat hënore ≤ 30 s, në 1900–2100. ΔT i ardhshëm është i pasigurt (sekonda deri në 2035, minuta drejt 2100). Aberracioni ditor, paralaksa yjore dhe terreni lokal nuk modelohen.
- **Yjet:** vetëm ata me shkëlqim ≤ 5.0 (1627, nga Hipparcos); **nuk ka objekte NGC/Messier**, kometa, asteroidë ose satelitë. Emrat e veçantë janë ata të IAU-së (156 yje ≤ 3.0).
- **Udha e Qumështit është e stilizuar** (një model nga matrica galaktike, jo një fotografi) dhe shërben vetëm për orientim. Ngjyra e qiellit të muzgut, ndriçimi dhe shkëlqimi kufi në funksion të Diellit janë përafrime vizuale, jo një model fotometrik. Ngjyra e yjeve vjen nga treguesi B−V (përafrim).
- **Koordinatat e qyteteve** janë të rrumbullakosura (≈ 0.01°); nuk shpika koordinata: lista përmban vetëm qytete të njohura. Për saktësi, futni koordinatat tuaja. Zona kohore vjen nga baza e të dhënave e shfletuesit (`Intl`), prandaj zonat me rregulla të reja mund të jenë të vjetruara në shfletuesit e vjetër.
- **Thyerja** (Sæmundsson, 1010 hPa, 10 °C) është opsionale dhe e përafërt pranë horizontit.
- **Ngjarjet:** konjuksionet Hënë–planet janë gjeocentrike (paralaksa e Hënës mund ta zhvendosë afrimin deri në ~1° për një vëzhgues); eklipset, përveç atij të 2027, vetëm **shënohen** kur Hëna e re/e plotë është pranë nyjës (|β| < 1.58°), pa tip ose dukshmëri; eklipset hënore nuk llogariten në detaje. Eklipsi i 2027 është i vetmi i llogaritur me rrethana lokale.
- **Eklipsi i 2027:** vlerat llogariten nga Bolta, **nuk janë zyrtare**; mos u mbështetni në to për të hequr filtrin. Për Rumaninë, kufiri i gabimit i deklaruar në `docs/ephem.md`: kontaktet dhe maksimumi ≈ ±3 s në lidhje me llogaritjen e pavarur të referencës; errësimi ≤ 0.05 pikë përqindjeje (maks. 0.01 në lidhje me referencën) plus pasiguria e ΔT (≈ ±1 s ⇒ ±0.01 p.p.). Diagrami i brezit nuk ka hartë bazë (vetëm një rrjetë koordinatash dhe vendbanime orientuese); kufijtë e zonës së pjesshme nuk llogariten. Simulimi i disqeve është ilustrues (korona është e stilizuar).
- **Siguria:** mos e shikoni Diellin pa filtra të certifikuar ISO 12312-2; në Rumani eklipsi është vetëm i pjesshëm, prandaj filtri nevojitet gjatë gjithë kohës.
- Intervali kohor është i kufizuar në 1900–2100; skanimi i ngjarjeve deri në ~20 vjet njëherësh.
- Përkthimet janë automatike (shih më poshtë).

## Privatësia

Funksionon lokalisht dhe nuk dërgon asgjë. CSP bllokon çdo lidhje rrjeti (`connect-src 'none'`). Pozicioni GPS kërkohet **vetëm** kur shtypni butonin "Përdor vendndodhjen time (GPS)" (me një shpjegim më parë), përdoret një herë dhe nuk transmetohet. Lokalisht (localStorage, çelësat `fff.bolta.*`) ruhen vetëm gjuha, tema, opsionet e shfaqjes, vendi i fundit dhe vendet e ruajtura. "Fshi gjithçka" heq gjithçka.

## Formatet

- **Hyrje:** kopje rezervë `.fff.json` (`{"format":"fff-bundle","schema":1,"app":"Bolta",…}`) me vendet e ruajtura; koordinata dhjetore ose gradë–minuta–sekonda (`44°25′36″ N`, `12.5 W`).
- **Dalje:** `.ics` (RFC 5545: CRLF, rreshta të palosur në 75 bajte UTF-8, shmangie, UID unike), SVG, PNG, `.fff.json`, printim.

## Teknike

Një skedar i vetëm `index.html` (≈ 575 KiB), pa biblioteka të jashtme dhe pa shkronja të jashtme. Modulet astronomike `ephem.js` dhe `ephem-stars.js` nga `fff-kit` janë **kopjuar brenda, të pandryshuara**, që aplikacioni të mbetet i vetëmjaftueshëm; kiti nuk injektohet dhe nuk modifikohet.

- **Vizatimi:** kanavacë 2D. Projeksion stereografik (k = 2/(1+Z)) ose azimutal ekuidistant (k = θ/sin θ) mbi një bazë pamjeje ortonormale; në modalitetin "gjithë qielli" pamja është te zeniti (188.8° stereografik / 195.6° ekuidistant). Horizonti është poligoni i mostruar i rrethit të madh alt = 0, dhe toka mbushet me rregullin çift–tek.
- **Yjet:** pozicionet vijnë nga `starPosition` i bibliotekës (lëvizje vetjake, precesion, nutacion, aberracion). Për shpejtësi, në çdo kuadër llogaritet një matricë rrotullimi nga 3 thirrje bazë dhe një vektor aberracioni i rendit të parë; ndryshimi nga thirrja e drejtpërdrejtë për çdo yll është ≤ 0.16″ mbi 4660 yje në testet më poshtë.
- **Qielli:** sfondi ditë/muzg/natë është një imazh me rezolucion të ulët në funksion të lartësisë së Diellit; shkëlqimi kufi bie gjatë ditës; Udha e Qumështit është një model në koordinata galaktike.
- **Faza e Hënës:** terminatori është një elips; orientimi është drejtimi drejt Diellit në rrethin e madh, në ekran.
- **Ngjarjet:** Hëna e mostruar çdo 4 orë, planetët çdo ditë me interpolim Catmull–Rom, përmirësim me kërkim treshor/përgjysmim; ekzekutim në pjesë asinkrone. Stinët me përgjysmim mbi gjatësinë e Diellit.
- **Eklipsi:** rrethanat lokale nga `E.eclipse.local` (elementet Bessel të llogaritura drejtpërdrejt nga efemeridat); simulimi përdor sipërfaqen e mbivendosjes së dy rrathëve me rrezen topocentrike të Hënës (k = 0.2725076).
- **CSP:** `default-src 'none'; script-src` me hash-e sha256 (rillogaritur me `fff-kit/lib/csp.mjs`, 6 skripte inline); `style-src 'unsafe-inline'` (stili është inline në skedar); `img-src data: blob:` (PNG e eksportuar, ikona); `worker-src blob:` dhe `media-src data: blob:` mbeten nga shablloni i përbashkët, të papërdorura; `connect-src 'none'`. Pa `eval`, pa trajtues inline. Pa asnjë lehtësim në lidhje me shabllonin.
- **Testet** (`tests/test.mjs`, Playwright, rrjeti i bllokuar, CSP i aplikuar) krahasojnë pozicionet e shfaqura me bibliotekën e referencës në 20 momente/vende, kontrollojnë projeksionin (ylli në zenit në qendër, projeksion/invers), fazat hënore 2026–2027 kundrejt një zbatimi të pavarur të Meeus (kap. 49) dhe kundrejt të dhënave të publikuara, kundërvëniet/elongacionet/stinët e njohura, vlefshmërinë e `.ics` (validator i vetë dhe `icalendar` i Python-it), eklipsin e 2027 (maksimumi 10:07:50 TD, Luksori total 380 s, Bukureshti 51.2%), axe-core (0 shkelje në 3 tema × 6 skeda), tastierën, celularin 360 px, eksportin/importin dhe performancën e vizatimit.

**Performanca e matur** (Chromium pa kokë, vizatim softuerik, një kompjuter i ndarë me procese të tjera, prandaj shifrat janë orientuese): 1627 yje me vija, emra dhe Udhën e Qumështit, kanavacë 864×548: mediana e një kuadri të plotë (llogaritje + vizatim) ≈ 3.3 ms (≈ 300 kuadra/s teorikisht), mesatarja ≈ 15 ms për shkak të ndërprerjeve sporadike të makinës së ngarkuar; në një ciklë `requestAnimationFrame` me animacion u matën ≈ 48 kuadra/s nën ngarkesë. Objektivi prej 60 kuadrash/s arrihet në mediane, jo i garantuar në një pajisje të ngarkuar.

## Palët e treta

Kodi astronomik i ngulitur vjen nga `fff-kit` (burimet dhe licencat te `fff-kit/THIRD-PARTY.md`):

- **VSOP87D** (Bretagnon & Francou 1988; CDS VI/81), nxjerrë përmes `astronomia` (Sonia Keys, commenthol) — të dhëna shkencore të lira; paketim MIT.
- **ELP/MPP02** (Chapront & Francou 2002) dhe tabelat **Meeus** (*Astronomical Algorithms*, botimi i 2-të: Hëna, nutacioni, Plutoni) — koeficientë numerikë me citim; transkriptim nga `astronomia` (MIT).
- **ΔT:** polinomet Espenak–Meeus (NASA TP-2006-214141, publike) dhe tabela IERS 1973–2027 (të dhëna publike).
- **Katalogu i yjeve:** Hipparcos, reduktimi i ri (van Leeuwen 2007; ESA — të dhëna publike), përmes `hipparcos-catalog` (MIT); V, B−V, emërtimet, figurat e yjësive nga **d3-celestial** (Olaf Frohn, BSD-3-Clause), nxjerrë nga XHIP dhe lista WGSN e IAU-së.
- Emrat rumunë të yjësive janë të zakonshëm/të propozuar, **jo një nomenklaturë zyrtare**.

Tekstet e licencave, të detyrueshme për ripërhapje:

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

Hipparcos (ESA) shpërndahet si e dhënë publike; JPL DE421/DE423 shërbyen vetëm për verifikimin e bibliotekës (te `fff-kit`), nuk përfshihen.

## Përkthimet

Ndërfaqja ka 8 gjuhë: rumanishtja (parazgjedhja) dhe anglishtja, shkruar nga autori; frëngjishtja, italishtja, spanjishtja, portugalishtja, hungarishtja dhe gjermanishtja janë përkthime automatike, të paverifikuara nga folës amtarë. Emrat e yjësive jepen në rumanisht dhe anglisht.

## Licenca

MIT — shih skedarin `LICENSE` në rrënjën e depozitës. Përbërësit e palëve të treta mbeten nën licencat e tyre, të renditura më sipër.

## Historia

- **2.2.0 — 2026-10-27** (e mëparshme: v2.1.0): korrigjimi i veriut (rrëshqitës, shtrirje me Diellin/Hënën) dhe modaliteti i kamerës (AR). Shih `CHANGELOG.md`.
- **2.1.0 — 2026-10-27** (e mëparshme: v1.1.2): modaliteti me sensorë (📱), modaliteti i shpejtë i kuq i natës (🔴), lidhja me Eclipsa-2027. Shih `CHANGELOG.md`.
- **1.1.2 — 2026-10-19:** një buton "← mbrapa te <source>" për `from=terra|orarium|vatra|fieldobserver|nota-zero` (8 gjuhë; vlerat e tjera shpërfillen). Parametri `from` nuk ruhet.
- **1.1.1 — 2026-10-18:** vendi nga lidhja vlen vetëm për sesionin, `#t&ll` pa skedë, validim real i datës.
- **1.1.0 — 2026-10-18:** lidhje e thellë `#sky&t=&ll=`.
- **1.0.0 — 2026-10-14:** versioni i parë.

## Lidhje të thella

`#sky&t=2087-05-17T02:35:00Z&ll=59.9139,10.7522` hap qiellin në momentin e treguar (UTC, 1900–2100) dhe vendin e treguar; parametrat e pavlefshëm (përfshirë datat joekzistuese si 2026-02-31) shpërfillen, me një mesazh. Vendi nga lidhja vlen vetëm për sesionin aktual: nuk ruhet dhe nuk e zëvendëson vendin tuaj (përdoret zona kohore e pajisjes). Lidhja funksionon edhe pa emër skede (`#t=…&ll=…`). `#<tab>` (sky, events etj.) mbetet i vlefshëm.
- **2.0.0 — 2026-10-26:** “Qielli në kohë”: skeda Parashikim (konjuksione Hënë–planet/yll, okultime me zhdukje dhe rishfaqje, konjuksione planet–planet, për vendin e zgjedhur, me paralaksën e Hënës), një shteg midis yjeve për objektin e zgjedhur, dhe një buton “Nata” (perëndim → lindje i luajtur automatikisht).
