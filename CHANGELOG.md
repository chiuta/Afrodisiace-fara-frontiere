# Jurnal de modificări — Afrodisiace-fara-frontiere

## 2.2.2 — 2026-12-27

- fff-kit 1.8.5: bara de zoom nu mai acoperă controale; anularea importului și sincronizarea nu mai pierd date.

## 2.2.1 — 2026-12-27

- «Șterge datele aplicației» golește acum și istoricul (instantaneele locale): la ștergerea cu reîncărcare, datele șterse rămâneau în „mașina timpului” (fff-kit 1.8.4). Dacă ai șters datele înainte de această versiune, apasă butonul încă o dată.

## 2.2.0 — 2026-12-26

- Actualizare automată v2: bara „Este disponibilă o versiune nouă” apare în cele 8 limbi ale interfeței, versiunea nouă se caută la deschidere și la revenirea în filă, iar orice republicare a paginii (nu doar schimbarea numărului de versiune) e detectată; pagina se reîncarcă doar după „Actualizează”.

## Neversionat — 2026-12-13 (remedieri P0)

- Avertisment scurt vizibil sus (8 limbi), în plus față de cele de la final; 112 pentru simptome bruște.
- Stridiile: eticheta de dovezi «Preliminar» corectată în «Tradiție», pentru că textul propriu spune că nu există dovezi că cresc dorința. Celelalte etichete: neverificate.

## 2.1.5 — 2026-12-13

Audit adversarial din 13 decembrie 2026.

- SEO: `<link rel="canonical">`, Open Graph și Twitter Card completate (adresă, imagine, limbă), JSON-LD cu autor, licență și limbile interfeței, `<meta name="referrer">` unde lipsea, `robots.txt` și `sitemap.xml`. Blocul stă imediat după `<meta charset>`.

## 2.1.4 — 2026-11-30

fff-kit 1.8.2 + fff-texturi 1.2.0: bara de distribuire strânsă implicit pe orice ecran; «Buy Me a Coffee» apare după câteva minute de utilizare activă, fără să acopere alte elemente; contrast garantat (WCAG) pentru textul de pe texturile fractale.

## 2.1.3 — 2026-11-20

- fff-kit 1.8.1: când `localStorage`/`sessionStorage` aruncă sau lipsesc (cookie-uri și date de site blocate, WebView fără stocare, `<iframe sandbox>`), kitul pune în loc o stocare în memorie, iar pagina pornește în loc să se oprească; datele nu se păstrează după închiderea paginii
- fff-kit 1.8.1: ghidajul care mărește controalele mici la 44 px măsoară acum și lățimea corpului paginii și a părintelui, deci un rând de butoane nu mai poate ieși din ecran (grupul rămâne neatins când mărirea l-ar depăși)

## 2.1.2 — 2026-11-17

- Compatibilitate cu browsere mai vechi (Chrome/Edge 55+, Firefox 52+, Safari 10.1+/iOS 10.3+): kitul 1.8.0 aduce stratul de compatibilitate (rezerve pentru API-urile care lipsesc în motoarele vechi), iar sintaxa JavaScript mai nouă decât ES2017 a fost înlocuită cu forme echivalente acolo unde exista; expresiile regulate noi și `import()` trec prin rezerve. Fără modificări de funcționalitate intenționate. Verificat cu parser ES2017 și într-un motor vechi simulat, nu pe dispozitive reale.

## 2.1.1 — 2026-11-15

- Nou: butoane de distribuire pe rețele sociale (vertical, pe marginea din stânga; fără scripturi externe, doar linkuri deschise la clic); bara de zoom cu lupă și „potrivire ecran” revine pe marginea din dreapta, centrată pe verticală; corectat afișarea suprapusă la zoom mare (panourile cu înălțimi în vh/vw nu mai ies din ecran).

## 2.1.0 — 2026-11-15

- Nou: accesibilitate pe toate ecranele — butonul „Aa” (mărimea textului, contrast ridicat, fără animații, text lizibil, linkuri subliniate, citire cu voce), săgeata „Înapoi sus” și „Sari la conținut”; fereastra se potrivește mereu ecranului; zoom-ul cu lupă și „potrivire ecran” stau acum pe marginea din stânga (fff-kit 1.6.0).

## 2.0.10 — 2026-11-15

- Nou: texturi fractale hiper-detaliate (fff-texturi 1.1.2) — fundalul și suprafețele mari (carduri, panouri, antete, butoane; filele și dialogurile ascunse la încărcare, când se deschid) primesc un material generat local (WebGL2, fără rețea și fără imagini), care se repetă fără cusătură; culorile aplicației rămân ale ei. Se oprește din dialogul „Transparență” sau cu `?notex=1`.

## 2.0.2 — 2026-11-02 (reîmprospătare kit)

- Nou (kit): **Sincronizare între dispozitive** (`FFF.sync`) — în dialogul «Transparență» (clic pe versiune → Copie de siguranță): conectezi două dispozitive direct (WebRTC, cod/QR, fără server și fără cont) și își schimbă datele aplicației; cea mai recentă valoare câștigă, secretele (chei API, parole) nu se trimit, ștergerile nu se propagă. Aplicarea trece prin importul kitului (confirmare, chei permise, rollback).
- Nou (kit): **Istoric local — «mașina timpului»** (`FFF.history`) — instantanee automate ale datelor (IndexedDB, fără secrete), diferență față de starea curentă și restaurare reversibilă; «Șterge datele aplicației» șterge și istoricul.
- Module adăugate: `qr`, `p2p`, `sync`, `history` (+~140 KB). Versiunea aplicației nu se schimbă.

## 2.0.2 — 2026-10-27 (anterior: 2.0.1)

Doar text (surse confirmate).

- Confirmate pe pagini deschise: Moed et al. 2001 (`137(10):1357–1360`), MMWR 1995 nr. 46 (24 noiembrie 1995, începe la p. 853), NCCIH „Yohimbe” (actualizată mai 2025), titlul și adresa FDA SexRx. Adăugate în blocul „Avertismente concrete de siguranță” (8 limbi): data MMWR, adresa NCCIH cu data paginii și adresa FDA (limbă-neutre).
- Test nou `tests/surse.test.mjs` (static).

Nu implementat:

- Pagina finală 855 a MMWR (neconfirmată), Karras et al. 1996 (nereverificat).
- Nicio prezentare nouă de substanțe; fără doze sau rețete; catalogul existent nemodificat.

## 2.0.1 — 2026-10-27 (anterior: 2.0.0)

Doar text (avertismente).

- Bloc nou vizibil „Avertismente concrete de siguranță” (`#avertismente-siguranta`, chei `swT`, `sw1`–`sw6`, 8 limbi): cantaridina, iohimbina/iohimbe, produse cu venin de broască, suplimente cu medicamente nedeclarate (sildenafil/tadalafil, risc cu nitrații), urgență; distincția „tradițional ≠ sigur”.
- Fără rețete de preparare sau doze pentru substanțe periculoase.
- README: „Stare” și „Offline”.

Nu implementat:

- Link-uri externe active către surse: nu (aplicația rămâne fără ieșiri externe).
- Revizuirea fiecărei intrări din catalog în lumina noilor avertismente: nu s-a făcut (nu s-a șters și nu s-a modificat conținut existent).

Istoricul anterior (1.x–2.0.0) este în secțiunea „History” din README.md.
