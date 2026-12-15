# Bolta — eksterrete funkcianta planedrio

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

**Versio:** 2.5.3 · **Laste ĝisdatigita:** 22 novembro 2026

**Stato:** stabila (la sensila reĝimo estas nova kaj eksperimenta en aparatoj sen absoluta kompaso) · **Eksterrete:** plene (la ligilo al Eclipsa-2027 bezonas interreton, nur kiam oni klakas ĝin)

Interfacaj lingvoj: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Bolta montras la ĉielon por ajna loko sur la Tero kaj ajna momento inter 1900 kaj 2100: la Sunon, la Lunon (kun ĝuste desegnita fazo), la planedojn, 1627 stelojn ĝis la grando 5,0, la konstelaciojn (kun rumanaj kaj anglaj nomoj), la ekliptikon, la ekvatoron, la kradojn kaj stiligitan Laktan Vojon. Ĝi kalkulas sunleviĝon, meridianan trapason kaj sunsubiron, povas listigi la proksimajn eventojn (lunajn fazojn, konjunkciojn, kontraŭstarojn, elongaciojn, sezonojn, eklipsojn) kun eksporto `.ics`, kaj havas apartan paĝon por la plena suneklipso de la 2-a de aŭgusto 2027, kun lokaj cirkonstancoj, retronombrado, simulado de la diskoj kaj diagramo de la zono de plenaĵo. Ĉio funkcias en la retumilo, sen reto.

![screenshot](screenshot.en.png)

La ekrankopio montras la veran staton de la aplikaĵo por Bukareŝto, la 14-an de oktobro 2026, 20:30 (UTC+3), kun elektita Saturno; ĉiuj valoroj estas kalkulitaj loke, nenio estas simulita.

**Live:** https://chiuta.github.io/apps/Bolta/

## Kiel uzi ĝin

1. **La ĉielo.** Elektu la lokon (interna listo de 282 urboj, koordinatoj kiujn vi tajpas — ankaŭ en la formo `44°25′36″ N` —, aŭ la butono GPS) kaj la momenton (la kampo dato/horo, "Nun", paŝoj antaŭen/malantaŭen, animacio de ×1 ĝis ×100000, laŭvole inversa). La horzono venas de `Intl`; por permane enigitaj koordinatoj vi povas ŝanĝi ĝin.
2. **La vido.** "Tuta ĉielo" montras la tutan duonsferon (zenito en la centro, nordo supre, oriento maldekstre, kiel ĉielmapo vidata de sube); alie vi vidas fenestron kun varia vidkampo. Stereografia aŭ azimuta ekvidistanca projekcio. La musrado aŭ la pinĉo zomas, treno movas la vidon. La sekcio "Montrado" ŝaltas kaj malŝaltas la kardinalajn punktojn, la horizonton, la nomojn de steloj kaj konstelacioj, la liniojn, la Laktan Vojon, la ekliptikon, la ekvatoron, la alt-azimutajn kaj ekvatorajn kradojn, Neptunon/Plutonon, la atmosferon (taga ĉielo kaj krepusko), la refrakton kaj la limgrandon.
3. **Objektoj.** Klaku/tuŝu objekton aŭ serĉu laŭ nomo (inkluzive de la rumanaj nomoj de la konstelacioj): panelo kun ŝajna rektascensio kaj deklinacio, alto, azimuto, grando, distanco, elongacio, fazo, leviĝo/trapaso/subiro; "Montru al mi" centrigas la vidon, "Sekvi" tenas ĝin centrigita.
4. **Eventoj.** Vi elektas la intervalon kaj la kategoriojn; Bolta kalkulas fone (sen blokigi la paĝon), montras la tabelon en la loka tempo de la loko, "Salti al la momento" portas la ĉielon al tiu momento, "Eksporti .ics" elŝutas kalendaron laŭ RFC 5545.
5. **Loka prognozo (nova en 2.0).** Por la loko en la langeto Ĉielo, Bolta serĉas en la elektita daŭro (de 30 tagoj ĝis 2 jaroj) konjunkciojn de la Luno kun planedoj kaj helaj zodiakaj steloj, **kaŝojn** (la Luno kovras planedon aŭ stelon: tempoj de malapero kaj reapero, koncerna rando, alto de la Luno kaj stato de la ĉielo) kaj konjunkciojn planedo–planedo; filtru laŭ videbleco (Luno super la horizonto, Suno sub −6°), sojlo kaj stela grando. “Montri en la ĉielo” saltas al la momento, elektas la Lunon kaj sekvas ĝin; “Eksporti .ics” elŝutas la eventojn. La paralakso de la Luno estas aplikata por via loko, tial la rezultoj malsamas de urbo al urbo.
5b. **Vojo kaj la reludita nokto (nova en 2.0).** Apud la tempostrio, “Vojo” desegnas la spuron de la elektita Suno, Luno aŭ planedo inter la steloj (±6 h … ±180 tagoj, kun horo/dato ĉe ambaŭ finoj kaj en la mezo); “Nokto” saltas al la sunsubiro kaj aŭtomate ludas ĝis la sunleviĝo.
6. **Eklipso 2027.** La sekurecaj avertoj venas unue; poste la lokaj cirkonstancoj (C1, maksimumo, C4, grando, obskuriĝo, alto de la Suno, kaj en la zono de plenaĵo ankaŭ C2/C3 kun la daŭro de plenaĵo), la retronombrado, la simulado de la disko de la Luno super la Suno, la diagramo de la zono kaj la tabelo de la obskuriĝo kalkulita por la urboj de Rumanio.
6. **La ĉielo per vortoj.** Teksta priskribo de la ĉielo kaj tabelo kun la objektoj ordigitaj laŭ alto, ĉiu kun "Montri en la ĉielo".
7. **Lokoj kaj datumoj.** Konservitaj lokoj, rezerva kopio `.fff.json`, importo, "Forigi ĉion".
8. **Ruĝa nokta reĝimo** (la etoselektilo): ĉiuj koloroj, inkluzive de tiuj en la kanvaso, fariĝas ruĝaj. Ekzistas ankaŭ la hela etoso kaj la malhela (implicite ĝi sekvas la sistemon).
9a. **Sensila reĝimo (2.1.0, 📱 supre dekstre en la ĉielo).** Sur telefono aŭ tabulkomputilo la ĉielo sekvas la direkton al kiu vi celas la aparaton: la direkto de la dorsa flanko de la aparato estas kalkulata el la orientiĝaj sensiloj (kompaso kaj giroskopo, W3C `deviceorientation`), la vido ŝanĝiĝas de "tuta ĉielo" al fenestro kaj restariĝas kiam vi malŝaltas la reĝimon. Ĝi uzas **nek kameraon nek reton**; en iOS la retumilo petas permeson por la movosensiloj kiam vi premas la butonon. Se la aparato sendas neniun orientiĝon (ekz. labortabla komputilo), la reĝimo sin malŝaltas post 2,5 s. Limigoj: la kompaso donas magnetan nordon (sen korekto de deklinacio), la precizeco estas kelkaj gradoj kaj dependas de la kalibrado; se la aparato ne havas absolutan kompason, la nordo estas nur proksimuma (mesaĝo diras tion). Ĝi **ne** estas pliigita realeco surmetita sur la kameran bildon (vidu "Ne realigita" en `CHANGELOG.md`).
9b. **Rapida ruĝa nokta reĝimo (2.1.0, 🔴).** Butono apud ⌂ ŝaltas kaj malŝaltas la ruĝan etoson (ĝi restarigas la antaŭan etoson); la ruĝa etoso mem jam ekzistis en la etoselektilo.
9c. **Korekto de la nordo kaj kamera reĝimo (2.2.0).** En la sensila reĝimo panelo aperas sub la ĉielo: ŝovilo −180°…+180° korektas misan kompason aŭ la magnetan deklinacion (ne korektata aŭtomate), kaj “Ĝustigi al la Suno/Luno” starigas la korekton laŭ korpo super la horizonto (direktu la dorson de la telefono al ĝi; neniam rekte rigardu la Sunon). “📷 Kamerao (AR)” montras la malantaŭan kameraon sub travidebla ĉielkanvaso (la kamerao ekfunkcias nur per klako, nenio estas registrata aŭ sendata; la vidkampo estas agordata permane, 20°–100°, tial la akordo kun la ĉielo estas proksimuma). Halto de AR aŭ de la sensila reĝimo finas la kameraajn trakojn.
9c. **Vidu ankaŭ: Eclipsa-2027.** La eklipsa langeto ligas al [Eclipsa-2027](https://chiuta.github.io/Eclipsa-2027/), alia aplikaĵo pri la sama eklipso (mapo de la zono de plenaĵo). La du estas malsamaj aplikaĵoj kaj ne estas kunfanditaj; Eclipsa-2027 ligas reen.
9. **Presado kaj eksporto.** "Presi" uzas la mapon kiel vektoran SVG; SVG kaj PNG povas esti elŝutitaj (kun opcio por inversigitaj koloroj por papero).
10. **Klavaro.** La kanvaso estas plene regebla: sagoj (movi la vidon), `+`/`−`, `Home`, `Space` (animacio), `N` (nun), `,` kaj `.` (paŝo), `F` (tuta ĉielo), `G` (krado), `C` (konstelacioj), `0`–`8` (Suno, Luno, planedoj), `Enter`, `Esc`, kaj la langetoj ŝanĝiĝas per la sagoj.

## Kion ĝi NE faras, kaj la limoj

- **Ĝi ne estas navigada instrumento** kaj ne taŭgas por preciza astrofotado nek por tempomezuraj observoj de kaŝoj: la tempoj de la Prognozo estas orientaj, ĉe la rando de la videbla strio la rezulto dependas de kelkaj kilometroj kaj de la profilo de la luna rando (tiaj eventoj estas markitaj “proksime al la limo”), kaj la altoj estas geometriaj, sen refrakto.
- **Precizeco** estas tiu deklarita en `fff-kit/docs/ephem.md`: ŝajnaj pozicioj de la Suno kaj de la planedoj ≤ 3″ (Neptuno ≤ 5″), Luno ≤ 1,5″, sunleviĝo/sunsubiro de la Suno ≤ 6 s kaj de la Luno ≤ 25 s rilate al la referenca modelo, lunaj fazoj ≤ 30 s, en 1900–2100. Estonta ΔT estas necerta (sekundoj ĝis 2035, minutoj direkte al 2100). Taga aberacio, stela paralakso kaj loka tereno ne estas modelitaj.
- **Steloj:** nur tiuj kun grando ≤ 5,0 (1627, el Hipparcos); **ne ekzistas objektoj NGC/Messier**, kometoj, asteroidoj aŭ satelitoj. La propraj nomoj estas tiuj de la IAU (156 steloj ≤ 3,0).
- **La Lakta Vojo estas stiligita** (modelo el la galaksia matrico, ne fotografaĵo) kaj servas nur por orientiĝo. La koloro de la krepuska ĉielo, la heleco kaj la limgrando kiel funkcio de la Suno estas vidaj proksimumaĵoj, ne fotometria modelo. La koloro de la steloj venas de la indekso B−V (proksimumaĵo).
- **Koordinatoj de urboj** estas rondigitaj (≈ 0,01°); mi ne elpensis koordinatojn: la listo enhavas nur konatajn urbojn. Por precizeco, enigu viajn proprajn koordinatojn. La horzono venas de la datumbazo de la retumilo (`Intl`), tial zonoj kun novaj reguloj povas esti malaktualaj en malnovaj retumiloj.
- **Refrakto** (Sæmundsson, 1010 hPa, 10 °C) estas laŭvola kaj proksimuma proksime al la horizonto.
- **Eventoj:** la konjunkcioj Luno–planedo estas geocentraj (la paralakso de la Luno povas ŝovi la proksimiĝon ĝis ~1° por observanto); eklipsoj, krom tiu de 2027, estas nur **markataj** kiam la nova/plena Luno estas proksime al la nodo (|β| < 1,58°), sen tipo aŭ videbleco; lunaj eklipsoj ne estas detale kalkulataj. La eklipso de 2027 estas la sola kalkulita kun lokaj cirkonstancoj.
- **La eklipso de 2027:** la valoroj estas kalkulitaj de Bolta, **ili ne estas oficialaj**; ne fidu ilin por forigi la filtrilon. Por Rumanio, la erarlimo deklarita en `docs/ephem.md`: kontaktoj kaj maksimumo ≈ ±3 s rilate al la sendependa referenca kalkulo; obskuriĝo ≤ 0,05 elcentaj punktoj (maks. 0,01 rilate al la referenco) plus la necerteco de ΔT (≈ ±1 s ⇒ ±0,01 e.p.). La diagramo de la zono ne havas bazan mapon (nur koordinatan kradon kaj orientilajn lokojn); la limoj de la parta zono ne estas kalkulitaj. La simulado de la diskoj estas ilustra (la korono estas stiligita).
- **Sekureco:** ne rigardu la Sunon sen filtriloj atestitaj laŭ ISO 12312-2; en Rumanio la eklipso estas nur parta, tial la filtrilo necesas ĉiam.
- La tempintervalo estas limigita al 1900–2100; la skanado de eventoj al maksimume ~20 jaroj samtempe.
- La tradukoj estas aŭtomataj (vidu sube).

## Privateco

Ĝi funkcias loke kaj nenion sendas. La CSP blokas ĉiun retan konekton (`connect-src 'none'`). La GPS-pozicio estas petata **nur** kiam vi premas la butonon "Uzi mian lokon (GPS)" (kun antaŭa klarigo), estas uzata unufoje kaj ne estas transsendata. Loke (localStorage, ŝlosiloj `fff.bolta.*`) estas konservitaj nur la lingvo, la etoso, la montraj opcioj, la lasta loko kaj la konservitaj lokoj. "Forigi ĉion" forigas ĉion.

## Formatoj

- **Enigo:** rezerva kopio `.fff.json` (`{"format":"fff-bundle","schema":1,"app":"Bolta",…}`) kun la konservitaj lokoj; decimalaj koordinatoj aŭ gradoj–minutoj–sekundoj (`44°25′36″ N`, `12.5 W`).
- **Eligo:** `.ics` (RFC 5545: CRLF, linioj faldataj ĉe 75 UTF-8-bajtoj, eskapoj, unikaj UID), SVG, PNG, `.fff.json`, presado.

## Teknikaĵoj

Unu sola dosiero `index.html` (≈ 575 KiB), sen eksteraj bibliotekoj kaj sen eksteraj tiparoj. La astronomiaj moduloj `ephem.js` kaj `ephem-stars.js` el `fff-kit` estas **kopiitaj enlinie, nemodifitaj**, por ke la aplikaĵo restu memstara; la ilaro ne estas injektata kaj ne estas modifata.

- **Desegnado:** 2D-kanvaso. Stereografia projekcio (k = 2/(1+Z)) aŭ azimuta ekvidistanca (k = θ/sin θ) sur ortonormala vidbazo; en la reĝimo "tuta ĉielo" la vido estas ĉe la zenito (188,8° stereografia / 195,6° ekvidistanca). La horizonto estas la specimenita plurangulo de la granda cirklo alt = 0, kaj la tero estas plenigita per la regulo para–nepara.
- **Steloj:** la pozicioj venas de `starPosition` de la biblioteko (propra movo, precesio, nutacio, aberacio). Por rapideco, en ĉiu kadro estas kalkulata rotacia matrico el 3 bazaj alvokoj kaj unuaorda aberacia vektoro; la diferenco de la rekta alvoko por ĉiu stelo estas ≤ 0,16″ super 4660 steloj en la testoj sube.
- **Ĉielo:** la fono tago/krepusko/nokto estas bildo kun malalta distingivo kiel funkcio de la alto de la Suno; la limgrando malaltiĝas dum la tago; la Lakta Vojo estas modelo en galaksiaj koordinatoj.
- **Fazo de la Luno:** la terminatoro estas elipso; la orientiĝo estas la direkto al la Suno sur la granda cirklo, sur la ekrano.
- **Eventoj:** la Luno specimenita ĉiun 4 h, la planedoj ĉiutage kun interpolado Catmull–Rom, plibonigo per triopa serĉo/duonigo; ekzekuto en nesinkronaj pecoj. Sezonoj per duonigo sur la longitudo de la Suno.
- **La eklipso:** lokaj cirkonstancoj el `E.eclipse.local` (Bessel-elementoj kalkulitaj rekte el la efemeridoj); la simulado uzas la surfacon de interkovro de du cirkloj kun la topocentra radiuso de la Luno (k = 0,2725076).
- **CSP:** `default-src 'none'; script-src` kun sha256-haŝoj (rekalkulitaj per `fff-kit/lib/csp.mjs`, 6 enliniaj skriptoj); `style-src 'unsafe-inline'` (la stilo estas enlinia en la dosiero); `img-src data: blob:` (eksportita PNG, ikono); `worker-src blob:` kaj `media-src data: blob:` restas el la komuna ŝablono, neuzataj; `connect-src 'none'`. Sen `eval`, sen enliniaj traktiloj. Neniu mildigo rilate al la ŝablono.
- **La testoj** (`tests/test.mjs`, Playwright, reto blokita, CSP aplikita) komparas la montratajn poziciojn kun la referenca biblioteko en 20 momentoj/lokoj, kontrolas la projekcion (la stelo ĉe la zenito en la centro, projekcio/inverso), la lunajn fazojn 2026–2027 kontraŭ sendependa realigo de Meeus (ĉap. 49) kaj kontraŭ publikigitaj datumoj, la konatajn kontraŭstarojn/elongaciojn/sezonojn, la validecon de `.ics` (propra validigilo kaj `icalendar` de Python), la eklipson de 2027 (maksimumo 10:07:50 TD, Luksoro plena 380 s, Bukareŝto 51,2%), axe-core (0 malobservoj en 3 etosoj × 6 langetoj), klavaron, poŝtelefonon 360 px, eksporton/importon kaj desegnan rendimenton.

**Mezurita rendimento** (senkapa Chromium, programara bildigo, komputilo kunhavata kun aliaj procezoj, tial la nombroj estas orientaj): 1627 steloj kun linioj, nomoj kaj Lakta Vojo, kanvaso 864×548: la mediano de plena kadro (kalkulo + desegno) ≈ 3,3 ms (≈ 300 kadroj/s teorie), la meznombro ≈ 15 ms pro hazardaj interrompoj de la ŝarĝita maŝino; en buklo `requestAnimationFrame` kun animacio estis mezuritaj ≈ 48 kadroj/s sub ŝarĝo. La celo de 60 kadroj/s estas atingita laŭ la mediano, ne garantiita en ŝarĝita aparato.

## Triaj partioj

La enigita astronomia kodo venas de `fff-kit` (fontoj kaj licencoj en `fff-kit/THIRD-PARTY.md`):

- **VSOP87D** (Bretagnon & Francou 1988; CDS VI/81), ĉerpita per `astronomia` (Sonia Keys, commenthol) — liberaj sciencaj datumoj; pakado MIT.
- **ELP/MPP02** (Chapront & Francou 2002) kaj la tabeloj de **Meeus** (*Astronomical Algorithms*, 2-a eld.: Luno, nutacio, Plutono) — nombraj koeficientoj kun citado; transskribo el `astronomia` (MIT).
- **ΔT:** polinomoj de Espenak–Meeus (NASA TP-2006-214141, publikaj) kaj la tabelo de IERS 1973–2027 (publikaj datumoj).
- **Stelkatalogo:** Hipparcos, la nova redukto (van Leeuwen 2007; ESA — publikaj datumoj), per `hipparcos-catalog` (MIT); V, B−V, nomoj, figuroj de konstelacioj el **d3-celestial** (Olaf Frohn, BSD-3-Clause), derivitaj el XHIP kaj la listo WGSN de la IAU.
- La rumanaj nomoj de la konstelacioj estas kutimaj/proponitaj, **ne oficiala nomenklaturo**.

La tekstoj de la licencoj, postulataj por redistribuo:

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

Hipparcos (ESA) estas distribuata kiel publikaj datumoj; JPL DE421/DE423 servis nur por kontroli la bibliotekon (en `fff-kit`), ili ne estas inkluzivitaj.

## Tradukoj

La interfaco havas 8 lingvojn: la rumana (implicita) kaj la angla, verkitaj de la aŭtoro; la franca, itala, hispana, portugala, hungara kaj germana estas aŭtomataj tradukoj, nekontrolitaj de denaskaj parolantoj. La nomoj de la konstelacioj estas donitaj en la rumana kaj la angla.

## Licenco

MIT — vidu la dosieron `LICENSE` ĉe la radiko de la deponejo. La triaj komponantoj restas sub siaj propraj licencoj, listigitaj supre.

## Historio

- **2.2.0 — 2026-10-27** (antaŭa: v2.1.0): korekto de la nordo (ŝovilo, ĝustigo al la Suno/Luno) kaj kamera reĝimo (AR). Vidu `CHANGELOG.md`.
- **2.1.0 — 2026-10-27** (antaŭa: v1.1.2): sensila reĝimo (📱), rapida ruĝa nokta reĝimo (🔴), ligilo al Eclipsa-2027. Vidu `CHANGELOG.md`.
- **1.1.2 — 2026-10-19:** butono "← reen al <source>" por `from=terra|orarium|vatra|fieldobserver|nota-zero` (8 lingvoj; aliaj valoroj estas ignorataj). La parametro `from` ne estas konservata.
- **1.1.1 — 2026-10-18:** la loko el la ligilo validas nur por la seanco, `#t&ll` sen langeto, reala validigo de la dato.
- **1.1.0 — 2026-10-18:** profunda ligilo `#sky&t=&ll=`.
- **1.0.0 — 2026-10-14:** unua versio.

## Profundaj ligiloj

`#sky&t=2087-05-17T02:35:00Z&ll=59.9139,10.7522` malfermas la ĉielon en la indikita momento (UTC, 1900–2100) kaj loko; nevalidaj parametroj (inkluzive de neekzistantaj datoj kiel 2026-02-31) estas ignorataj, kun mesaĝo. La loko el la ligilo validas nur por la nuna seanco: ĝi ne estas konservata kaj ne anstataŭas vian lokon (estas uzata la horzono de la aparato). La ligilo funkcias ankaŭ sen langetnomo (`#t=…&ll=…`). `#<tab>` (sky, events ktp.) restas valida.
- **2.0.0 — 2026-10-26:** “Ĉielo tra la tempo”: langeto Prognozo (konjunkcioj Luno–planedo/stelo, kaŝoj kun malapero kaj reapero, konjunkcioj planedo–planedo, por la elektita loko, kun la paralakso de la Luno), vojo inter la steloj por la elektita objekto, kaj butono “Nokto” (sunsubiro → sunleviĝo aŭtomate luditaj).
