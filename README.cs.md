# Bolta — offline planetárium

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verze:** 2.5.3 · **Naposledy aktualizováno:** 22. 11. 2026

**Stav:** stabilní (režim senzorů je nový a experimentální na zařízeních bez absolutního kompasu) · **Offline:** úplně (odkaz na Eclipsa-2027 vyžaduje internet, a to jen po kliknutí)

Jazyky rozhraní: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Bolta zobrazuje oblohu pro libovolné místo na Zemi a libovolný okamžik mezi lety 1900 a 2100: Slunce, Měsíc (se správně vykreslenou fází), planety, 1627 hvězd do magnitudy 5,0, souhvězdí (s rumunskými a anglickými názvy), ekliptiku, rovník, souřadnicové sítě a stylizovanou Mléčnou dráhu. Počítá východ, průchod meridiánem a západ, umí vypsat blízké události (fáze Měsíce, konjunkce, opozice, elongace, roční období, zatmění) s exportem do `.ics` a má věnovanou stránku pro úplné zatmění Slunce 2. srpna 2027 s místními podmínkami, odpočtem, simulací kotoučů a diagramem pásma totality. Vše běží v prohlížeči, bez sítě.

![screenshot](screenshot.en.png)

Snímek obrazovky ukazuje skutečný stav aplikace pro Bukurešť, 14. října 2026, 20:30 (UTC+3), s vybraným Saturnem; všechny hodnoty jsou počítány lokálně, nic není simulováno.

**Živě:** https://chiuta.github.io/apps/Bolta/

## Jak ji používat

1. **Obloha.** Zvolte místo (interní seznam 282 měst, souřadnice, které zadáte — i ve tvaru `44°25′36″ N` —, nebo tlačítko GPS) a okamžik (pole datum/čas, „Nyní“, kroky vpřed/vzad, animace od ×1 do ×100000, volitelně obráceně). Časové pásmo se přebírá z `Intl`; u ručně zadaných souřadnic je lze změnit.
2. **Pohled.** „Celá obloha“ zobrazí celou polokouli (zenit uprostřed, sever nahoře, východ vlevo, jako mapa oblohy při pohledu zdola); jinak vidíte okno s proměnným zorným polem. Stereografická nebo azimutální ekvidistantní projekce. Kolečko myši nebo štípnutí prsty mění zvětšení, tažení posouvá pohled. Sekce „Zobrazení“ zapíná a vypíná světové strany, horizont, názvy hvězd a souhvězdí, čáry, Mléčnou dráhu, ekliptiku, rovník, výškoazimutální a rovníkové souřadnicové sítě, Neptun/Pluto, atmosféru (denní obloha a soumrak), refrakci a mezní magnitudu.
3. **Objekty.** Klikněte/klepněte na objekt nebo hledejte podle jména (včetně rumunských názvů souhvězdí): panel s přímým vzestupem a deklinací zdánlivé polohy, výškou, azimutem, magnitudou, vzdáleností, elongací, fází, východem/průchodem/západem; „Ukaž mi“ vycentruje pohled, „Sledovat“ jej udržuje vycentrovaný.
4. **Události.** Zvolíte interval a kategorie; Bolta počítá na pozadí (bez blokování stránky), zobrazí tabulku v místním čase daného místa, „Přejít na okamžik“ přenese oblohu na ten okamžik, „Export .ics“ stáhne kalendář podle RFC 5545.
5. **Místní předpověď (novinka ve verzi 2.0).** Pro místo na záložce Obloha Bolta prohledá zvolené období (30 dní až 2 roky) a hledá konjunkce Měsíce s planetami a jasnými zvěrokruhovými hvězdami, **zákryty** (Měsíc zakryje planetu nebo hvězdu: časy zmizení a opětovného objevení, příslušný okraj, výška Měsíce a stav oblohy) a konjunkce planeta–planeta; filtrujte podle viditelnosti (Měsíc nad horizontem, Slunce pod −6°), prahu a magnitudy hvězd. „Ukázat na obloze“ přejde na daný okamžik, vybere Měsíc a sleduje ho; „Export .ics“ stáhne události. Parallaxa Měsíce se aplikuje pro vaše stanoviště, takže výsledky se liší město od města.
5b. **Dráha a přehrání noci (novinka ve verzi 2.0).** Vedle časové lišty „Dráha“ vykreslí trajektorii vybraného Slunce, Měsíce nebo planety mezi hvězdami (±6 h … ±180 dní, s časem/datem na obou koncích a uprostřed); „Noc“ skočí na západ Slunce a automaticky přehrává až do východu.
6. **Zatmění 2027.** Na prvním místě jsou bezpečnostní upozornění; pak místní podmínky (C1, maximum, C4, magnituda, zákryt plochy, výška Slunce a v pásmu totality také C2/C3 s dobou trvání totality), odpočet, simulace měsíčního kotouče přes Slunce, diagram pásma a tabulka zákrytu plochy vypočtená pro města v Rumunsku.
6. **Obloha slovy.** Textový popis oblohy a tabulka s objekty seřazenými podle výšky, každý s „Ukázat na obloze“.
7. **Místa a data.** Uložená místa, záloha `.fff.json`, import, „Smazat vše“.
8. **Červený noční režim** (volba motivu): všechny barvy, včetně těch na plátně, zčervenají. K dispozici je také světlý a tmavý motiv (ve výchozím stavu podle systému).
9a. **Režim senzorů (2.1.0, 📱 vpravo nahoře na obloze).** Na telefonu nebo tabletu obloha sleduje, kam zařízení namíříte: směr zadní strany zařízení se počítá z orientačních senzorů (kompas a gyroskop, W3C `deviceorientation`), pohled se přepne z „celé oblohy“ na okno a po vypnutí režimu se obnoví. Nepoužívá **žádnou kameru ani síť**; na iOS prohlížeč po stisku tlačítka požádá o oprávnění k senzorům pohybu. Pokud zařízení neposílá žádnou orientaci (např. stolní počítač), režim se po 2,5 s sám vypne. Omezení: kompas udává magnetický sever (bez korekce deklinace), přesnost je několik stupňů a závisí na kalibraci; pokud zařízení nemá absolutní kompas, je sever jen přibližný (upozorní na to zpráva). **Není** to překrytí rozšířené reality na obraze z kamery (viz „Neimplementováno“ v `CHANGELOG.md`).
9b. **Rychlý červený noční režim (2.1.0, 🔴).** Tlačítko vedle ⌂ zapíná a vypíná červený motiv (obnoví předchozí motiv); samotný červený motiv už existoval ve volbě motivu.
9c. **Korekce severu a režim kamery (2.2.0).** V režimu senzorů se pod oblohou objeví panel: posuvník −180°…+180° koriguje nepřesný kompas nebo magnetickou deklinaci (automaticky se nekoriguje) a „Zarovnat na Slunce/Měsíc“ nastaví korekci podle tělesa nad horizontem (namiřte na něj zadní stranu telefonu; nikdy se nedívejte přímo do Slunce). „📷 Kamera (AR)“ zobrazí zadní kameru pod průhledným plátnem oblohy (kamera se spustí až po kliknutí, nic se nenahrává ani neodesílá; zorné pole se nastavuje ručně, 20°–100°, takže shoda s oblohou je přibližná). Ukončení AR nebo režimu senzorů ukončí stopy kamery.
9c. **Viz také: Eclipsa-2027.** Záložka zatmění odkazuje na [Eclipsa-2027](https://chiuta.github.io/Eclipsa-2027/), další aplikaci o stejném zatmění (mapa pásma totality). Obě aplikace jsou různé a nejsou sloučeny; Eclipsa-2027 odkazuje zpět.
9. **Tisk a export.** „Tisk“ používá mapu jako vektorové SVG; lze stáhnout SVG a PNG (s volbou invertovaných barev pro papír).
10. **Klávesnice.** Plátno je plně ovladatelné: šipky (posun pohledu), `+`/`−`, `Home`, `Space` (animace), `N` (nyní), `,` a `.` (krok), `F` (celá obloha), `G` (síť), `C` (souhvězdí), `0`–`8` (Slunce, Měsíc, planety), `Enter`, `Esc`, a záložky se přepínají šipkami.

## Co NEdělá, a omezení

- **Není to navigační přístroj** a není vhodná pro přesnou astrofotografii ani pro časovaná pozorování zákrytů: časy v předpovědi jsou orientační, na okraji pásma viditelnosti závisí výsledek na několika kilometrech a na profilu měsíčního okraje (takové události jsou označeny „blízko hranice“) a výšky jsou geometrické, bez refrakce.
- **Přesnost** je taková, jak je uvedena v `fff-kit/docs/ephem.md`: zdánlivé polohy Slunce a planet ≤ 3″ (Neptun ≤ 5″), Měsíc ≤ 1,5″, východ/západ Slunce ≤ 6 s a Měsíce ≤ 25 s vzhledem k referenčnímu modelu, fáze Měsíce ≤ 30 s, v letech 1900–2100. Budoucí ΔT je nejisté (sekundy do roku 2035, minuty směrem k roku 2100). Denní aberace, hvězdná paralaxa a místní terén nejsou modelovány.
- **Hvězdy:** pouze ty s magnitudou ≤ 5,0 (1627, z Hipparcosu); **nejsou zde objekty NGC/Messier**, komety, planetky ani družice. Vlastní jména jsou jména IAU (156 hvězd ≤ 3,0).
- **Mléčná dráha je stylizovaná** (model z galaktické matice, ne fotografie) a slouží jen k orientaci. Barva soumrakové oblohy, jas a mezní magnituda v závislosti na Slunci jsou vizuální aproximace, ne fotometrický model. Barva hvězd vychází z indexu B−V (aproximace).
- **Souřadnice měst** jsou zaokrouhlené (≈ 0,01°); souřadnice jsem nevymýšlel: seznam obsahuje jen známá města. Pro přesnost zadejte vlastní souřadnice. Časové pásmo pochází z databáze prohlížeče (`Intl`), takže pásma s novými pravidly mohou být ve starých prohlížečích zastaralá.
- **Refrakce** (Sæmundsson, 1010 hPa, 10 °C) je volitelná a u horizontu přibližná.
- **Události:** konjunkce Měsíc–planeta jsou geocentrické (parallaxa Měsíce může pro pozorovatele posunout přiblížení až o ~1°); zatmění, kromě toho z roku 2027, jsou pouze **označena**, když je novoluní/úplněk blízko uzlu (|β| < 1,58°), bez typu a viditelnosti; zatmění Měsíce nejsou podrobně počítána. Zatmění 2027 je jediné počítané s místními podmínkami.
- **Zatmění 2027:** hodnoty počítá Bolta, **nejsou oficiální**; nespoléhejte na ně při sundávání filtru. Pro Rumunsko je deklarovaná mez chyby v `docs/ephem.md`: kontakty a maximum ≈ ±3 s vzhledem k nezávislému referenčnímu výpočtu; zákryt plochy ≤ 0,05 procentního bodu (max. 0,01 vzhledem k referenci) plus nejistota ΔT (≈ ±1 s ⇒ ±0,01 p. b.). Diagram pásma nemá podkladovou mapu (jen souřadnicovou síť a orientační lokality); hranice částečné zóny nejsou počítány. Simulace kotoučů je ilustrativní (koróna je stylizovaná).
- **Bezpečnost:** nedívejte se na Slunce bez filtrů certifikovaných podle ISO 12312-2; v Rumunsku je zatmění jen částečné, takže filtr je třeba po celou dobu.
- Časový interval je omezen na 1900–2100; prohledávání událostí nejvýše na ~20 let najednou.
- Překlady jsou automatické (viz níže).

## Soukromí

Běží lokálně a nic neodesílá. CSP blokuje jakékoli síťové spojení (`connect-src 'none'`). Poloha GPS se vyžaduje **pouze** po stisku tlačítka „Použít mou polohu (GPS)“ (s předchozím vysvětlením), použije se jednou a není přenášena. Lokálně (localStorage, klíče `fff.bolta.*`) se uchovává jen jazyk, motiv, volby zobrazení, poslední místo a uložená místa. „Smazat vše“ odstraní všechno.

## Formáty

- **Vstup:** záloha `.fff.json` (`{"format":"fff-bundle","schema":1,"app":"Bolta",…}`) s uloženými místy; desetinné souřadnice nebo stupně–minuty–vteřiny (`44°25′36″ N`, `12.5 W`).
- **Výstup:** `.ics` (RFC 5545: CRLF, řádky zalomené po 75 bajtech UTF-8, escapování, jedinečné UID), SVG, PNG, `.fff.json`, tisk.

## Technické

Jediný soubor `index.html` (≈ 575 KiB), bez externích knihoven či externích písem. Astronomické moduly `ephem.js` a `ephem-stars.js` z `fff-kit` jsou **zkopírovány inline, beze změn**, aby aplikace zůstala soběstačná; kit se nevkládá a nemění.

- **Kreslení:** 2D canvas. Stereografická projekce (k = 2/(1+Z)) nebo azimutální ekvidistantní (k = θ/sin θ) na ortonormální bázi pohledu; v režimu „celé oblohy“ je pohled na zenitu (188,8° stereografická / 195,6° ekvidistantní). Horizont je vzorkovaný polygon hlavní kružnice alt = 0 a země se vyplňuje pravidlem sudý–lichý.
- **Hvězdy:** polohy pocházejí z `starPosition` knihovny (vlastní pohyb, precese, nutace, aberace). Pro rychlost se při každém snímku vypočte rotační matice ze 3 základních volání a vektor aberace prvního řádu; rozdíl od přímého volání pro každou hvězdu je ≤ 0,16″ u 4660 hvězd v níže uvedených testech.
- **Obloha:** pozadí den/soumrak/noc je obraz o nízkém rozlišení jako funkce výšky Slunce; mezní magnituda ve dne klesá; Mléčná dráha je model v galaktických souřadnicích.
- **Fáze Měsíce:** terminátor je elipsa; orientace je směr ke Slunci po hlavní kružnici na obrazovce.
- **Události:** Měsíc vzorkován každé 4 h, planety denně s Catmull–Romovou interpolací, zpřesnění ternárním hledáním/bisekcí; běh v asynchronních dávkách. Roční období bisekcí podle délky Slunce.
- **Zatmění:** místní podmínky z `E.eclipse.local` (Besselovy prvky počítané přímo z efemerid); simulace používá plochu průniku dvou kruhů s topocentrickým poloměrem Měsíce (k = 0,2725076).
- **CSP:** `default-src 'none'; script-src` s hashi sha256 (přepočtenými pomocí `fff-kit/lib/csp.mjs`, 6 inline skriptů); `style-src 'unsafe-inline'` (styl je inline v souboru); `img-src data: blob:` (exportované PNG, ikona); `worker-src blob:` a `media-src data: blob:` zůstávají ze sdílené šablony, nepoužity; `connect-src 'none'`. Žádný `eval`, žádné inline handlery. Žádné uvolnění oproti šabloně.
- **Testy** (`tests/test.mjs`, Playwright, síť blokována, CSP aplikována) porovnávají zobrazené polohy s referenční knihovnou v 20 okamžicích/místech, kontrolují projekci (hvězda v zenitu uprostřed, projekce/inverze), fáze Měsíce 2026–2027 proti nezávislé implementaci Meeuse (kap. 49) a proti publikovaným datům, známé opozice/elongace/roční období, platnost `.ics` (vlastní validátor a `icalendar` pro Python), zatmění 2027 (maximum 10:07:50 TD, Luxor totalita 380 s, Bukurešť 51,2 %), axe-core (0 porušení ve 3 motivech × 6 záložkách), klávesnici, mobil 360 px, export/import a výkon vykreslování.

**Naměřený výkon** (headless Chromium, softwarové vykreslování, počítač sdílený s jinými procesy, takže údaje jsou orientační): 1627 hvězd s čarami, jmény a Mléčnou dráhou, canvas 864×548: medián celého snímku (výpočet + kreslení) ≈ 3,3 ms (≈ 300 snímků/s teoreticky), průměr ≈ 15 ms kvůli ojedinělým přerušením zatíženého stroje; ve smyčce `requestAnimationFrame` s animací bylo pod zátěží naměřeno ≈ 48 snímků/s. Cíle 60 snímků/s se dosahuje na mediánu, na zatíženém zařízení není zaručen.

## Třetí strany

Vložený astronomický kód pochází z `fff-kit` (zdroje a licence v `fff-kit/THIRD-PARTY.md`):

- **VSOP87D** (Bretagnon & Francou 1988; CDS VI/81), získáno přes `astronomia` (Sonia Keys, commenthol) — volná vědecká data; balení pod MIT.
- **ELP/MPP02** (Chapront & Francou 2002) a tabulky **Meeus** (*Astronomical Algorithms*, 2. vyd.: Měsíc, nutace, Pluto) — číselné koeficienty s citací; přepis z `astronomia` (MIT).
- **ΔT:** polynomy Espenak–Meeus (NASA TP-2006-214141, veřejné) a tabulka IERS 1973–2027 (veřejná data).
- **Katalog hvězd:** Hipparcos, nová redukce (van Leeuwen 2007; ESA — veřejná data), přes `hipparcos-catalog` (MIT); V, B−V, označení, obrazce souhvězdí z **d3-celestial** (Olaf Frohn, BSD-3-Clause), odvozeno z XHIP a seznamu IAU WGSN.
- Rumunské názvy souhvězdí jsou zvykové/navržené, **ne oficiální nomenklatura**.

Texty licencí, požadované pro redistribuci:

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

Hipparcos (ESA) je distribuován jako veřejná data; JPL DE421/DE423 sloužily jen k ověření knihovny (v `fff-kit`), nejsou zahrnuty.

## Překlady

Rozhraní má 8 jazyků: rumunština (výchozí) a angličtina, psané autorem; francouzština, italština, španělština, portugalština, maďarština a němčina jsou automatické překlady, neověřené rodilými mluvčími. Názvy souhvězdí jsou uvedeny rumunsky a anglicky.

## Licence

MIT — viz soubor `LICENSE` v kořeni repozitáře. Součásti třetích stran zůstávají pod svými vlastními licencemi, uvedenými výše.

## Historie

- **2.2.0 — 2026-10-27** (předchozí: v2.1.0): korekce severu (posuvník, zarovnání na Slunce/Měsíc) a režim kamery (AR). Viz `CHANGELOG.md`.
- **2.1.0 — 2026-10-27** (předchozí: v1.1.2): režim senzorů (📱), rychlý červený noční režim (🔴), odkaz na Eclipsa-2027. Viz `CHANGELOG.md`.
- **1.1.2 — 2026-10-19:** tlačítko „← zpět na <source>“ pro `from=terra|orarium|vatra|fieldobserver|nota-zero` (8 jazyků; ostatní hodnoty se ignorují). Parametr `from` se neukládá.
- **1.1.1 — 2026-10-18:** místo z odkazu platí jen pro relaci, `#t&ll` bez záložky, skutečná validace data.
- **1.1.0 — 2026-10-18:** hluboký odkaz `#sky&t=&ll=`.
- **1.0.0 — 2026-10-14:** první verze.

## Hluboké odkazy

`#sky&t=2087-05-17T02:35:00Z&ll=59.9139,10.7522` otevře oblohu v uvedeném okamžiku (UTC, 1900–2100) a místě; neplatné parametry (včetně neexistujících dat, jako je 2026-02-31) se ignorují, se zprávou. Místo z odkazu platí jen pro aktuální relaci: neukládá se a nenahrazuje vaše místo (použije se časové pásmo zařízení). Odkaz funguje i bez názvu záložky (`#t=…&ll=…`). `#<tab>` (sky, events atd.) zůstává platné.
- **2.0.0 — 2026-10-26:** „Obloha v čase“: záložka Předpověď (konjunkce Měsíc–planeta/hvězda, zákryty se zmizením a opětovným objevením, konjunkce planeta–planeta, pro zvolené místo, s parallaxou Měsíce), dráha mezi hvězdami pro vybraný objekt a tlačítko „Noc“ (západ Slunce → východ, přehráváno automaticky).
