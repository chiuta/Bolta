# Bolta — planetarium sine rete

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

**Versio:** 2.5.3 · **Postremo renovatum:** 22 Novembris 2026

**Status:** stabilis (modus sensoriorum novus est et experimentalis in instrumentis sine pyxide nautica absoluta) · **Sine rete:** plene (nexus ad Eclipsa-2027 interrete eget, solum cum premitur)

Linguae interfaciei: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Bolta caelum ostendit pro quolibet loco in Terra et quolibet momento inter annos 1900 et 2100: Solem, Lunam (cum phase recte depicta), planetas, 1627 stellas usque ad magnitudinem 5,0, sidera (cum nominibus Romanicis et Anglicis), eclipticam, aequatorem, reticula et Viam Lacteam stilizatam. Computat ortum, transitum meridianum et occasum, potest eventus proximos enumerare (phases lunares, coniunctiones, oppositiones, elongationes, anni tempora, eclipses) cum exportatione `.ics`, et paginam propriam habet pro eclipsi solari totali diei 2 Augusti 2027, cum condicionibus localibus, retrogrado numero, simulatione orbium et diagrammate zonae totalitatis. Omnia in navigatro interretiali peraguntur, sine rete.

![screenshot](screenshot.en.png)

Imago tabulae statum verum applicationis ostendit pro Bucharesta, die 14 Octobris 2026, hora 20:30 (UTC+3), cum Saturno electo; omnes valores localiter computantur, nihil simulatur.

**Live:** https://chiuta.github.io/apps/Bolta/

## Quomodo utaris

1. **Caelum.** Locum elige (index internus 282 urbium, coordinatae quas ipse scribis — etiam in forma `44°25′36″ N` —, vel bullam GPS) et momentum (campus datae/horae, "Nunc", gradus antrorsum/retrorsum, animatio a ×1 ad ×100000, si vis inversa). Zona horaria ex `Intl` venit; pro coordinatis manu insertis eam mutare potes.
2. **Conspectus.** "Totum caelum" totum hemisphaerium ostendit (zenith in medio, septentrio sursum, oriens sinistrorsum, ut tabula caelestis ab infra visa); alioqui fenestram vides cum campo variabili. Proiectio stereographica vel azimutalis aequidistans. Rota muris vel digitorum compressio magnificat, tractio conspectum movet. Sectio "Ostentatio" puncta cardinalia, horizontem, nomina stellarum et siderum, lineas, Viam Lacteam, eclipticam, aequatorem, reticula alt-azimutalia et aequatoria, Neptunum/Plutonem, atmosphaeram (caelum diurnum et crepusculum), refractionem et magnitudinem limitem accendit vel exstinguit.
3. **Obiecta.** Preme/tange obiectum vel quaere nomine (inclusis nominibus Romanicis siderum): tabula cum ascensione recta et declinatione apparentibus, altitudine, azimuto, magnitudine, distantia, elongatione, phase, ortu/transitu/occasu; "Ostende mihi" conspectum centrat, "Sequere" centratum tenet.
4. **Eventus.** Intervallum et genera eligis; Bolta in tergo computat (sine pagina impedienda), tabulam in tempore locali loci ostendit, "Salta ad momentum" caelum ad id momentum ducit, "Exporta .ics" calendarium RFC 5545 deponit.
5. **Praenuntiatio localis (nova in 2.0).** Pro loco in tabella Caelum, Bolta in spatio electo (a 30 diebus ad 2 annos) quaerit coniunctiones Lunae cum planetis et stellis zodiacalibus claris, **occultationes** (Luna planetam vel stellam tegit: tempora evanescentiae et reapparitionis, limbus implicatus, altitudo Lunae et condicio caeli) et coniunctiones planeta–planeta; per visibilitatem (Luna supra horizontem, Sol infra −6°), limen et magnitudinem stellae percola. “Ostende in caelo” ad momentum salit, Lunam eligit et sequitur; “Exporta .ics” eventus deponit. Parallaxis Lunae pro loco tuo adhibetur, itaque eventus ab urbe ad urbem differunt.
5b. **Via et nox repetita (nova in 2.0).** Iuxta vittam temporis, “Via” vestigium Solis, Lunae vel planetae electi inter stellas describit (±6 h … ±180 dies, cum hora/data in utroque fine et in medio); “Nox” ad occasum salit et sponte ad ortum lusa procedit.
6. **Eclipsis 2027.** Admonitiones de securitate primae veniunt; deinde condiciones locales (C1, maximum, C4, magnitudo, obscuratio, altitudo Solis, et in zona totalitatis etiam C2/C3 cum duratione totalitatis), retrogradus numerus, simulatio orbis Lunae supra Solem, diagramma zonae et tabula obscurationis pro urbibus Romaniae computatae.
6. **Caelum verbis.** Descriptio caeli scripta et tabula cum obiectis secundum altitudinem ordinatis, quodque cum "Ostende in caelo".
7. **Loca et data.** Loca servata, copia subsidiaria `.fff.json`, importatio, "Dele omnia".
8. **Modus ruber nocturnus** (selector thematis): omnes colores, etiam qui in tela sunt, rubri fiunt. Sunt etiam thema clarum et obscurum (per defectum systema sequitur).
9a. **Modus sensoriorum (2.1.0, 📱 supra dextrorsum in caelo).** In telephono vel tabula caelum sequitur quo instrumentum dirigis: directio partis posterioris instrumenti ex sensoriis orientationis computatur (pyxis nautica et gyroscopium, W3C `deviceorientation`), conspectus a "toto caelo" ad fenestram transit et restituitur cum modum exstinguis. **Neque cameram neque rete** adhibet; in iOS navigator licentiam sensoriorum motus petit cum bullam premis. Si instrumentum nullam orientationem mittit (e.g. computatrum mensale), modus se post 2,5 s exstinguit. Limites: pyxis septentrionem magneticum dat (sine correctione declinationis), accuratio est paucorum graduum et a calibratione pendet; si instrumentum pyxidem absolutam non habet, septentrio tantum approximatus est (nuntius id dicit). **Non** est superimpositio realitatis auctae in imagine camerae (vide "Non peractum" in `CHANGELOG.md`).
9b. **Modus ruber nocturnus celer (2.1.0, 🔴).** Bulla iuxta ⌂ thema rubrum accendit et exstinguit (thema prius restituit); thema rubrum ipsum iam in selectore thematum aderat.
9c. **Correctio septentrionis et modus camerae (2.2.0).** In modo sensoriorum tabula sub caelo apparet: index labilis −180°…+180° pyxidem aberrantem vel declinationem magneticam corrigit (non sponte corrigitur), et “Ad Solem/Lunam compone” correctionem ex corpore supra horizontem ponit (partem posteriorem telephoni ad id dirige; numquam Solem recta intuere). “📷 Camera (AR)” cameram posteriorem sub tela caeli pellucida ostendit (camera solum clic incipit, nihil recordatur aut mittitur; campus visus manu ponitur, 20°–100°, itaque congruentia cum caelo approximata est). Cessatio AR vel modi sensoriorum vestigia camerae finit.
9c. **Vide etiam: Eclipsa-2027.** Tabella eclipsis ad [Eclipsa-2027](https://chiuta.github.io/Eclipsa-2027/) nectit, aliam applicationem de eadem eclipsi (tabula zonae totalitatis). Duae applicationes diversae sunt neque confusae; Eclipsa-2027 retro nectit.
9. **Impressio et exportatio.** "Imprime" tabulam ut SVG vectoriale adhibet; SVG et PNG deponi possunt (cum optione colorum inversorum pro charta).
10. **Tabellarium.** Tela plene regi potest: sagittae (conspectum movent), `+`/`−`, `Home`, `Space` (animatio), `N` (nunc), `,` et `.` (gradus), `F` (totum caelum), `G` (reticulum), `C` (sidera), `0`–`8` (Sol, Luna, planetae), `Enter`, `Esc`, et tabellae sagittis mutantur.

## Quid NON faciat, et limites

- **Non est instrumentum navigationis** neque idoneum ad astrophotographiam subtilem vel ad observationes occultationum tempore mensuratas: tempora Praenuntiationis indicativa sunt, in margine vittae visibilitatis eventus a paucis chiliometris et a profilo limbi lunaris pendet (tales eventus “prope limitem” notantur), et altitudines geometricae sunt, sine refractione.
- **Accuratio** est ea quae in `fff-kit/docs/ephem.md` declaratur: positiones apparentes Solis et planetarum ≤ 3″ (Neptunus ≤ 5″), Luna ≤ 1,5″, ortus/occasus Solis ≤ 6 s et Lunae ≤ 25 s respectu exemplaris referentiae, phases lunares ≤ 30 s, in annis 1900–2100. ΔT futurum incertum est (secundae usque ad 2035, minutae versus 2100). Aberratio diurna, parallaxis stellaris et terrenum locale non exemplantur.
- **Stellae:** tantum eae cum magnitudine ≤ 5,0 (1627, ex Hipparcho); **nulla obiecta NGC/Messier**, nullae cometae, asteroides vel satellites. Nomina propria sunt IAU (156 stellae ≤ 3,0).
- **Via Lactea stilizata est** (exemplar ex matrice galactica, non photographia) et ad orientationem tantum servit. Color caeli crepusculi, claritas et magnitudo limes secundum Solem approximationes visuales sunt, non exemplar photometricum. Color stellarum ex indice B−V venit (approximatio).
- **Coordinatae urbium** rotundatae sunt (≈ 0,01°); coordinatas non finxi: index urbes tantum notas continet. Pro accuratione, coordinatas tuas insere. Zona horaria ex base datorum navigatri (`Intl`) venit, itaque zonae cum novis regulis in navigatris vetustis obsoletae esse possunt.
- **Refractio** (Sæmundsson, 1010 hPa, 10 °C) optionalis est et prope horizontem approximata.
- **Eventus:** coniunctiones Luna–planeta geocentricae sunt (parallaxis Lunae appropinquationem usque ad ~1° pro observatore movere potest); eclipses, praeter eam anni 2027, tantum **notantur** cum Luna nova/plena prope nodum est (|β| < 1,58°), sine genere vel visibilitate; eclipses lunares non singillatim computantur. Eclipsis anni 2027 sola est cum condicionibus localibus computata.
- **Eclipsis anni 2027:** valores a Bolta computantur, **non sunt officiales**; ne eis fidas ad filtrum removendum. Pro Romania, margo erroris in `docs/ephem.md` declaratus: contactus et maximum ≈ ±3 s respectu computationis referentiae independentis; obscuratio ≤ 0,05 puncta centesimalia (max. 0,01 respectu referentiae) plus incertitudo ΔT (≈ ±1 s ⇒ ±0,01 p.c.). Diagramma zonae tabulam fundamentalem non habet (tantum reticulum coordinatarum et loca signa); limites zonae partialis non computantur. Simulatio orbium illustrativa est (corona stilizata est).
- **Securitas:** Solem ne intuearis sine filtris ISO 12312-2 certificatis; in Romania eclipsis tantum partialis est, itaque filtrum semper necessarium est.
- Intervallum temporis ad 1900–2100 limitatur; perscrutatio eventuum ad summum ~20 annos simul.
- Translationes automaticae sunt (vide infra).

## Secretum

Localiter operatur et nihil mittit. CSP omnem nexum retis prohibet (`connect-src 'none'`). Positio GPS **solum** petitur cum bullam "Utere loco meo (GPS)" premis (cum explicatione antea), semel adhibetur et non transmittitur. Localiter (localStorage, claves `fff.bolta.*`) tantum lingua, thema, optiones ostentationis, locus postremus et loca servata servantur. "Dele omnia" omnia removet.

## Formae

- **Initus:** copia subsidiaria `.fff.json` (`{"format":"fff-bundle","schema":1,"app":"Bolta",…}`) cum locis servatis; coordinatae decimales vel gradus–minuta–secundae (`44°25′36″ N`, `12.5 W`).
- **Exitus:** `.ics` (RFC 5545: CRLF, lineae ad 75 UTF-8 bytes plicatae, effugia, UID singulares), SVG, PNG, `.fff.json`, impressio.

## Technica

Unum fasciculum `index.html` (≈ 575 KiB), sine bibliothecis externis et sine litterarum formis externis. Moduli astronomici `ephem.js` et `ephem-stars.js` ex `fff-kit` **inline, immutati, descripti sunt**, ut applicatio per se sufficiens maneat; instrumentarium non iniectatur neque mutatur.

- **Delineatio:** tela 2D. Proiectio stereographica (k = 2/(1+Z)) vel azimutalis aequidistans (k = θ/sin θ) in basi conspectus orthonormali; in modo "totum caelum" conspectus ad zenith est (188,8° stereographica / 195,6° aequidistans). Horizon est polygonum exemplatum circuli maximi alt = 0, et terra regula paris–imparis impletur.
- **Stellae:** positiones ex `starPosition` bibliothecae veniunt (motus proprius, praecessio, nutatio, aberratio). Celeritatis causa, in unaquaque tabella matrix rotationis ex 3 vocationibus basalibus et vector aberrationis primi ordinis computatur; differentia a vocatione directa pro unaquaque stella est ≤ 0,16″ in 4660 stellis in probationibus infra.
- **Caelum:** fundus dies/crepusculum/nox imago est resolutionis humilis secundum altitudinem Solis; magnitudo limes per diem decrescit; Via Lactea exemplar est in coordinatis galacticis.
- **Phasis Lunae:** terminator ellipsis est; orientatio est directio ad Solem in circulo maximo, in tabula.
- **Eventus:** Luna omni 4 h exemplata, planetae cottidie cum interpolatione Catmull–Rom, perfectio per quaestionem ternariam/bisectionem; exsecutio in partibus asynchronis. Anni tempora per bisectionem in longitudine Solis.
- **Eclipsis:** condiciones locales ex `E.eclipse.local` (elementa Besseliana directe ex ephemeridibus computata); simulatio aream intersectionis duorum circulorum cum radio topocentrico Lunae adhibet (k = 0,2725076).
- **CSP:** `default-src 'none'; script-src` cum hashis sha256 (recomputatis per `fff-kit/lib/csp.mjs`, 6 scripta inline); `style-src 'unsafe-inline'` (stilus in fasciculo inline est); `img-src data: blob:` (PNG exportata, icon); `worker-src blob:` et `media-src data: blob:` ex exemplari communi manent, non adhibita; `connect-src 'none'`. Nullum `eval`, nulli tractatores inline. Nulla remissio respectu exemplaris.
- **Probationes** (`tests/test.mjs`, Playwright, rete prohibitum, CSP applicata) positiones ostensas cum bibliotheca referentiae in 20 momentis/locis comparant, proiectionem examinant (stella in zenith in medio, proiectio/inversa), phases lunares 2026–2027 contra implementationem independentem Meeusii (cap. 49) et contra data publicata, oppositiones/elongationes/anni tempora nota, validitatem `.ics` (validator proprius et `icalendar` Pythonis), eclipsim anni 2027 (maximum 10:07:50 TD, Luxor totalis 380 s, Bucharesta 51,2%), axe-core (0 violationes in 3 thematibus × 6 tabellis), tabellarium, telephonum mobile 360 px, exportationem/importationem et effectum delineationis.

**Effectus mensuratus** (Chromium sine capite, rendering programmatum, computatrum cum aliis processibus communicatum, itaque numeri indicativi sunt): 1627 stellae cum lineis, nominibus et Via Lactea, tela 864×548: mediana tabulae plenae (computatio + delineatio) ≈ 3,3 ms (≈ 300 tabulae/s theoretice), medium ≈ 15 ms propter interruptiones sporadicas machinae oneratae; in circuitu `requestAnimationFrame` cum animatione ≈ 48 tabulae/s sub onere mensurata sunt. Meta 60 tabularum/s secundum medianam attingitur, in instrumento onerato non praestatur.

## Tertiae partes

Codex astronomicus insertus ex `fff-kit` venit (fontes et licentiae in `fff-kit/THIRD-PARTY.md`):

- **VSOP87D** (Bretagnon & Francou 1988; CDS VI/81), per `astronomia` (Sonia Keys, commenthol) extractum — data scientifica libera; involucrum MIT.
- **ELP/MPP02** (Chapront & Francou 2002) et tabulae **Meeusii** (*Astronomical Algorithms*, ed. 2: Luna, nutatio, Pluto) — coefficientes numerici cum citatione; transcriptio ex `astronomia` (MIT).
- **ΔT:** polynomia Espenak–Meeus (NASA TP-2006-214141, publica) et tabula IERS 1973–2027 (data publica).
- **Catalogus stellarum:** Hipparcos, nova reductio (van Leeuwen 2007; ESA — data publica), per `hipparcos-catalog` (MIT); V, B−V, designationes, figurae siderum ex **d3-celestial** (Olaf Frohn, BSD-3-Clause), ex XHIP et indice WGSN IAU derivatae.
- Nomina Romanica siderum consueta/proposita sunt, **non nomenclatura officialis**.

Textus licentiarum, ad redistributionem requisiti:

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

Hipparcos (ESA) ut data publica distribuitur; JPL DE421/DE423 ad bibliothecam verificandam tantum servierunt (in `fff-kit`), non includuntur.

## Translationes

Interfacies 8 linguas habet: Romanicam (per defectum) et Anglicam, ab auctore scriptas; Francogallica, Italica, Hispanica, Lusitana, Hungarica et Germanica translationes automaticae sunt, a locutoribus nativis non verificatae. Nomina siderum Romanice et Anglice dantur.

## Licentia

MIT — vide fasciculum `LICENSE` in radice repositorii. Partes tertiarum partium sub suis licentiis manent, supra enumeratis.

## Historia

- **2.2.0 — 2026-10-27** (prior: v2.1.0): correctio septentrionis (index labilis, compositio ad Solem/Lunam) et modus camerae (AR). Vide `CHANGELOG.md`.
- **2.1.0 — 2026-10-27** (prior: v1.1.2): modus sensoriorum (📱), modus ruber nocturnus celer (🔴), nexus ad Eclipsa-2027. Vide `CHANGELOG.md`.
- **1.1.2 — 2026-10-19:** bulla "← retro ad <source>" pro `from=terra|orarium|vatra|fieldobserver|nota-zero` (8 linguae; ceterae valores neglegantur). Parametrum `from` non servatur.
- **1.1.1 — 2026-10-18:** locus ex nexu solum pro sessione valet, `#t&ll` sine tabella, vera validatio datae.
- **1.1.0 — 2026-10-18:** nexus profundus `#sky&t=&ll=`.
- **1.0.0 — 2026-10-14:** prima versio.

## Nexus profundi

`#sky&t=2087-05-17T02:35:00Z&ll=59.9139,10.7522` caelum in momento indicato (UTC, 1900–2100) et loco aperit; parametra invalida (inclusis datis non exstantibus ut 2026-02-31) neglegantur, cum nuntio. Locus ex nexu solum pro sessione praesenti valet: non servatur neque locum tuum substituit (zona horaria instrumenti adhibetur). Nexus etiam sine nomine tabellae operatur (`#t=…&ll=…`). `#<tab>` (sky, events etc.) validum manet.
- **2.0.0 — 2026-10-26:** “Caelum per tempus”: tabella Praenuntiatio (coniunctiones Luna–planeta/stella, occultationes cum evanescentia et reapparitione, coniunctiones planeta–planeta, pro loco electo, cum parallaxi Lunae), via inter stellas pro obiecto electo, et bulla “Nox” (occasus → ortus sponte lusus).
