# Bolta — oflayn planetarium

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versiya:** 2.5.3 · **Soñki yañalanuv:** 2026-11-22

**Vaziyet:** sabit (sensor rejimi yañı ve mutlaq pusulası olmağan cihazlarda tecribe halindedir) · **Oflayn:** tam (Eclipsa-2027 ögesine baylanış internet talap eter, yalıñız oña basqanıñızda)

Arayüz tilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Bolta Yer yüzündeki er yer ve 1900–2100 yıllar arasındaki er an içün köknî köstere: Küneşni, Ayını (fazası doğru çizilgen), sayyarelerni, 5,0 yıldız büyüklikke kadar 1627 yıldıznı, yıldız topluluqlarını (romen ve ingliz adları ile), ekliptikanı, ekvatorını, torlarnı ve üslüplengen Samanyolunı. Küneş doğuvını, meridiandan keçüvni ve batuvını esaplay, yaqın ağadiselerni (Ay fazaları, qavuşmalar, qarşılaşmalar, uzaqlaşmalar, mevsimler, tutulmalar) `.ics` ihracı ile sıralay bile ve 2027 senesi 2 avgustta olacaq tam Küneş tutulması içün ayrı bir saifege saip: yerli şartlar, keri sayım, disklerniñ simulâsiyası ve tam tutulma kuşağınıñ diagramı. Er şey brauzerde, tarmaqsız çalışa.

![screenshot](screenshot.en.png)

Ekran körünişi Bükreş içün, 2026 senesi 14 oktâbr, 20:30 (UTC+3), Saturn saylanğan alda ilâcnıñ aqiqiy vaziyetini köstere; bütün qıymetler yerinde esaplana, hiç bir şey simulâsiya etilmey.

**Canlı:** https://chiuta.github.io/apps/Bolta/

## Nasıl qullanılır

1. **Kök.** Yerni saylañız (282 şeerden ibaret ic liste, yazğan koordinatlar — `44°25′36″ N` şeklinde de —, yaki GPS tuşı) ve anı (tarih/saat qutusı, "Şimdi", ileri/keri adımlar, ×1'den ×100000'ge qadar animasiya, istese tersine). Saat quşağı `Intl`'den alına; elinen kirsetilgen koordinatlar içün onı deñiştirmek mümkün.
2. **Körünüş.** "Bütün kök" bütün yarımküreni köstere (zenit ortada, şimal yuqarıda, şarq solda, aşağıdan körülgen kök haritası kibi); aksi alda deñişken körüv sayasında bir penceré körersiñiz. Stereografik yaki azimutal eşit aralıqlı proyeksiya. Sıçan tekeri yaki barmaqlarnı yaqınlaştıruv körünüşni büyüte, sürüv ise onı yürsete. "Köstermek" bölümi dünya taraflarını, ufuqnı, yıldız ve yıldız topluluq adlarını, çizgilerni, Samanyolunı, ekliptikanı, ekvatorını, alt-azimut ve ekvatorial torlarnı, Neptun/Plutonnı, atmosferanı (künlik kök ve alacaqaranğılıq), refraksiyanı ve sınır büyüklikni açıp-qapata.
3. **Cisimler.** Cisimge basıñız/tıqıñız yaki adı ile qıdırıñız (yıldız topluluqlarınıñ romen adları da dahil): zahiriy toğru yükseliş ve deklinasiya, yükseklik, azimut, büyüklik, uzaqlıq, uzaqlaşma, faza, doğuv/keçüv/batuv köstergen panel açıla; "Mağa köster" körünüşni ortalay, "İzle" onı ortada tuta.
4. **Ağadiseler.** Aralıqnı ve kategoriyalarnı saylaysıñız; Bolta fonda (saifeni toqtatmadan) esaplay, cedvelni yerniñ yerli vaqtında köstere, "Anğa atla" kökni şu anğa alıp bara, "`.ics` ihracı" RFC 5545 taqvimini indire.
5. **Yerli tahmin (2.0'da yañı).** Kök sekmesindeki yer içün Bolta saylanğan müddette (30 künden 2 yılğa qadar) Ayınıñ sayyarelerle ve yarıq zodiak yıldızlarınen qavuşmalarını, **örtülmelerni** (Ay sayyareni yaki yıldıznı örte: yoq olğan ve peyda olğan vaqıtlar, ilgili uç, Ayınıñ yüksekligi ve kök şartı) ve sayyare–sayyare qavuşmalarını qıdıra; körünürlik boyunca (Ay ufuq üstünde, Küneş −6°'den aşağıda), eşik ve yıldız büyüklik boyunca süzüñiz. “Kökte köster” anğa atlay, Ayını saylay ve onı izley; “`.ics` ihracı” ağadiselerni indire. Ayınıñ paralaksı yeriñiz içün qullanıla, onıñ içün netice şeerden şeerge fark eter.
5b. **Yol ve oynatılğan gece (2.0'da yañı).** Vaqıt çubuğınıñ yanında “Yol” saylanğan Küneşniñ, Ayınıñ yaki sayyareniñ yıldızlar arasındaki izini çiza (±6 saat … ±180 kün, eki uçta ve ortada saat/tarih ile); “Gece” batuvğa atlay ve doğuvğa qadar avtomatik oynata.
6. **2027 tutulması.** Dañaq ögünden eminlik ihtarları keler; sora yerli şartlar (C1, azamiy, C4, büyüklik, örtülme, Küneşniñ yüksekligi ve tam tutulma kuşağında C2/C3 ile tam tutulma müddeti), keri sayım, Ay diskiniñ Küneş üstündeki simulâsiyası, kuşaq diagramı ve Romaniya şeerleri içün esaplanğan örtülme cedveli.
6. **Sözlerinen kök.** Kökniñ metin ile tasviri ve cisimlerniñ yükseklik boyunca tizilgen cedveli, er biri “Kökte köster” ile.
7. **Yerler ve malümat.** Saqlanğan yerler, `.fff.json` yedek nüsha, ithal, "Er şeyni sil".
8. **Qızıl gece rejimi** (tema saylavı): bütün renkler, canvas'taki renkler de dahil, qızıl olalar. Açıq tema ve qara tema da bar (kenden sistemağa köre).
9a. **Sensor rejimi (2.1.0, kökniñ sağ yuqarı burçındaki 📱).** Telefonda yaki planşette kök cihazını yöneltken yerni ize: cihaznıñ arqa yüzüniñ yönelişi yönelim sensorlarından (pusula ve cayroskop, W3C `deviceorientation`) esaplana, körünüş "bütün kök"ten pencerege deñişe ve rejim ögüsilgende tiklene. **Kamera ve tarmaq qullanılmay**; iOS'ta tuşqa basqanıñızda brauzer areket sensoru ruhsatını soray. Cihaz yönelim yibermese (meselâ, masaüstü), rejim 2,5 san. soñra öz-özüne ögüse. Çeklemeler: pusula magnit şimalını bere (deklinasiya tüzetilmey), toğrulıq bir qaç dereceden ibaret ve kalibrovkağa bağlı; cihazda mutlaq pusula olmasa, şimal yalıñız yaqınlaştırılğan (bir ileti bunı ayta). Bu kamera körünişi üstünde **arttırılğan aqiqiylik (AR) qaplaması degil** (`CHANGELOG.md`'deki "Not implemented" ögesine bakıñız).
9b. **Tez qızıl gece rejimi (2.1.0, 🔴).** ⌂'nıñ yanındaki tuş qızıl temanı açıp-qapata (evelki temanı tikley); qızıl temanıñ özü tema saylavında evelden bar edi.
9c. **Şimal tüzetmesi ve kamera rejimi (2.2.0).** Sensor rejiminde kök astında bir panel peyda ola: sürgüç −180°…+180° yañlış pusulanı yaki magnit deklinasiyasını tüzete (özbaşına tüzetilmey), “Küneşke/Ayğa tüzet” ufuq üstündeki cisimden tüzetmeni qoya (telefonnıñ arqasını oña yöneltiñiz; Küneşke hiç bir vaqıt toğrudan baqmañız). “📷 Kamera (AR)” şeffaf kök canvas'ı astında arqa kamerasını köstere (kamera yalıñız basılğanda başlana, hiç bir şey yazılmay ve yibermey; körüv sayası elinen, 20°–100° aralığında ayarlana, onıñ içün kökke uyğunlıq yaqınlaştırılğan). AR yaki sensor rejimini toqtatuv kamera treklerini bitire.
9c. **Ayrıca bakıñız: Eclipsa-2027.** Tutulma sekmesi [Eclipsa-2027](https://chiuta.github.io/Eclipsa-2027/)'ge baylana — şu tutulma aqqında başqa bir ilâc (tam tutulma kuşağınıñ haritası). Eki ilâc başqa-başqa olıp birleştirilmey; Eclipsa-2027 keri baylana.
9. **Basma ve ihraç.** "Basma" haritanı vektor SVG olaraq qullana; SVG ve PNG indirilebile (qağıt içün tersine renkler seçimi ile).
10. **Klaviatura.** Canvas tamamen idare etile: oq tuşları (körünüşni yürsetüv), `+`/`−`, `Home`, `Space` (animasiya), `N` (şimdi), `,` ve `.` (adım), `F` (bütün kök), `G` (tor), `C` (yıldız topluluqları), `0`–`8` (Küneş, Ay, sayyareler), `Enter`, `Esc`; sekmeler oq tuşları ile deñiştirile.

## Ne yapmay ve çeklemeler

- **Bu bir navigasiya aleti degil** ve astrofotografiya toğrulığı yaki vaqıtlı örtülme közetüvleri içün yaramay: Tahmin vaqıtları taqribiydir, körünürlik şeridiniñ qıyısında netice bir qaç kilometrge ve Ay limbı profiline bağlı (bela ağadiseler “çeke yaqın” dep işaretlene) ve yükseklikler geometrik, refraksiyasız.
- **Toğrulıq** `fff-kit/docs/ephem.md` faylında bildirilgeni kibi: Küneş ve sayyarelerniñ zahiriy yerleri ≤ 3″ (Neptun ≤ 5″), Ay ≤ 1,5″, Küneşniñ doğuv/batuvı ≤ 6 san. ve Ayınıñ ≤ 25 san. mırac model ögünden, Ay fazaları ≤ 30 san., 1900–2100 yıllarında. İlerideki ΔT şübeli (2035'ke qadar saniyeler, 2100'ge doğru daqiqalar). Künlik aberrasiya, yıldız paralaksı ve yerli rel'ef modellenmey.
- **Yıldızlar:** yalıñız büyüklik ≤ 5,0 olğanları (1627, Hipparcos'tan); **NGC/Messier cisimleri, kometalar, asteroidler yaki ürtilgen yoq**. Hususiy adlar IAU adlarıdır (156 yıldız ≤ 3,0).
- **Samanyolu üslüplengen** (galaktik matritsadan model, fotoğraf degil) ve yalıñız yön tapmaq içün hızmet ete. Alacaqaranğılıq kökniñ rengi, parlaqlıq ve Küneşke bağlı sınır büyüklik körüv yaqınlaştırmalarıdır, fotometrik model degil. Yıldızlarnıñ rengi B−V endeksinden keler (yaqınlaştırma).
- **Şeer koordinatları** yuvarlaqlanğan (≈ 0,01°); koordinatlar oydurmadım: listede yalıñız meşur şeerler bar. Toğrulıq içün öz koordinatlarıñıznı kirsetiñiz. Saat quşağı brauzerniñ malümat bazasından (`Intl`) keler, onıñ içün yañı qaideli quşaqlar eski brauzerlerde eskirgen ola bilir.
- **Refraksiya** (Sæmundsson, 1010 hPa, 10 °C) ihtiyariy ve ufuq yanında taqribiy.
- **Ağadiseler:** Ay–sayyare qavuşmaları geosentrikdir (Ayınıñ paralaksı közetüvci içün yaqınlaşuvnı ~1°'ge qadar sürüştire bile); 2027'dekinden ğayrı tutulmalar yalıñız yañı/tolu Ay düğüm yanında olğanda (|β| < 1,58°) **işaretlene**, türü ve körünürligi olmadan; Ay tutulmaları tafsilâtlı esaplanmay. 2027 tutulması yerli şartlar ile esaplanğan yalğız tutulmadır.
- **2027 tutulması:** qıymetler Bolta tarafından esaplanğan, **resmiy degil**; süzgüçni çıqarmaq içün olarğa tayanmañız. Romaniya içün `docs/ephem.md`'de bildirilgen hata aralığı: temaslar ve azamiy ≈ ±3 san. serbest mırac esabına köre; örtülme ≤ 0,05 yüzde puanı (mıracqa köre azamiy 0,01) ve ΔT şübesi (≈ ±1 san. ⇒ ±0,01 y.p.). Kuşaq diagramında esas harita yoq (yalıñız koordinat tori ve işaret yerleşmeler); qısmen zonanıñ sınırları esaplanmay. Disklerniñ simulâsiyası tasvirdir (korona üslüplengen).
- **Emniyet:** ISO 12312-2 şahadetli süzgüçlersiz Küneşke baqmañız; Romaniyada tutulma yalıñız qısmendir, onıñ içün süzgüç er vaqıt kerek.
- Vaqıt aralığı 1900–2100 ile çeklengen; ağadise taramı bir sefere eñ çoq ~20 yılğa qadar.
- Tercimeler avtomatiktir (aşağıya bakıñız).

## Mahremiyet

Yerinde çalışa ve hiç bir şey yibermey. CSP er türlü tarmaq baylanışını toqtata (`connect-src 'none'`). GPS yeri **yalıñız** "Yerimni qullan (GPS)" tuşına basqanıñızda sorala (evelinden añlatma ile), bir kere qullanıla ve yibermeyilmey. Yerinde (localStorage, `fff.bolta.*` açarları) yalıñız til, tema, köstermek saylavları, soñki yer ve saqlanğan yerler saqlana. "Er şeyni sil" er şeyni çıqara.

## Formatlar

- **Kirdi:** saqlanğan yerlerinen `.fff.json` yedek nüsha (`{"format":"fff-bundle","schema":1,"app":"Bolta",…}`); onluq koordinatlar yaki derece–daqiqa–saniye (`44°25′36″ N`, `12.5 W`).
- **Çıqtı:** `.ics` (RFC 5545: CRLF, 75 UTF-8 baytta bükülgen satırlar, qaçış, biriktirilmegen UID'ler), SVG, PNG, `.fff.json`, basma.

## Texnik

Bir `index.html` fayl (≈ 575 KiB), tış kitaphane ve tış şriftsiz. `fff-kit`'ten astronomik `ephem.js` ve `ephem-stars.js` modulleri **deñiştirilmeden, içine köçirilgen**, şöyle ki ilâc öz-özüne kâfi qala; kit ekilmey ve deñiştirilmey.

- **Çizim:** 2D canvas. Stereografik proyeksiya (k = 2/(1+Z)) yaki azimutal eşit aralıqlı (k = θ/sin θ) ortonormal körüv bazisinde; "bütün kök" rejiminde körüv zenitte (188,8° stereografik / 195,6° eşit aralıqlı). Ufuq alt = 0 büyük daire nümüneli çokköşeligidir ve zemin çift–tek qaidesi ile toldurıla.
- **Yıldızlar:** yerler kitaphaneniñ `starPosition`'ından keler (şahsiy areket, presessiya, nutasiya, aberrasiya). Tezlik içün er kadrda 3 esas çağırıvdan bir aylanış matritsası ve birinci tertipli aberrasiya vektori esaplana; er yıldız içün toğrudan çağırıvdan fark aşağıdaki sınavlarda 4660 yıldız boyunca ≤ 0,16″.
- **Kök:** künlik/alacaqaranğılıq/gece fonu Küneşniñ yüksekligine bağlı aşağı çezimlikli resimdir; sınır büyüklik künü aşağı tüşe; Samanyolu galaktik koordinatlardaki modeldir.
- **Ay fazası:** terminator ellipstir; yöneliş ekrandaki büyük daire boyunca Küneşke doğru yöneliştir.
- **Ağadiseler:** Ay er 4 saatte, sayyareler künde Catmull–Rom interpolasiyası ile nümüne alına, uçlu qıdıruv/ikige bölüv ile aniqlana; asinxron parçalarda icra. Mevsimler Küneşniñ uzunlığı boyunca ikige bölüv ile.
- **Tutulma:** yerli şartlar `E.eclipse.local`'dan (efemeridlerden toğrudan esaplanğan Bessel elementleri); simulâsiya eki daireniñ üst-üste tüşüv saasını Ayınıñ topotsentrik yarıçapı ile (k = 0,2725076) qullana.
- **CSP:** `default-src 'none'; script-src` sha256 hash'ları ile (`fff-kit/lib/csp.mjs` ile qaytadan esaplanğan, 6 içki skript); `style-src 'unsafe-inline'` (üslüp fayl içinde); `img-src data: blob:` (ihraç etilgen PNG, ikonka); `worker-src blob:` ve `media-src data: blob:` umumiy şablonından qalğan, qullanılmay; `connect-src 'none'`. `eval` yoq, içki işleyiciler yoq. Şablonğa köre hiç bir yumuşatma yoq.
- **Sınavlar** (`tests/test.mjs`, Playwright, tarmaq bloklanğan, CSP qullanılğan) köstergen yerlerni 20 an/yerde mırac kitaphane ile taqqoslay, proyeksiyanı (zenittäki yıldız ortada, proyeksiya/tersi), 2026–2027 Ay fazalarını Meeus'nıñ (49-nci bap) serbest tatbiqi ve neşir etilgen malümat ile, belli qarşılaşmalarnı/uzaqlaşmalarnı/mevsimlerni, `.ics`'niñ yaramlılığını (öz tasdıqlayıcı ve Python'nıñ `icalendar`'ı), 2027 tutulmasını (azamiy 10:07:50 TD, Luksor tam 380 san., Bükreş 51,2%), axe-core'nı (3 tema × 6 sekmede 0 bozuv), klaviaturanı, mobil 360 px, ihraç/ithalni ve çizim tezligini tekşere.

**Ölçülgen tezlik** (headless Chromium, yazılım çizimi, başqa areketlerle paylaşılğan kompüter, onıñ içün sanlar yaqınlaştırılğan): 1627 yıldız çizgiler, adlar ve Samanyolu ile, canvas 864×548: tam kadrnıñ (esaplav + çizim) medianı ≈ 3,3 ms (nazariy ≈ 300 kadr/san.), ortası ≈ 15 ms yüklengen maşinanıñ areketsiz toqtavları sebebinden; animasiya ile `requestAnimationFrame` aylanışında yük astında ≈ 48 kadr/san. ölçüldi. 60 kadr/san. maqsadına median boyunca irişile, yüklengen cihazda kafilet berilmey.

## Üçünci taraflar

Ornatılğan astronomik kod `fff-kit`'ten keler (menbalar ve lisenziyalar `fff-kit/THIRD-PARTY.md`'de):

- **VSOP87D** (Bretagnon & Francou 1988; CDS VI/81), `astronomia` (Sonia Keys, commenthol) vastasınen çıqarılğan — serbest ilmiy malümat; MIT qaplaması.
- **ELP/MPP02** (Chapront & Francou 2002) ve **Meeus** cedvelleri (*Astronomical Algorithms*, 2-nci neşir: Ay, nutasiya, Pluton) — keltirmeli sanlı koefitsientler; `astronomia`'dan (MIT) köçirme.
- **ΔT:** Espenak–Meeus polinomları (NASA TP-2006-214141, ictimaiy) ve IERS cedveli 1973–2027 (ictimaiy malümat).
- **Yıldız katalogı:** Hipparcos, yañı reduksiya (van Leeuwen 2007; ESA — ictimaiy malümat), `hipparcos-catalog` (MIT) vastasınen; V, B−V, işaretlemeler, yıldız topluluq şekilleri **d3-celestial**'dan (Olaf Frohn, BSD-3-Clause), XHIP ve IAU WGSN listesinden türetilgen.
- Yıldız topluluqlarınıñ romen adları adetiy/teklif etilgendir, **resmiy nomenklatura degil**.

Qayta yayılması içün lâzim lisenziya metinleri:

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

Hipparcos (ESA) ictimaiy malümat olaraq tarqatıla; JPL DE421/DE423 yalıñız kitaphaneni tekşermek içün hızmet etti (`fff-kit`'te), olar içine kirsetilmegen.

## Tercimeler

Arayüzde 8 til bar: romen (kenden) ve ingliz, müellif tarafından yazılğan; fransuz, italyan, ispan, portugal, macar ve alman tilleri avtomatik tercimeler olıp, ana tilli şahıslar tarafından tekşerilmegen. Yıldız topluluq adları romen ve ingliz tillerinde berile.

## Lisenziya

MIT — deposıñ kökündeki `LICENSE` faylına bakıñız. Üçünci taraf komponentleri yuqarıda saralanğan öz lisenziyaları altında qala.

## Tarih

- **2.2.0 — 2026-10-27** (evelki: v2.1.0): şimal tüzetmesi (sürgüç, Küneşke/Ayğa tüzet) ve kamera (AR) rejimi. `CHANGELOG.md`'ge bakıñız.
- **2.1.0 — 2026-10-27** (evelki: v1.1.2): sensor rejimi (📱), tez qızıl gece rejimi (🔴), Eclipsa-2027 ögesine baylanış. `CHANGELOG.md`'ge bakıñız.
- **1.1.2 — 2026-10-19:** `from=terra|orarium|vatra|fieldobserver|nota-zero` içün "← <menba>'ğa keri" tuşı (8 tilde; başqa qıymetler ihmal etile). `from` parametri saqlanmay.
- **1.1.1 — 2026-10-18:** baylanıştaki yer yalıñız seans içün, sekmesiz `#t&ll`, aqiqiy tarih tasdıqlavı.
- **1.1.0 — 2026-10-18:** deep link `#sky&t=&ll=`.
- **1.0.0 — 2026-10-14:** ilk versiya.

## Deep link'ler

`#sky&t=2087-05-17T02:35:00Z&ll=59.9139,10.7522` közetilgen anda (UTC, 1900–2100) ve yerde kökni aça; yañlış parametrler (2026-02-31 kibi mevcut olmağan tarihler de dahil) bir ileti ile ihmal etile. Baylanıştaki yer yalıñız cari seans içün yaramlıdır: saqlanmay ve yeriñizni deñiştirmey (cihaznıñ saat quşağı qullanıla). Baylanış sekme adısız da çalışa (`#t=…&ll=…`). `#<tab>` (sky, events ve ilâ.) yaramlı qala.
- **2.0.0 — 2026-10-26:** “Zaman içinde kök”: Tahmin sekmesi (Ay–sayyare/yıldız qavuşmaları, yoq olıp peyda olğan örtülmeler, sayyare–sayyare qavuşmaları, saylanğan yer içün, Ayınıñ paralaksı ile), saylanğan cisim içün yıldızlar arasında yol ve “Gece” tuşı (batuv → doğuv avtomatik oynatıla).
