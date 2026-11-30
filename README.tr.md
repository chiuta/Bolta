# Bolta — çevrimdışı planetaryum

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.5.3 · **Son güncelleme:** 2026-11-22

**Durum:** kararlı (sensör modu yenidir ve mutlak pusulası olmayan cihazlarda deneyseldir) · **Çevrimdışı:** tam (Eclipsa-2027 bağlantısı yalnızca ona tıkladığınızda internet gerektirir)

Arayüz dilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Bolta, Dünya üzerindeki herhangi bir yer ve 1900 ile 2100 arasındaki herhangi bir an için gökyüzünü gösterir: Güneş, Ay (evresi doğru çizilmiş), gezegenler, 5,0 kadir değerine kadar 1627 yıldız, takımyıldızlar (Rumence ve İngilizce adlarıyla), ekliptik, ekvator, ızgaralar ve stilize bir Samanyolu. Gün doğumunu, meridyen geçişini ve gün batımını hesaplar, yakındaki olayları (Ay evreleri, kavuşumlar, karşıtlıklar, uzanımlar, mevsimler, tutulmalar) `.ics` dışa aktarımıyla listeleyebilir ve 2 Ağustos 2027 tarihli tam Güneş tutulması için yerel koşulları, geri sayımı, disklerin simülasyonunu ve tam tutulma kuşağının bir diyagramını içeren özel bir sayfaya sahiptir. Her şey tarayıcıda, ağ olmadan çalışır.

![ekran görüntüsü](screenshot.en.png)

Ekran görüntüsü, uygulamanın Bükreş için, 14 Ekim 2026, 20:30 (UTC+3) anındaki, Satürn seçiliyken gerçek durumunu gösterir; tüm değerler yerel olarak hesaplanır, hiçbir şey simüle edilmemiştir.

**Canlı:** https://chiuta.github.io/apps/Bolta/

## Nasıl kullanılır

1. **Gökyüzü.** Yeri seçin (282 şehirlik dahili bir liste, yazdığınız koordinatlar — `44°25′36″ N` biçiminde de —, ya da GPS düğmesi) ve anı seçin (tarih/saat alanı, "Şimdi", ileri/geri adımlar, ×1'den ×100000'e kadar animasyon, isteğe bağlı olarak tersine). Saat dilimi `Intl`'den gelir; elle girilen koordinatlar için değiştirebilirsiniz.
2. **Görünüm.** "Tüm gökyüzü" tüm yarımküreyi gösterir (zirve ortada, kuzey yukarıda, doğu solda, aşağıdan bakılan bir gökyüzü haritası gibi); aksi halde değişken görüş alanlı bir pencere görürsünüz. Stereografik veya azimutal eşit uzaklıklı izdüşüm. Fare tekerleği veya çimdikleme yakınlaştırır, sürükleme görünümü kaydırır. "Görüntü" bölümü yön noktalarını, ufku, yıldız ve takımyıldız adlarını, çizgileri, Samanyolu'nu, ekliptiği, ekvatoru, yükseklik-azimut ve ekvatoral ızgaraları, Neptün/Plüton'u, atmosferi (gündüz gökyüzü ve alacakaranlık), kırılmayı ve sınır kadir değerini açıp kapatır.
3. **Nesneler.** Bir nesneye tıklayın/dokunun ya da ada göre arayın (takımyıldızların Rumence adları dahil): görünen sağ açıklık ve dik açıklık, yükseklik, azimut, kadir, uzaklık, uzanım, evre, doğuş/geçiş/batış içeren bir panel; "Bana göster" görünümü ortalar, "Takip et" ortada tutar.
4. **Olaylar.** Aralığı ve kategorileri seçersiniz; Bolta arka planda hesaplar (sayfayı kilitlemeden), tabloyu yerin yerel saatiyle gösterir, "Ana atla" gökyüzünü o ana götürür, ".ics dışa aktar" bir RFC 5545 takvimi indirir.
5. **Yerel tahmin (2.0'da yeni).** Gökyüzü sekmesindeki yer için Bolta, seçilen aralıkta (30 günden 2 yıla) Ay'ın gezegenlerle ve parlak zodyak yıldızlarıyla kavuşumlarını, **örtülmeleri** (Ay bir gezegeni veya yıldızı örter: kaybolma ve yeniden belirme zamanları, ilgili kenar, Ay'ın yüksekliği ve gökyüzü durumu) ve gezegen–gezegen kavuşumlarını arar; görünürlüğe (Ay ufkun üstünde, Güneş −6°'nin altında), eşiğe ve yıldız kadrine göre süzün. "Gökyüzünde göster" ana atlar, Ay'ı seçer ve onu izler; ".ics dışa aktar" olayları indirir. Ay'ın paralaksı konumunuz için uygulanır, bu nedenle sonuçlar şehirden şehre farklılık gösterir.
5b. **Yol ve geceyi oynatma (2.0'da yeni).** Zaman çubuğunun yanında "Yol", seçilen Güneş, Ay veya gezegenin yıldızlar arasındaki izini çizer (±6 saat … ±180 gün, iki uçta ve ortada saat/tarihle); "Gece" gün batımına atlar ve gün doğumuna kadar otomatik oynatır.
6. **2027 tutulması.** Önce güvenlik uyarıları gelir; ardından yerel koşullar (C1, maksimum, C4, büyüklük, tutulma oranı, Güneş'in yüksekliği ve tam tutulma kuşağında tam tutulma süresiyle birlikte C2/C3), geri sayım, Ay diskinin Güneş üzerindeki simülasyonu, kuşak diyagramı ve Romanya şehirleri için hesaplanan tutulma oranı tablosu.
6. **Sözcüklerle gökyüzü.** Gökyüzünün metin tanımı ve nesnelerin yüksekliğe göre sıralandığı, her birinde "Gökyüzünde göster" bulunan bir tablo.
7. **Yerler ve veriler.** Kayıtlı yerler, `.fff.json` yedeği, içe aktarma, "Tümünü sil".
8. **Kırmızı gece modu** (tema seçici): tuvaldekiler dahil tüm renkler kırmızıya döner. Açık tema ve koyu tema da vardır (varsayılan olarak sistemi izler).
9a. **Sensör modu (2.1.0, gökyüzünün sağ üstünde 📱).** Telefon veya tablette gökyüzü, cihazı nereye doğrulttuğunuzu izler: cihazın arka yüzünün yönü, yönelim sensörlerinden (pusula ve jiroskop, W3C `deviceorientation`) hesaplanır, görünüm "tüm gökyüzü"nden bir pencereye geçer ve modu kapattığınızda geri yüklenir. **Kamera ve ağ kullanmaz**; iOS'ta düğmeye bastığınızda tarayıcı hareket sensörü izni ister. Cihaz yönelim göndermezse (örneğin bir masaüstü bilgisayar), mod 2,5 sn sonra kendiliğinden kapanır. Sınırlar: pusula manyetik kuzeyi verir (sapma düzeltmesi yok), doğruluk birkaç derecedir ve kalibrasyona bağlıdır; cihazda mutlak pusula yoksa kuzey yalnızca yaklaşıktır (bir ileti bunu belirtir). Kamera görüntüsü üzerinde bir artırılmış gerçeklik bindirmesi **değildir** (`CHANGELOG.md` içindeki "Uygulanmadı" bölümüne bakın).
9b. **Hızlı kırmızı gece modu (2.1.0, 🔴).** ⌂ yanındaki bir düğme kırmızı temayı açıp kapatır (önceki temayı geri yükler); kırmızı tema tema seçicide zaten vardı.
9c. **Kuzey düzeltmesi ve kamera modu (2.2.0).** Sensör modunda gökyüzünün altında bir panel belirir: −180°…+180° arası bir kaydırıcı hatalı pusulayı veya manyetik sapmayı düzeltir (otomatik düzeltilmez) ve "Güneş'e/Ay'a hizala" düzeltmeyi ufkun üstündeki bir gök cisminden ayarlar (telefonun arka yüzünü ona doğrultun; Güneş'e asla doğrudan bakmayın). "📷 Kamera (AR)", saydam bir gökyüzü tuvalinin altında arka kamerayı gösterir (kamera yalnızca tıklamayla başlar, hiçbir şey kaydedilmez veya gönderilmez; görüş alanı elle, 20°–100° arasında ayarlanır, bu nedenle gökyüzüyle eşleşme yaklaşıktır). AR'yi veya sensör modunu durdurmak kamera izlerini sonlandırır.
9c. **Ayrıca bakın: Eclipsa-2027.** Tutulma sekmesi, aynı tutulma hakkında başka bir uygulama olan [Eclipsa-2027](https://chiuta.github.io/Eclipsa-2027/) bağlantısını verir (tam tutulma kuşağının haritası). İkisi farklı uygulamalardır ve birleştirilmemiştir; Eclipsa-2027 de geri bağlantı verir.
9. **Yazdırma ve dışa aktarma.** "Yazdır" haritayı vektör SVG olarak kullanır; SVG ve PNG indirilebilir (kâğıt için renkleri tersine çevirme seçeneğiyle).
10. **Klavye.** Tuval tamamen denetlenebilir: oklar (görünümü kaydır), `+`/`−`, `Home`, `Space` (animasyon), `N` (şimdi), `,` ve `.` (adım), `F` (tüm gökyüzü), `G` (ızgara), `C` (takımyıldızlar), `0`–`8` (Güneş, Ay, gezegenler), `Enter`, `Esc` ve sekmeler oklarla değiştirilir.

## Ne YAPMAZ ve sınırlar

- **Bir seyrüsefer aracı değildir** ve hassas astrofotoğrafçılık veya zamanlı örtülme gözlemleri için uygun değildir: Tahmin zamanları yaklaşıktır, görünürlük şeridinin kenarında sonuç birkaç kilometreye ve Ay kenarı profiline bağlıdır (bu tür olaylar "sınıra yakın" olarak işaretlenir) ve yükseklikler kırılmasız, geometriktir.
- **Duyarlık**, `fff-kit/docs/ephem.md` içinde bildirildiği gibidir: Güneş ve gezegenlerin görünen konumları ≤ 3″ (Neptün ≤ 5″), Ay ≤ 1,5″, Güneş'in doğuş/batışı ≤ 6 sn ve Ay'ın ≤ 25 sn (başvuru modeline göre), Ay evreleri ≤ 30 sn, 1900–2100 arasında. Gelecekteki ΔT belirsizdir (2035'e kadar saniyeler, 2100'e doğru dakikalar). Günlük aberasyon, yıldız paralaksı ve yerel arazi modellenmemiştir.
- **Yıldızlar:** yalnızca kadiri ≤ 5,0 olanlar (1627, Hipparcos'tan); **NGC/Messier nesneleri**, kuyruklu yıldızlar, asteroitler veya uydular yoktur. Özel adlar IAU'nundur (≤ 3,0 olan 156 yıldız).
- **Samanyolu stilizedir** (galaktik matristen bir model, fotoğraf değil) ve yalnızca yön bulmaya yarar. Alacakaranlık gökyüzünün rengi, parlaklık ve Güneş'in işlevi olarak sınır kadir görsel yaklaşıklardır, fotometrik bir model değildir. Yıldızların rengi B−V indeksinden gelir (yaklaşık).
- **Şehir koordinatları** yuvarlanmıştır (≈ 0,01°); koordinat uydurmadım: liste yalnızca bilinen şehirleri içerir. Duyarlılık için kendi koordinatlarınızı girin. Saat dilimi tarayıcının veri tabanından (`Intl`) gelir, bu nedenle yeni kurallı dilimler eski tarayıcılarda güncel olmayabilir.
- **Kırılma** (Sæmundsson, 1010 hPa, 10 °C) isteğe bağlıdır ve ufka yakın yaklaşıktır.
- **Olaylar:** Ay–gezegen kavuşumları jeosantriktir (Ay'ın paralaksı bir gözlemci için yaklaşmayı ~1°'ye kadar kaydırabilir); 2027 tutulması dışındaki tutulmalar, yeni/dolunay düğüme yakın olduğunda (|β| < 1,58°) türü veya görünürlüğü olmadan yalnızca **işaretlenir**; Ay tutulmaları ayrıntılı hesaplanmaz. 2027 tutulması, yerel koşullarla hesaplanan tek tutulmadır.
- **2027 tutulması:** değerler Bolta tarafından hesaplanır, **resmî değildir**; filtreyi çıkarmak için onlara güvenmeyin. Romanya için `docs/ephem.md` içinde bildirilen hata payı: temaslar ve maksimum, bağımsız başvuru hesabına göre ≈ ±3 sn; tutulma oranı ≤ 0,05 yüzde puanı (başvuruya göre en çok 0,01) artı ΔT belirsizliği (≈ ±1 sn ⇒ ±0,01 y.p.). Kuşak diyagramında altlık harita yoktur (yalnızca bir koordinat ızgarası ve yer imi yerleşimler); kısmi bölgenin sınırları hesaplanmaz. Disklerin simülasyonu örnekseldir (korona stilizedir).
- **Güvenlik:** ISO 12312-2 sertifikalı filtreler olmadan Güneş'e bakmayın; Romanya'da tutulma yalnızca kısmidir, bu yüzden filtre her zaman gereklidir.
- Zaman aralığı 1900–2100 ile sınırlıdır; olay taraması her seferinde en çok ~20 yılla sınırlıdır.
- Çeviriler otomatiktir (aşağıya bakın).

## Gizlilik

Yerel çalışır ve hiçbir şey göndermez. CSP her ağ bağlantısını engeller (`connect-src 'none'`). GPS konumu **yalnızca** "Konumumu kullan (GPS)" düğmesine bastığınızda (önceden bir açıklamayla) istenir, bir kez kullanılır ve iletilmez. Yerelde (localStorage, `fff.bolta.*` anahtarları) yalnızca dil, tema, görüntü seçenekleri, son yer ve kayıtlı yerler tutulur. "Tümünü sil" her şeyi kaldırır.

## Biçimler

- **Girdi:** kayıtlı yerlerle birlikte `.fff.json` yedeği (`{"format":"fff-bundle","schema":1,"app":"Bolta",…}`); ondalık koordinatlar veya derece–dakika–saniye (`44°25′36″ N`, `12.5 W`).
- **Çıktı:** `.ics` (RFC 5545: CRLF, 75 UTF-8 baytta katlanmış satırlar, kaçışlar, benzersiz UID'ler), SVG, PNG, `.fff.json`, yazdırma.

## Teknik

Tek bir `index.html` dosyası (≈ 575 KiB), harici kitaplık veya harici yazı tipi yok. `fff-kit`'ten gelen `ephem.js` ve `ephem-stars.js` astronomi modülleri, uygulama kendi kendine yeterli kalsın diye **değiştirilmeden satır içine kopyalanır**; kit enjekte edilmez ve değiştirilmez.

- **Çizim:** 2B tuval. Ortonormal bir görünüm tabanında stereografik izdüşüm (k = 2/(1+Z)) veya azimutal eşit uzaklıklı (k = θ/sin θ); "tüm gökyüzü" modunda görünüm zirvededir (188,8° stereografik / 195,6° eşit uzaklıklı). Ufuk, alt = 0 büyük çemberinin örneklenmiş çokgenidir ve zemin çift–tek kuralıyla doldurulur.
- **Yıldızlar:** konumlar kitaplığın `starPosition` işlevinden gelir (öz hareket, presesyon, nütasyon, aberasyon). Hız için her karede 3 temel çağrıdan ve birinci dereceden bir aberasyon vektöründen bir dönme matrisi hesaplanır; aşağıdaki testlerde 4660 yıldız üzerinde, her yıldız için doğrudan çağrıdan fark ≤ 0,16″'dir.
- **Gökyüzü:** gündüz/alacakaranlık/gece arka planı, Güneş'in yüksekliğine bağlı düşük çözünürlüklü bir görüntüdür; sınır kadir gündüz düşer; Samanyolu galaktik koordinatlarda bir modeldir.
- **Ay evresi:** terminatör bir elipstir; yönelim, ekranda büyük çember üzerinde Güneş'e doğru yöndür.
- **Olaylar:** Ay her 4 saatte, gezegenler günlük Catmull–Rom enterpolasyonuyla örneklenir, üçlü arama/ikiye bölme ile inceltilir; eşzamansız dilimlerle yürütme. Mevsimler Güneş boylamı üzerinde ikiye bölmeyle.
- **Tutulma:** `E.eclipse.local`'den yerel koşullar (efemerislerden doğrudan hesaplanan Bessel elemanları); simülasyon, Ay'ın topocentrik yarıçapıyla (k = 0,2725076) iki dairenin örtüşme alanını kullanır.
- **CSP:** `default-src 'none'; script-src` sha256 özetleriyle (`fff-kit/lib/csp.mjs` ile yeniden hesaplanmış, 6 satır içi betik); `style-src 'unsafe-inline'` (stil dosyada satır içidir); `img-src data: blob:` (dışa aktarılan PNG, simge); `worker-src blob:` ve `media-src data: blob:` ortak şablondan kalmadır, kullanılmaz; `connect-src 'none'`. `eval` yok, satır içi işleyici yok. Şablona göre gevşetme yok.
- **Testler** (`tests/test.mjs`, Playwright, ağ engelli, CSP uygulanmış) görüntülenen konumları 20 an/yerde başvuru kitaplığıyla karşılaştırır, izdüşümü (zirvedeki yıldız ortada, izdüşüm/ters), 2026–2027 Ay evrelerini Meeus'un bağımsız bir uygulamasına (bölüm 49) ve yayımlanmış verilere karşı, bilinen karşıtlık/uzanım/mevsimleri, `.ics` geçerliliğini (kendi doğrulayıcı ve Python `icalendar`), 2027 tutulmasını (maksimum 10:07:50 TD, Luksor tam 380 sn, Bükreş %51,2), axe-core'u (3 tema × 6 sekmede 0 ihlal), klavyeyi, 360 px mobili, dışa/içe aktarmayı ve çizim performansını denetler.

**Ölçülen performans** (başsız Chromium, yazılımsal çizim, diğer işlemlerle paylaşılan bir bilgisayar, bu yüzden rakamlar yaklaşıktır): çizgili, adlı ve Samanyolu'lu 1627 yıldız, tuval 864×548: tam bir karenin (hesaplama + çizim) ortancası ≈ 3,3 ms (kuramsal ≈ 300 kare/sn), yüklü makinenin ara sıra kesintileri nedeniyle ortalaması ≈ 15 ms; animasyonlu bir `requestAnimationFrame` döngüsünde yük altında ≈ 48 kare/sn ölçüldü. 60 kare/sn hedefine ortancada ulaşılır, yüklü bir cihazda garanti edilmez.

## Üçüncü taraflar

Gömülü astronomi kodu `fff-kit`'ten gelir (kaynaklar ve lisanslar `fff-kit/THIRD-PARTY.md` içinde):

- **VSOP87D** (Bretagnon & Francou 1988; CDS VI/81), `astronomia` (Sonia Keys, commenthol) aracılığıyla çıkarılmıştır — serbest bilimsel veri; MIT paketlemesi.
- **ELP/MPP02** (Chapront & Francou 2002) ve **Meeus** tabloları (*Astronomical Algorithms*, 2. bs.: Ay, nütasyon, Plüton) — atıflı sayısal katsayılar; `astronomia`'dan (MIT) aktarım.
- **ΔT:** Espenak–Meeus polinomları (NASA TP-2006-214141, kamuya açık) ve 1973–2027 IERS tablosu (kamuya açık veri).
- **Yıldız kataloğu:** Hipparcos, yeni indirgeme (van Leeuwen 2007; ESA — kamuya açık veri), `hipparcos-catalog` (MIT) aracılığıyla; V, B−V, adlandırmalar, takımyıldız şekilleri **d3-celestial**'dan (Olaf Frohn, BSD-3-Clause), XHIP'ten ve IAU WGSN listesinden türetilmiştir.
- Takımyıldızların Rumence adları geleneksel/önerilmiş adlardır, **resmî bir adlandırma değildir**.

Yeniden dağıtım için gerekli lisans metinleri:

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

Hipparcos (ESA) kamuya açık veri olarak dağıtılır; JPL DE421/DE423 yalnızca kitaplığı doğrulamak için kullanıldı (`fff-kit` içinde), dahil edilmemiştir.

## Çeviriler

Arayüz 8 dillidir: yazar tarafından yazılan Rumence (varsayılan) ve İngilizce; Fransızca, İtalyanca, İspanyolca, Portekizce, Macarca ve Almanca otomatik çevirilerdir, ana dili konuşanlarca doğrulanmamıştır. Takımyıldız adları Rumence ve İngilizce verilir.

## Lisans

MIT — deponun kökündeki `LICENSE` dosyasına bakın. Üçüncü taraf bileşenler, yukarıda listelenen kendi lisansları altında kalır.

## Geçmiş

- **2.2.0 — 2026-10-27** (önceki: v2.1.0): kuzey düzeltmesi (kaydırıcı, Güneş'e/Ay'a hizalama) ve kamera (AR) modu. `CHANGELOG.md`'ye bakın.
- **2.1.0 — 2026-10-27** (önceki: v1.1.2): sensör modu (📱), hızlı kırmızı gece modu (🔴), Eclipsa-2027 bağlantısı. `CHANGELOG.md`'ye bakın.
- **1.1.2 — 2026-10-19:** `from=terra|orarium|vatra|fieldobserver|nota-zero` için bir "← <source> sayfasına geri dön" düğmesi (8 dil; diğer değerler yok sayılır). `from` parametresi kaydedilmez.
- **1.1.1 — 2026-10-18:** bağlantıdaki yer yalnızca oturum içindir, sekmesiz `#t&ll`, gerçek tarih doğrulaması.
- **1.1.0 — 2026-10-18:** derin bağlantı `#sky&t=&ll=`.
- **1.0.0 — 2026-10-14:** ilk sürüm.

## Derin bağlantılar

`#sky&t=2087-05-17T02:35:00Z&ll=59.9139,10.7522` gökyüzünü belirtilen anda (UTC, 1900–2100) ve yerde açar; geçersiz parametreler (2026-02-31 gibi var olmayan tarihler dahil) bir iletiyle yok sayılır. Bağlantıdaki yer yalnızca geçerli oturum için geçerlidir: kaydedilmez ve sizin yerinizin yerini almaz (cihazın saat dilimi kullanılır). Bağlantı sekme adı olmadan da çalışır (`#t=…&ll=…`). `#<tab>` (sky, events vb.) geçerli kalır.
- **2.0.0 — 2026-10-26:** "Zaman içinde gökyüzü": Tahmin sekmesi (seçilen yer için Ay–gezegen/yıldız kavuşumları, kaybolma ve yeniden belirmeli örtülmeler, gezegen–gezegen kavuşumları, Ay'ın paralaksıyla), seçilen nesne için yıldızlar arasında bir yol ve bir "Gece" düğmesi (gün batımı → gün doğumu, otomatik oynatılır).
