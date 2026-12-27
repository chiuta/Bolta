# Jurnal de modificări — Bolta

## 2.6.2 — 2026-12-27

- Fix: «Urmărește» cu animație nu mai dublează bucla de cadre
- fff-kit 1.8.5: bara de zoom nu mai acoperă controale; anularea importului și sincronizarea nu mai pierd date.

## 2.6.1 — 2026-12-27

- «Șterge datele aplicației» golește acum și istoricul (instantaneele locale): la ștergerea cu reîncărcare, datele șterse rămâneau în „mașina timpului” (fff-kit 1.8.4). Dacă ai șters datele înainte de această versiune, apasă butonul încă o dată.

## 2.6.0 — 2026-12-26

- Actualizare automată v2: bara „Este disponibilă o versiune nouă” apare în cele 8 limbi ale interfeței, versiunea nouă se caută la deschidere și la revenirea în filă, iar orice republicare a paginii (nu doar schimbarea numărului de versiune) e detectată; pagina se reîncarcă doar după „Actualizează”.
- fff-kit 1.8.3 (sursa din hub, reinjectată): modulul bundle — copiile de siguranță salvate sub un slug cu majuscule (18–23 decembrie 2026) sunt recunoscute și aduse la slugul curent, fără suprascriere; modulul history — istoricul (instantaneele) salvat sub un slug cu majuscule (18–23 decembrie 2026) e copiat în baza curentă, fără suprascriere.
- Data afișată lângă versiune (în pagină / în copia de siguranță) rămăsese la o lansare veche: aliniată cu `last-updated`.
- Teste (aplicația neschimbată): `tests/calibrare-camera.test.mjs` nu mai depinde de viteza mașinii (senzorii pornesc și primesc prima orientare în același pas; așteptări pe cadre și condiții în loc de pauze fixe); `tests/test.mjs` acceptă blocul de actualizare `fff-upd` la verificarea manifest/SW și verifică ținta de performanță pe timpul de procesor, nu pe ceasul de perete.

## 2.5.5 — 2026-12-13

Audit adversarial din 13 decembrie 2026.

- SEO: `<link rel="canonical">`, Open Graph și Twitter Card completate (adresă, imagine, limbă), JSON-LD cu autor, licență și limbile interfeței, `<meta name="referrer">` unde lipsea, `robots.txt` și `sitemap.xml`. Blocul stă imediat după `<meta charset>`.

## 2.5.4 — 2026-11-30

fff-kit 1.8.2 + fff-texturi 1.2.0: bara de distribuire strânsă implicit pe orice ecran; «Buy Me a Coffee» apare după câteva minute de utilizare activă, fără să acopere alte elemente; contrast garantat (WCAG) pentru textul de pe texturile fractale.

## 2.5.3 — 2026-11-20

- Metadate: numele aplicației din `app.json` și din `fff-info` era un fragment de cod (un `<title>` dintr-un șablon al scriptului, luat în locul titlului paginii); acum este titlul real (constatat la scanarea tuturor fișierelor app.json din depozite, 19 noiembrie 2026; kit fff 1.8.1 corectează citirea titlului)
- fff-kit 1.8.1: când `localStorage`/`sessionStorage` aruncă sau lipsesc (cookie-uri și date de site blocate, WebView fără stocare, `<iframe sandbox>`), kitul pune în loc o stocare în memorie, iar pagina pornește în loc să se oprească; datele nu se păstrează după închiderea paginii
- fff-kit 1.8.1: ghidajul care mărește controalele mici la 44 px măsoară acum și lățimea corpului paginii și a părintelui, deci un rând de butoane nu mai poate ieși din ecran (grupul rămâne neatins când mărirea l-ar depăși)

## 2.5.2 — 2026-11-17

- Compatibilitate cu browsere mai vechi (Chrome/Edge 55+, Firefox 52+, Safari 10.1+/iOS 10.3+): kitul 1.8.0 aduce stratul de compatibilitate (rezerve pentru API-urile care lipsesc în motoarele vechi), iar sintaxa JavaScript mai nouă decât ES2017 a fost înlocuită cu forme echivalente acolo unde exista; expresiile regulate noi și `import()` trec prin rezerve. Fără modificări de funcționalitate intenționate. Verificat cu parser ES2017 și într-un motor vechi simulat, nu pe dispozitive reale.

## 2.5.1 — 2026-11-15

- Nou: butoane de distribuire pe rețele sociale (vertical, pe marginea din stânga; fără scripturi externe, doar linkuri deschise la clic); bara de zoom cu lupă și „potrivire ecran” revine pe marginea din dreapta, centrată pe verticală; corectat afișarea suprapusă la zoom mare (panourile cu înălțimi în vh/vw nu mai ies din ecran).

## 2.5.0 — 2026-11-15

- Nou: accesibilitate pe toate ecranele — butonul „Aa” (mărimea textului, contrast ridicat, fără animații, text lizibil, linkuri subliniate, citire cu voce), săgeata „Înapoi sus” și „Sari la conținut”; fereastra se potrivește mereu ecranului; zoom-ul cu lupă și „potrivire ecran” stau acum pe marginea din stânga (fff-kit 1.6.0).

## 2.4.10 — 2026-11-15

- Nou: texturi fractale hiper-detaliate (fff-texturi 1.1.2) — fundalul și suprafețele mari (carduri, panouri, antete, butoane; filele și dialogurile ascunse la încărcare, când se deschid) primesc un material generat local (WebGL2, fără rețea și fără imagini), care se repetă fără cusătură; culorile aplicației rămân ale ei. Se oprește din dialogul „Transparență” sau cu `?notex=1`.

## 2.4.5 — 2026-11-08

«Despre»: rând nou în limitele aplicației (cheia `ab.l8`, 8 limbi): pozițiile sunt comparate în teste la 20 de momente și locuri cu o bibliotecă de referință independentă.

## 2.4.2 — 2026-11-03

- Corectat: versiunea afișată în pagină și în copia de siguranță era rămasă în urmă (2.4.0, iar subsolul static „1.0.0”); acum urmează `app.json`.
- Testul principal rulează și în depozitul autonom (verificarea hash-urilor CSP are rezervă locală dacă `fff-kit/lib/csp.mjs` lipsește).

## 2.4.1 — 2026-11-03

- Nou (Etapa 6, suita cer–timp): **locația, ora și fusul orar comune** cu Eclipsa-2027, Bolta, Horizons, Universul Observabil 3D, ORARIUM, CLEPSIDRA și Orar (modul `fff-place`): butonul „📍 Locație” (formular, 38 de orașe, geolocalizare doar la cerere și cu acord explicit, plic `place/fff` prin fișier/clipboard/QR/link), panoul **„Astea se întâmplă deasupra ta mâine”** (Soare, Lună, planete, eclipse; calcul local, fără rețea) și **alertă la eclipsă**. Pe aceeași origine locația se propagă singură; între adrese diferite, printr-un link/plic (o apăsare). Vezi docs/SUITA-CER-TIMP.md în hub. Jurnalul de teren (`FFF.jurnal`) apare în panou: observațiile care coincid cu o eclipsă vizibilă și butonul „Adaugă o observație în jurnal”. Locul planetariului urmează locația comună (și invers).

## 2.4.0 — 2026-11-02 (reîmprospătare kit)

- Nou (kit): **Sincronizare între dispozitive** (`FFF.sync`) — în dialogul «Transparență» (clic pe versiune → Copie de siguranță): conectezi două dispozitive direct (WebRTC, cod/QR, fără server și fără cont) și își schimbă datele aplicației; cea mai recentă valoare câștigă, secretele (chei API, parole) nu se trimit, ștergerile nu se propagă. Aplicarea trece prin importul kitului (confirmare, chei permise, rollback).
- Nou (kit): **Istoric local — «mașina timpului»** (`FFF.history`) — instantanee automate ale datelor (IndexedDB, fără secrete), diferență față de starea curentă și restaurare reversibilă; «Șterge datele aplicației» șterge și istoricul.
- Module adăugate: `qr`, `p2p`, `sync`, `history` (+~140 KB). Versiunea aplicației nu se schimbă.

## 2.4.0 — 2026-11-01

- Corectat: adaptorul «Trimite la…» nu mai aruncă eroare când kitul FFF lipsește (gardian pe fiecare bloc; găsit de testul «fără kit» din CI).

Nou: «Trimite la…» (fff-kit, modulul FFF.bridge) — după orice export de fișier (GPX, ICS, CSV, Markdown) apare butonul «Trimite la…» către aplicațiile compatibile, iar importul de fișiere al aplicației primește plicuri .fff.json trimise de ele, cu confirmare înainte de import. Fără rețea, fără telemetrie.

## 2.3.0 — 2026-10-31

Anterior: 2.2.0. Îmbină linia din hub (2.0.0, 2026-10-26) cu linia acestui depozit, ca aplicația să poată trece pe origine proprie fără pierderi.

- Ținte tactile: casetele de bifare măsurau 13–18 px; acum 24 px (WCAG 2.5.8). Măsurat pe 360×740: 0 ținte sub 24 px, 0 texte sub 12 px.
- Din hub: **fila „Previziune” (cer în timp)** — conjuncții și ocultații locale, traiectorie, noaptea derulată; 47 de chei de traducere; modulele kit `store` și `dialog`; testul `tests/forecast.test.mjs`; excepția justificată `i18n-parity` pentru tabelul CON_ROWS din `fff.config.json`.
- Păstrat din depozit: modul senzori, modul cameră (RA), corecția nordului (2.1–2.2).
- Traduceri completate pentru cheile `sen.*` și `ar.*` în fr/it/es/pt/hu/de (traduse asistat de AI, neverificate de vorbitori nativi); testul de afișare trece acum 30/30.
- `tests/senzori.test.mjs`: simulează acordul de permisiune (`DeviceOrientationEvent.requestPermission`, expus de Chromium recent și refuzat în headless); 15/15.

## 2.2.0 — 2026-10-27

Anterior: v2.1.0. Recenzie 2 (2026-10-27).

- Nou: **corecția nordului** în modul senzori: cursor −180°…+180° (pentru busola decalată sau declinația magnetică, care nu se corectează automat) și butoanele **„Aliniază la Soare”** / **„Aliniază la Lună”** (îndreaptă spatele telefonului spre astru, dacă e deasupra orizontului, și apasă; sub orizont aplicația refuză explicit). „Resetează” revine la 0. Nu te uita direct la Soare (avertisment în pagină).
- Nou: **modul cameră (RA)** — butonul „📷 Cameră (RA)” (apare în modul senzori): `getUserMedia` doar la clic, imaginea camerei din spate sub un canvas cu fundal transparent (stelele, planetele, Soarele, Luna și liniile desenate deasupra), câmp vizual al camerei reglat manual (20°–100°, implicit 50°). Imaginea rămâne pe telefon: nu se înregistrează și nu se trimite nicăieri; oprirea RA sau a modului senzori încheie pistele camerei. Potrivirea cu cerul este aproximativă (proiecție stereografică, câmp vizual manual).
- Texte noi: RO și EN complete; pentru etichetele scurte (panou, butoane) și traduceri asistate de AI în fr/it/es/pt/hu/de, neverificate nativ; textele lungi (ajutor, mesaje) cad pe engleză.
- Test nou `tests/calibrare-camera.test.mjs` (29 de verificări; Chromium cu cameră falsă, rețea blocată): corecție, aliniere la Soare (azimut calculat de aplicație), refuz sub orizont, fundal transparent în RA, pornire/oprire cameră (piste încheiate), refuz fără permisiune, limbi, 0 erori JS/CSP.
- Curățenie: eliminat `bo_t1.js`, un fișier de lucru rămas din 2.1.0 (nu făcea parte din aplicație).
- Hash-ul CSP al scriptului principal recalculat; `app.json`/`fff-info` (permisiuni: `getUserMedia`), `sw.js`, metadate aliniate la 2.2.0.

### Nu s-a implementat
- Corecția automată a declinației magnetice (ar cere un model, de ex. WMM, cu coeficienți care nu au fost verificați aici): rămâne corecția manuală / prin aliniere la Soare sau Lună.
- Potrivire exactă cu camera: câmpul vizual real depinde de telefon (reglaj manual), nu se corectează distorsiunea lentilei; nu s-a testat pe telefoane fizice (doar cameră falsă și evenimente simulate).
- README FR/IT/ES/PT/DE/HU: doar versiunea aliniată.

## 2.1.0 — 2026-10-27

Anterior: v1.1.2. Recenzie 2026-10-27.

- Nou: **mod senzori** (buton 📱 în colțul dreapta-sus al cerului). Cerul urmărește orientarea telefonului/tabletei: direcția spatelui dispozitivului din `deviceorientation` (`deviceorientationabsolute` unde există; pe iOS `webkitCompassHeading` și cerere de permisiune la apăsare), netezire, trecere automată din „cerul întreg” în fereastră (câmp ≤ 70°) și restaurarea vederii la oprire; oprire automată după 2,5 s dacă nu vin evenimente de orientare. Fără cameră, fără rețea. Funcții exportate pentru test: `orientToDir`, `dirToView`, `SEN`.
- Nou: **buton rapid pentru modul noapte roșu** (🔴, lângă ⌂); tema roșie exista deja (selectorul de temă), butonul o comută și restaurează tema anterioară.
- Nou: **legătură spre Eclipsa-2027** în fila eclipsei (reciprocă cu Eclipsa-2027); aplicațiile nu sunt fuzionate: Bolta = circumstanțe locale și simulare, Eclipsa-2027 = harta benzii.
- Texte noi în cele 8 limbi (fr/it/es/pt/de/hu asistate de AI, neverificate de vorbitori nativi). Permisiune declarată nouă: `deviceorientation`.
- README (EN/RO): „Stare”, „Offline”, descrierea modului senzori și a limitelor; test nou `tests/senzori.test.mjs` (15 verificări, trec; CSP, rețea blocată, 0 erori).
- Tehnic: hash-ul CSP al scriptului principal recalculat (8 hash-uri); `sw.js`, `app.json`, `fff-info`, metadate aliniate la 2.1.0.

### Nu s-a implementat
- **Realitate augmentată cu imaginea camerei** (cerul desenat peste fluxul video): ar cere permisiunea pentru cameră, `getUserMedia`, un fundal transparent în motorul de randare și corecție pentru câmpul vizual real al camerei; nu poate fi făcută compact și sigur aici. Modul senzori acoperă componenta de orientare cu giroscopul.
- Corecția declinației magnetice pentru busolă; calibrarea manuală a nordului pentru dispozitivele fără busolă absolută (mesajul anunță doar că nordul e aproximativ).
- Testare pe dispozitive fizice (iOS/Android): logica a fost verificată doar cu evenimente simulate în Chromium.
- Celelalte șase README-uri lingvistice; `sizeBytes`/`sha256` din `app.json`.
