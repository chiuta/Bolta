# Bolta — offline planetárium

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 2.5.3 · **Posledná aktualizácia:** 22. 11. 2026

**Stav:** stabilná (režim senzorov je nový a experimentálny na zariadeniach bez absolútneho kompasu) · **Offline:** úplne (odkaz na Eclipsa-2027 vyžaduje internet, a to len keď naň kliknete)

Jazyky rozhrania: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Bolta zobrazuje oblohu pre ľubovoľné miesto na Zemi a ľubovoľný okamih medzi rokmi 1900 a 2100: Slnko, Mesiac (so správne vykreslenou fázou), planéty, 1627 hviezd do magnitúdy 5,0, súhvezdia (s rumunskými a anglickými názvami), ekliptiku, rovník, siete a štylizovanú Mliečnu cestu. Počíta východ, prechod meridiánom a západ, vie vypísať blízke udalosti (fázy Mesiaca, konjunkcie, opozície, elongácie, ročné obdobia, zatmenia) s exportom do `.ics` a má osobitnú stránku pre úplné zatmenie Slnka 2. augusta 2027 s miestnymi podmienkami, odpočítavaním, simuláciou diskov a diagramom pásma totality. Všetko beží v prehliadači, bez siete.

![screenshot](screenshot.en.png)

Snímka obrazovky ukazuje skutočný stav aplikácie pre Bukurešť, 14. októbra 2026, 20:30 (UTC+3), s vybraným Saturnom; všetky hodnoty sa počítajú lokálne, nič nie je simulované.

**Naživo:** https://chiuta.github.io/apps/Bolta/

## Ako to používať

1. **Obloha.** Vyberte miesto (vnútorný zoznam 282 miest, súradnice, ktoré zadáte — aj v tvare `44°25′36″ N` —, alebo tlačidlo GPS) a okamih (pole dátumu/času, „Teraz”, kroky dopredu/dozadu, animácia od ×1 do ×100000, voliteľne opačne). Časové pásmo pochádza z `Intl`; pri ručne zadaných súradniciach ho môžete zmeniť.
2. **Zobrazenie.** „Celá obloha” ukazuje celú pologuľu (zenit v strede, sever hore, východ vľavo, ako mapa oblohy videná zdola); inak vidíte okno s premenlivým zorným poľom. Stereografická alebo azimutálna ekvidištančná projekcia. Koliesko myši alebo stiahnutie prstov približuje, ťahanie posúva zobrazenie. Sekcia „Zobrazenie” zapína a vypína svetové strany, horizont, názvy hviezd a súhvezdí, čiary, Mliečnu cestu, ekliptiku, rovník, alt-azimutálnu a rovníkovú sieť, Neptún/Pluto, atmosféru (denná obloha a súmrak), refrakciu a medznú magnitúdu.
3. **Objekty.** Kliknite/ťuknite na objekt alebo vyhľadajte podľa názvu (vrátane rumunských názvov súhvezdí): otvorí sa panel so zdanlivou rektascenziou a deklináciou, výškou, azimutom, magnitúdou, vzdialenosťou, elongáciou, fázou, východom/prechodom/západom; „Ukáž mi” vycentruje zobrazenie, „Sledovať” ho drží v strede.
4. **Udalosti.** Zvolíte interval a kategórie; Bolta počíta na pozadí (bez blokovania stránky), zobrazí tabuľku v miestnom čase miesta, „Skok na okamih” prenesie oblohu na daný okamih, „Export .ics” stiahne kalendár RFC 5545.
5. **Miestna predpoveď (nové v 2.0).** Pre miesto z karty Obloha Bolta v zvolenom rozsahu (od 30 dní do 2 rokov) hľadá konjunkcie Mesiaca s planétami a jasnými zverokruhovými hviezdami, **zákryty** (Mesiac zakrýva planétu alebo hviezdu: časy zmiznutia a opätovného objavenia, dotknutý okraj, výška Mesiaca a stav oblohy) a konjunkcie planét navzájom; filtrujte podľa viditeľnosti (Mesiac nad horizontom, Slnko pod −6°), prahu a magnitúdy hviezdy. „Ukázať na oblohe” skočí na okamih, vyberie Mesiac a sleduje ho; „Export .ics” stiahne udalosti. Paralaxa Mesiaca sa uplatňuje pre vaše miesto, takže výsledky sa líšia od mesta k mestu.
5b. **Dráha a prehratá noc (nové v 2.0).** Vedľa lišty času „Dráha” vykreslí stopu vybraného Slnka, Mesiaca alebo planéty medzi hviezdami (±6 h … ±180 dní, s časom/dátumom na oboch koncoch a v strede); „Noc” skočí na západ Slnka a automaticky prehráva až do východu.
6. **Zatmenie 2027.** Najprv bezpečnostné upozornenia; potom miestne podmienky (C1, maximum, C4, magnitúda, zakrytie, výška Slnka a v pásme totality aj C2/C3 s trvaním totality), odpočítavanie, simulácia lunárneho disku nad Slnkom, diagram pásma a tabuľka zakrytia vypočítaného pre mestá Rumunska.
6. **Obloha slovami.** Textový opis oblohy a tabuľka s objektmi usporiadanými podľa výšky, každý s „Ukázať na oblohe”.
7. **Miesta a údaje.** Uložené miesta, záloha `.fff.json`, import, „Vymazať všetko”.
8. **Červený nočný režim** (výber témy): všetky farby, vrátane tých na plátne, sa zmenia na červené. K dispozícii je aj svetlá a tmavá téma (predvolene podľa systému).
9a. **Režim senzorov (2.1.0, 📱 vpravo hore na oblohe).** Na telefóne alebo tablete obloha sleduje, kam zariadenie namierite: smer zadnej strany zariadenia sa počíta zo snímačov orientácie (kompas a gyroskop, W3C `deviceorientation`), zobrazenie sa z „celej oblohy” prepne na okno a po vypnutí režimu sa obnoví. Nepoužíva **ani kameru, ani sieť**; na iOS prehliadač po stlačení tlačidla požiada o povolenie pre snímače pohybu. Ak zariadenie neposiela orientáciu (napr. stolový počítač), režim sa po 2,5 s sám vypne. Obmedzenia: kompas dáva magnetický sever (bez korekcie deklinácie), presnosť je niekoľko stupňov a závisí od kalibrácie; ak zariadenie nemá absolútny kompas, sever je len približný (hlásenie to uvedie). **Nejde** o prekrytie rozšírenej reality na obraze z kamery (pozri „Not implemented” v `CHANGELOG.md`).
9b. **Rýchly červený nočný režim (2.1.0, 🔴).** Tlačidlo vedľa ⌂ zapína a vypína červenú tému (obnoví predchádzajúcu); samotná červená téma už vo výbere tém existovala.
9c. **Korekcia severu a režim kamery (2.2.0).** V režime senzorov sa pod oblohou zobrazí panel: posuvník −180°…+180° opraví nepresný kompas alebo magnetickú deklináciu (automaticky sa neopravuje) a „Zarovnať podľa Slnka/Mesiaca” nastaví korekciu podľa telesa nad horizontom (namierte naň zadnú stranu telefónu; nikdy sa nepozerajte priamo na Slnko). „📷 Kamera (AR)” zobrazí zadnú kameru pod priehľadným plátnom oblohy (kamera sa spustí len po kliknutí, nič sa nenahráva ani neodosiela; zorné pole sa nastavuje ručne, 20°–100°, takže zhoda s oblohou je približná). Zastavenie AR alebo režimu senzorov ukončí stopy kamery.
9c. **Pozri aj: Eclipsa-2027.** Karta zatmenia odkazuje na [Eclipsa-2027](https://chiuta.github.io/Eclipsa-2027/), inú aplikáciu o tom istom zatmení (mapa pásma totality). Sú to rozdielne aplikácie a nie sú zlúčené; Eclipsa-2027 odkazuje späť.
9. **Tlač a export.** „Tlač” používa mapu ako vektorové SVG; možno stiahnuť SVG a PNG (s možnosťou invertovaných farieb pre papier).
10. **Klávesnica.** Plátno sa dá plne ovládať: šípky (posun zobrazenia), `+`/`−`, `Home`, `Space` (animácia), `N` (teraz), `,` a `.` (krok), `F` (celá obloha), `G` (sieť), `C` (súhvezdia), `0`–`8` (Slnko, Mesiac, planéty), `Enter`, `Esc`, a karty sa prepínajú šípkami.

## Čo NErobí, a obmedzenia

- **Nie je to navigačný prístroj** a nie je vhodný na presnú astrofotografiu ani na časované pozorovania zákrytov: časy v Predpovedi sú orientačné, na okraji pásma viditeľnosti výsledok závisí od niekoľkých kilometrov a od profilu okraja Mesiaca (takéto udalosti sú označené „blízko hranice”) a výšky sú geometrické, bez refrakcie.
- **Presnosť** je taká, ako je uvedená v `fff-kit/docs/ephem.md`: zdanlivé polohy Slnka a planét ≤ 3″ (Neptún ≤ 5″), Mesiaca ≤ 1,5″, východ/západ Slnka ≤ 6 s a Mesiaca ≤ 25 s voči referenčnému modelu, fázy Mesiaca ≤ 30 s, v rokoch 1900–2100. Budúce ΔT je neisté (sekundy do 2035, minúty smerom k 2100). Denná aberácia, hviezdna paralaxa a miestny terén nie sú modelované.
- **Hviezdy:** len tie s magnitúdou ≤ 5,0 (1627, z Hipparcosu); **nie sú tu objekty NGC/Messier**, kométy, asteroidy ani satelity. Vlastné mená sú mená IAU (156 hviezd ≤ 3,0).
- **Mliečna cesta je štylizovaná** (model z galaktickej matice, nie fotografia) a slúži len na orientáciu. Farba súmračnej oblohy, jas a medzná magnitúda v závislosti od Slnka sú vizuálne aproximácie, nie fotometrický model. Farba hviezd pochádza z indexu B−V (aproximácia).
- **Súradnice miest** sú zaokrúhlené (≈ 0,01°); súradnice som si nevymýšľal: zoznam obsahuje len známe mestá. Pre presnosť zadajte vlastné súradnice. Časové pásmo pochádza z databázy prehliadača (`Intl`), takže pásma s novými pravidlami môžu byť v starých prehliadačoch zastarané.
- **Refrakcia** (Sæmundsson, 1010 hPa, 10 °C) je voliteľná a pri horizonte približná.
- **Udalosti:** konjunkcie Mesiaca s planétami sú geocentrické (paralaxa Mesiaca môže posunúť priblíženie pre pozorovateľa až o ~1°); zatmenia, okrem tohto z roku 2027, sa len **označujú**, keď je nov/spln blízko uzla (|β| < 1,58°), bez typu a viditeľnosti; zatmenia Mesiaca sa podrobne nepočítajú. Zatmenie 2027 je jediné vypočítané s miestnymi podmienkami.
- **Zatmenie 2027:** hodnoty vypočítala Bolta, **nie sú oficiálne**; nespoliehajte sa na ne pri snímaní filtra. Pre Rumunsko je uvedená miera chyby v `docs/ephem.md`: kontakty a maximum ≈ ±3 s voči nezávislému referenčnému výpočtu; zakrytie ≤ 0,05 percentuálneho bodu (max. 0,01 voči referencii) plus neistota ΔT (≈ ±1 s ⇒ ±0,01 p. b.). Diagram pásma nemá podkladovú mapu (len súradnicovú sieť a orientačné lokality); hranice zóny čiastočného zatmenia sa nepočítajú. Simulácia diskov je ilustratívna (koróna je štylizovaná).
- **Bezpečnosť:** nepozerajte sa na Slnko bez filtrov certifikovaných podľa ISO 12312-2; v Rumunsku je zatmenie len čiastočné, takže filter je potrebný stále.
- Časový interval je obmedzený na 1900–2100; vyhľadávanie udalostí na najviac ~20 rokov naraz.
- Preklady sú automatické (pozri nižšie).

## Súkromie

Beží lokálne a nič neodosiela. CSP blokuje akékoľvek sieťové spojenie (`connect-src 'none'`). Poloha GPS sa vyžiada **iba** po stlačení tlačidla „Použiť moju polohu (GPS)” (s vysvetlením vopred), použije sa raz a neprenáša sa. Lokálne (localStorage, kľúče `fff.bolta.*`) sa uchovávajú len jazyk, téma, možnosti zobrazenia, posledné miesto a uložené miesta. „Vymazať všetko” odstráni všetko.

## Formáty

- **Vstup:** záloha `.fff.json` (`{"format":"fff-bundle","schema":1,"app":"Bolta",…}`) s uloženými miestami; desatinné súradnice alebo stupne–minúty–sekundy (`44°25′36″ N`, `12.5 W`).
- **Výstup:** `.ics` (RFC 5545: CRLF, riadky zalomené na 75 bajtov UTF-8, escapovanie, jedinečné UID), SVG, PNG, `.fff.json`, tlač.

## Technické údaje

Jediný súbor `index.html` (≈ 575 KiB), bez externých knižníc a externých písiem. Astronomické moduly `ephem.js` a `ephem-stars.js` z `fff-kit` sú **skopírované priamo dovnútra, nezmenené**, aby aplikácia zostala samostatná; sada sa nevkladá a nemení.

- **Vykresľovanie:** 2D plátno. Stereografická projekcia (k = 2/(1+Z)) alebo azimutálna ekvidištančná (k = θ/sin θ) na ortonormálnej báze zobrazenia; v režime „celá obloha” je zobrazenie v zenite (188,8° stereografická / 195,6° ekvidištančná). Horizont je vzorkovaný mnohouholník veľkej kružnice alt = 0 a zem sa vypĺňa pravidlom párne–nepárne.
- **Hviezdy:** polohy pochádzajú z knižničnej funkcie `starPosition` (vlastný pohyb, precesia, nutácia, aberácia). Pre rýchlosť sa v každom snímku počíta rotačná matica z 3 základných volaní a vektor aberácie prvého rádu; rozdiel oproti priamemu volaniu pre každú hviezdu je ≤ 0,16″ na 4660 hviezdach v nižšie uvedených testoch.
- **Obloha:** pozadie deň/súmrak/noc je obraz s nízkym rozlíšením ako funkcia výšky Slnka; medzná magnitúda cez deň klesá; Mliečna cesta je model v galaktických súradniciach.
- **Fáza Mesiaca:** terminátor je elipsa; orientácia je smer k Slnku po veľkej kružnici, na obrazovke.
- **Udalosti:** Mesiac vzorkovaný každé 4 h, planéty denne s Catmullovou–Romovou interpoláciou, spresnenie ternárnym hľadaním/bisekciou; vykonávanie v asynchrónnych dávkach. Ročné obdobia bisekciou podľa dĺžky Slnka.
- **Zatmenie:** miestne podmienky z `E.eclipse.local` (Besselove elementy vypočítané priamo z efemerid); simulácia používa plochu prekrytia dvoch kruhov s topocentrickým polomerom Mesiaca (k = 0,2725076).
- **CSP:** `default-src 'none'; script-src` s hašmi sha256 (prepočítanými pomocou `fff-kit/lib/csp.mjs`, 6 vložených skriptov); `style-src 'unsafe-inline'` (štýl je vložený v súbore); `img-src data: blob:` (exportované PNG, ikona); `worker-src blob:` a `media-src data: blob:` zostali zo spoločnej šablóny, nepoužité; `connect-src 'none'`. Žiadne `eval`, žiadne vložené obslužné funkcie. Žiadne uvoľnenie oproti šablóne.
- **Testy** (`tests/test.mjs`, Playwright, sieť zablokovaná, CSP uplatnené) porovnávajú zobrazené polohy s referenčnou knižnicou v 20 okamihoch/miestach, kontrolujú projekciu (hviezda v zenite v strede, projekcia/inverzia), fázy Mesiaca 2026–2027 voči nezávislej implementácii podľa Meeusa (kap. 49) a publikovaným údajom, známe opozície/elongácie/ročné obdobia, platnosť `.ics` (vlastný validátor a pythonovský `icalendar`), zatmenie 2027 (maximum 10:07:50 TD, Luxor úplné 380 s, Bukurešť 51,2 %), axe-core (0 porušení v 3 témach × 6 kartách), klávesnicu, mobil 360 px, export/import a výkon vykresľovania.

**Nameraný výkon** (headless Chromium, softvérové vykresľovanie, počítač zdieľaný s inými procesmi, takže čísla sú orientačné): 1627 hviezd s čiarami, názvami a Mliečnou cestou, plátno 864×548: medián celého snímku (výpočet + vykreslenie) ≈ 3,3 ms (≈ 300 snímok/s teoreticky), priemer ≈ 15 ms kvôli občasným prerušeniam zaťaženého stroja; v slučke `requestAnimationFrame` s animáciou sa pri záťaži nameralo ≈ 48 snímok/s. Cieľ 60 snímok/s sa dosahuje podľa mediánu, nie je zaručený na zaťaženom zariadení.

## Tretie strany

Vložený astronomický kód pochádza z `fff-kit` (zdroje a licencie v `fff-kit/THIRD-PARTY.md`):

- **VSOP87D** (Bretagnon & Francou 1988; CDS VI/81), extrahované cez `astronomia` (Sonia Keys, commenthol) — voľné vedecké údaje; balenie MIT.
- **ELP/MPP02** (Chapront & Francou 2002) a tabuľky **Meeus** (*Astronomical Algorithms*, 2. vyd.: Mesiac, nutácia, Pluto) — číselné koeficienty s citáciou; prepis z `astronomia` (MIT).
- **ΔT:** polynómy Espenak–Meeus (NASA TP-2006-214141, verejné) a tabuľka IERS 1973–2027 (verejné údaje).
- **Katalóg hviezd:** Hipparcos, nová redukcia (van Leeuwen 2007; ESA — verejné údaje), cez `hipparcos-catalog` (MIT); V, B−V, označenia, obrazce súhvezdí z **d3-celestial** (Olaf Frohn, BSD-3-Clause), odvodené z XHIP a zoznamu IAU WGSN.
- Rumunské názvy súhvezdí sú zaužívané/navrhnuté, **nie oficiálna nomenklatúra**.

Texty licencií, potrebné na redistribúciu:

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

Hipparcos (ESA) sa distribuuje ako verejné údaje; JPL DE421/DE423 slúžili len na overenie knižnice (v `fff-kit`), nie sú zahrnuté.

## Preklady

Rozhranie má 8 jazykov: rumunčinu (predvolená) a angličtinu, ktoré napísal autor; francúzština, taliančina, španielčina, portugalčina, maďarčina a nemčina sú automatické preklady, neoverené rodenými hovorcami. Názvy súhvezdí sú uvedené v rumunčine a angličtine.

## Licencia

MIT — pozri súbor `LICENSE` v koreni repozitára. Súčasti tretích strán zostávajú pod vlastnými licenciami uvedenými vyššie.

## História

- **2.2.0 — 2026-10-27** (predchádzajúca: v2.1.0): korekcia severu (posuvník, zarovnanie podľa Slnka/Mesiaca) a režim kamery (AR). Pozri `CHANGELOG.md`.
- **2.1.0 — 2026-10-27** (predchádzajúca: v1.1.2): režim senzorov (📱), rýchly červený nočný režim (🔴), odkaz na Eclipsa-2027. Pozri `CHANGELOG.md`.
- **1.1.2 — 2026-10-19:** tlačidlo „← späť na <zdroj>” pre `from=terra|orarium|vatra|fieldobserver|nota-zero` (8 jazykov; iné hodnoty sa ignorujú). Parameter `from` sa neukladá.
- **1.1.1 — 2026-10-18:** miesto z odkazu platí len pre reláciu, `#t&ll` bez karty, skutočná validácia dátumu.
- **1.1.0 — 2026-10-18:** hĺbkový odkaz `#sky&t=&ll=`.
- **1.0.0 — 2026-10-14:** prvá verzia.

## Hĺbkové odkazy

`#sky&t=2087-05-17T02:35:00Z&ll=59.9139,10.7522` otvorí oblohu v uvedenom okamihu (UTC, 1900–2100) a na uvedenom mieste; neplatné parametre (vrátane neexistujúcich dátumov ako 2026-02-31) sa ignorujú, so správou. Miesto z odkazu platí len pre aktuálnu reláciu: neukladá sa a nenahrádza vaše miesto (použije sa časové pásmo zariadenia). Odkaz funguje aj bez názvu karty (`#t=…&ll=…`). `#<tab>` (sky, events atď.) zostáva platný.
- **2.0.0 — 2026-10-26:** „Obloha v čase”: karta Predpoveď (konjunkcie Mesiac–planéta/hviezda, zákryty so zmiznutím a opätovným objavením, konjunkcie planét navzájom, pre zvolené miesto, s paralaxou Mesiaca), dráha medzi hviezdami pre vybraný objekt a tlačidlo „Noc” (západ → východ, prehráva sa automaticky).
