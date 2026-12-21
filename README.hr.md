# Afrodisiace fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzija:** 2.1.3 · **Zadnje ažuriranje:** 2026-11-22

**Status:** stabilna · **Izvanmrežno:** potpuno (bez mrežnih zahtjeva)

Jezici sučelja: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Kulturni i botanički kompendij od 22 namirnice i biljke tradicionalno povezane sa žudnjom, s označenom razinom dokaza uz svaku stavku. Jedna HTML datoteka, izvanmrežno.

**Uživo:** https://chiuta.github.io/Afrodisiace-fara-frontiere/

![Snimka zaslona](screenshot.en.png)

## Što je to

Obrazovni i kulturni vodič: 22 stavke (10 za oboje, 6 za muškarce, 6 za žene), svaka s kratkom pričom/tradicijom i pečatom dokaza: „Tradicija“, „Preliminarno“ ili „Neke studije“. Izostanak razine ne znači „dokazana učinkovitost“. Nije medicinski savjet.

## Značajke

- Popis od 22 stavke, koji se može filtrirati prema publici (Sve / Za oboje / Za muškarce / Za žene).
- Dodatni filtar prema razini dokaza (Tradicija / Preliminarno / Neke studije), koji se može kombinirati s publikom i pretraživanjem; gumb „Poništi filtre“ kada nema rezultata; tipka `/` premješta kursor u okvir za pretraživanje.
- Automatska tamna tema (`prefers-color-scheme: dark`) i stil za ispis (bez kontrola i generatora).
- Pretraživanje po nazivima i opisima, neosjetljivo na dijakritike i velika/mala slova (npr. „sofran“ pronalazi „Șofranul“).
- Odjeljci „Kako to zapravo djeluje?“ (navođeni mehanizmi, s rezervom) i „Izvan namirnica“ (san, tjelovježba, stres, alkohol, odnos).
- „Generator romantične večeri“: nasumično bira 3 stavke (Fisher–Yatesovo miješanje) kao kulinarske ideje, a ne kao liječenje.
- Vidljiva napomena s upozorenjem iznad popisa i detaljna napomena na kraju (interakcije s lijekovima, trudnoća, medicinski uzroci).

## Korisnički vodič

1. Pročitajte napomenu „Obrazovno, nije medicinski savjet“ iznad popisa.
2. Odaberite publiku gumbima filtra ili tipkajte u okvir za pretraživanje.
3. Pročitajte pečat svake stavke (legenda je iznad popisa) i njezin tekst.
4. Neobavezno: pritisnite „Iznenadi me“ za tri nasumične ideje.
5. Prije uzimanja bilo kojeg dodatka prehrani pročitajte „Važnu napomenu“ i razgovarajte sa svojim liječnikom ili ljekarnikom.

## Privatnost i mreža

- Ne koristi `localStorage`, `sessionStorage`, IndexedDB ni kolačiće.
- Ne obavlja mrežne pozive i ne učitava vanjske resurse; ne sadrži vanjske poveznice. CSP politika stranice zabranjuje vanjske veze i dopušta samo vlastitu skriptu stranice, putem hasha (bez `'unsafe-inline'` za skripte).
- Ne traži nikakva dopuštenja preglednika.

## Ograničenja i upozorenja

- **Obrazovni i kulturni sadržaj, nije medicinski savjet.** Opisuje tradicije i vjerovanja; ne postoje čvrsti znanstveni dokazi da bilo koja namirnica ili biljka s popisa liječi probleme sa žudnjom ili spolnom funkcijom.
- Ne odgađajte medicinski pregled i ne zamjenjujte propisano liječenje. Dugotrajni ili iznenadni problemi mogu imati medicinske uzroke.
- Biljni dodaci mogu stupati u interakciju s lijekovima i ne kontroliraju se kao lijekovi; izbjegavajte ih tijekom trudnoće/dojenja bez liječničkog odobrenja.
- Tekstovi su redakcijski sažeci koje je napisao autor; tvrdnje o studijama su opće, bez bibliografskih referenci, i u ovom repozitoriju nisu sustavno provjereni prema primarnim izvorima.
- Vodič je namijenjen odraslima.

## Lokalna / izvanmrežna uporaba

Preuzmite `index.html` i otvorite ga u pregledniku; ne treba internet.

## Sigurnosna upozorenja (2026-10-27)

Novi vidljivi blok „Posebna sigurnosna upozorenja“ (8 jezika) slijedi opću napomenu: kantaridin („španjolska muha“; Karras et al., *Am J Emerg Med* 1996;14(5):478-483; Moed, Shwayder, Chang, *Arch Dermatol* 2001;137(10):1357-1360), johimbin/johimbe (NCCIH), proizvodi od žablje otrovnice (CDC, *MMWR* 1995;44(46):853-855), dodaci s neprijavljenim sildenafilom/tadalafilom (javne obavijesti FDA; rizik uz nitrate), uz liniju za hitne slučajeve. Navodi da „tradicionalno“ ne znači sigurno i ne daje **nikakve upute za pripremu ni doze** za nijednu opasnu tvar.

### Provjera izvora (2026-10-27, 2.0.2)

- **Potvrđeno**: Moed, Shwayder & Chang, „Cantharidin Revisited: A Blistering Defense of an Ancient Medicine“, *Arch Dermatol* 2001;137(10):1357-1360 (stranica JAMA Network); CDC, MMWR 24. studenoga 1995., sv. 44, br. 46, „Deaths Associated with a Purported Aphrodisiac - New York City, February 1993-May 1995“ (stranica CDC-a: počinje na str. 853); NCCIH „Yohimbe: Usefulness and Safety“ (ažurirano u svibnju 2025.: povezuje se s nepravilnim otkucajima srca, problemima s krvnim tlakom, srčanim udarima i napadajima; izbjegavati uz MAO inhibitore i triciklične antidepresive; ograničeno ili zabranjeno u mnogim zemljama; „nedovoljno istraživanja“ da se kaže da pomaže kod bilo kojeg stanja); FDA „Public Notification: SexRx Contains Hidden Drug Ingredients“ (potvrđeni naslov i adresa). Datumi i adrese dodani su tekstovima u aplikaciji.
- **Nepotvrđeno**: završna stranica `855` izvješća MMWR-a (stranica CDC-a prikazuje samo početnu stranicu) i Karras et al. 1996. (nije ponovno provjereno u ovom krugu).

## Licencija

MIT — vidi datoteku LICENSE.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Sažetak

Jednodatotečni, izvanmrežni kompendij na rumunjskom jeziku o 22 namirnice i bilja tradicionalno povezana sa žudnjom. Svaka stavka nosi značku dokaza (tradicija / preliminarno / neke male studije); nijedna nije predstavljena kao dokazana. Pretraživanje ignorira dijakritike, nasumični odabir koristi Fisher–Yatesovo miješanje, a iznad popisa prikazuje se natpis s medicinskim odricanjem. Bez pohrane, bez mrežnih poziva, bez vanjskih resursa. Samo u obrazovne svrhe, nije medicinski savjet. Licencija: MIT (vidi datoteku LICENSE).

## Povijest / Dnevnik promjena

- 1.2.6 — 2026-10-23: Ključevi pohrane sada nose prefiks aplikacije (`afrodisiace-fara-frontiere.lang`); postojeći podaci (jezik) automatski se migriraju pri pokretanju, a stare kopije `.fff.json` i dalje se mogu uvesti. fff-kit 1.2.0: popravljena pohrana bez prefiksa
- 1.2.4 — 2026-10-22: fff-kit 1.1.4: dodirne površine i minimalna veličina teksta
- 1.2.3 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 iteracija, zaštita od clickjackinga
- 1.2.2 — 2026-10-22: Pečati, filtri i legenda sada koriste tekst od najmanje 12 px; poveznice u podnožju visine najmanje 24 px.

- 1.1.0 — 2026-10-14: Sigurnosna kopija i označavanje podataka (fff-kit).
- 1.0.0 — 2026-10-12: u aplikaciji se prikazuju verzija i datum zadnjeg ažuriranja
- **11. listopada 2026.** (krug 7) — novi odjeljak „Gdje dalje provjeriti“ s dvije poveznice na stranice javnih informacija (NCCIH — Herbs at a Glance; NIH Office of Dietary Supplements — fact sheets), čije je postojanje potvrđeno pretraživanjem weba u listopadu 2026.; tekst navodi da informativni listovi ne citiraju pojedinačne studije. Nije dodan nikakav novi medicinski sadržaj; aplikacija ostaje na jednom jeziku (RO) jer bi prevođenje tekstova o dokazima/upozorenjima unijelo neprovjeren klinički sadržaj. 0 pogrešaka, axe 0 prekršaja pri 1280×800 i 360×740.
- **11. listopada 2026.** — filtar prema razini dokaza, „Poništi filtre“, prečac `/`, tamna tema, stil za ispis; CSP s hashem skripte umjesto `'unsafe-inline'`. Nije dodan nikakav novi medicinski sadržaj; tekstovi stavki nisu mijenjani.
- **11. listopada 2026.** — ispravljen redoslijed naslova (vizualno skriveni `h2` „Namirnice i biljke“ pojavljivao se prije kartica, a podnaslovi „Kako to zapravo djeluje?“ su `h3` umjesto `h4`, bez vidljive promjene); axe-core: 0 prekršaja pri 1280×800 i 360×740; provjereno je da filtar pretraživanja radi. Sadržaj (razine dokaza) nije mijenjan; aplikacija nema broj verzije.
