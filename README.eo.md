# Afrodisiace fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

**Versio:** 2.1.3 · **Laste ĝisdatigita:** 2026-11-22

**Stato:** stabila · **Senrete:** plene (neniuj retaj petoj)

Lingvoj de la interfaco: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Kultura kaj botanika kompendio de 22 manĝaĵoj kaj plantoj tradicie ligitaj kun deziro, kun la nivelo de pruvoj markita ĉe ĉiu ero. Unu sola HTML-dosiero, senrete.

**Rekte:** https://chiuta.github.io/Afrodisiace-fara-frontiere/

![Ekrankopio](screenshot.en.png)

## Kio ĝi estas

Eduka kaj kultura gvidilo: 22 eroj (10 por ambaŭ, 6 por viroj, 6 por virinoj), ĉiu kun mallonga rakonto/tradicio kaj sigelo de pruvoj: «Tradicio», «Prepara» aŭ «Kelkaj studoj». Manko de nivelo signifas «pruvite efika». Ĝi ne estas kuracista konsilo.

## Funkcioj

- Listo de 22 eroj, filtrebla laŭ publiko (Ĉiuj / Por ambaŭ / Por viroj / Por virinoj).
- Plia filtrilo laŭ nivelo de pruvoj (Tradicio / Prepara / Kelkaj studoj), kombinebla kun la publiko kaj la serĉo; butono «Rekomenci filtrilojn» kiam ne estas rezultoj; la klavo `/` movas la kursoron al la serĉkesto.
- Aŭtomata malhela etoso (`prefers-color-scheme: dark`) kaj presa stilo (sen kontroliloj kaj generilo).
- Serĉo en nomoj kaj priskriboj, nesentema al supersignoj kaj majuskloj (ekz. «sofran» trovas «Șofranul»).
- Sekcioj «Kiel ĝi fakte funkcias?» (alvokitaj mekanismoj, kun rezervoj) kaj «Preter manĝaĵoj» (dormo, ekzercado, streso, alkoholo, rilato).
- «Generilo de romantika vespero»: hazarde elektas 3 erojn (miksado de Fisher–Yates) kiel kuirartajn ideojn, ne kiel kuracon.
- Videbla averta noto super la listo kaj detala noto ĉe la fino (interagoj kun medikamentoj, gravedeco, kuracistaj kaŭzoj).

## Uzgvidilo

1. Legu la noton «Eduka, ne kuracista konsilo» super la listo.
2. Elektu la publikon per la filtrilaj butonoj aŭ tajpu en la serĉokesto.
3. Legu la sigelon de ĉiu ero (la klarigo estas super la listo) kaj ĝian tekston.
4. Laŭvole: premu «Surprizu min» por tri hazardaj ideoj.
5. Antaŭ ol preni ajnan suplementon, legu «Grava noto» kaj parolu kun via kuracisto aŭ apotekisto.

## Privateco kaj reto

- Ĝi ne uzas `localStorage`, `sessionStorage`, IndexedDB aŭ kuketojn.
- Ĝi faras neniujn retajn alvokojn kaj ne ŝargas eksterajn rimedojn; ĝi enhavas neniujn eksterajn ligilojn. La CSP-politiko de la paĝo malpermesas eksterajn konektojn kaj permesas nur la propran skripton de la paĝo, per haŝo (sen `'unsafe-inline'` por skriptoj).
- Ĝi petas neniujn permesojn de la retumilo.

## Limoj kaj avertoj

- **Eduka kaj kultura enhavo, ne kuracista konsilo.** Ĝi priskribas tradiciojn kaj kredojn; ne ekzistas solidaj sciencaj pruvoj, ke ia manĝaĵo aŭ planto de la listo kuracas problemojn de deziro aŭ seksa funkcio.
- Ne prokrastu kuracistan konsulton kaj ne anstataŭigu preskribitan kuracadon. Daŭraj aŭ subitaj problemoj povas havi kuracistajn kaŭzojn.
- Plantaj suplementoj povas interagi kun medikamentoj kaj ne estas kontrolataj kiel medikamentoj; evitu ilin dum gravedeco/mamnutrado sen kuracista aprobo.
- La tekstoj estas redaktaj resumoj verkitaj de la aŭtoro; la asertoj pri studoj estas ĝeneralaj, sen bibliografiaj referencoj, kaj ne estis sisteme kontrolitaj kun primaraj fontoj en ĉi tiu deponejo.
- La gvidilo estas destinita al plenkreskuloj.

## Loka / senreta uzo

Elŝutu `index.html` kaj malfermu ĝin en retumilo; ĝi ne bezonas interreton.

## Sekurecaj avertoj (2026-10-27)

Nova videbla bloko «Specifaj sekurecaj avertoj» (8 lingvoj) sekvas la ĝeneralan noton: kantaridino («hispana muŝo»; Karras et al., *Am J Emerg Med* 1996;14(5):478-483; Moed, Shwayder, Chang, *Arch Dermatol* 2001;137(10):1357-1360), johimbino/johimbo (NCCIH), produktoj el bufa veneno (CDC, *MMWR* 1995;44(46):853-855), suplementoj kun nedeklarita sildenafilo/tadalafilo (publikaj sciigoj de FDA; risko de nitratoj), kaj krome urĝa linio. Ĝi deklaras, ke «tradicia» ne signifas sekura, kaj donas **neniujn preparajn instrukciojn aŭ dozojn** por iu ajn danĝera substanco.

### Kontrolo de fontoj (2026-10-27, 2.0.2)

- **Konfirmita**: Moed, Shwayder & Chang, «Cantharidin Revisited: A Blistering Defense of an Ancient Medicine», *Arch Dermatol* 2001;137(10):1357-1360 (paĝo de JAMA Network); CDC, MMWR 24 novembro 1995, vol. 44, n-ro 46, «Deaths Associated with a Purported Aphrodisiac - New York City, February 1993-May 1995» (paĝo de CDC: komencas ĉe p. 853); NCCIH «Yohimbe: Usefulness and Safety» (ĝisdatigita en majo 2025: asociita kun neregula korbatado, problemoj de sangopremo, koratakoj kaj epilepsiaj atakoj; evitu kun MAO-inhibitoroj kaj triciklaj kontraŭdepresiuloj; limigita aŭ malpermesita en multaj landoj; «ne sufiĉe da esplorado» por diri, ke ĝi helpas ĉe iu ajn stato); FDA «Public Notification: SexRx Contains Hidden Drug Ingredients» (titolo kaj adreso konfirmitaj). Datoj kaj adresoj estis aldonitaj al la tekstoj en la aplikaĵo.
- **Nekonfirmita**: la fina paĝo `855` de la MMWR-raporto (la paĝo de CDC montras nur la komencan paĝon) kaj Karras et al. 1996 (ne rekontrolita en ĉi tiu rondo).

## Licenco

MIT — vidu la dosieron LICENSE.

## Aŭtoro

Alexio — Alexandru-Ionuț Chiuță, kontakto: alexio@trom.tf

## Resumo

Unudosiera, senreta, rumanlingva kompendio de 22 manĝaĵoj kaj herboj tradicie ligitaj kun deziro. Ĉiu ero portas insignon de pruvoj (tradicio / prepara / kelkaj malgrandaj studoj); neniu estas prezentata kiel pruvita. La serĉo ignoras supersignojn, la hazarda elektilo uzas miksadon de Fisher–Yates, kaj super la listo montriĝas standardo kun kuracista malgarantio. Neniu konservado, neniuj retaj alvokoj, neniuj eksteraj rimedoj. Nur eduka, ne kuracista konsilo. Licenco: MIT (vidu la dosieron LICENSE).

## Historio / Ŝanĝprotokolo

- 1.2.6 — 2026-10-23: Konservaj ŝlosiloj nun portas la prefikson de la aplikaĵo (`afrodisiace-fara-frontiere.lang`); ekzistantaj datumoj (lingvo) estas migrataj aŭtomate ĉe starto, kaj malnovaj kopioj `.fff.json` ankoraŭ povas esti importataj. fff-kit 1.2.0: riparita nekonservo kun prefikso
- 1.2.4 — 2026-10-22: fff-kit 1.1.4: tuŝcelejoj kaj minimuma teksta grandeco
- 1.2.3 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 iteracioj, protekto kontraŭ clickjacking
- 1.2.2 — 2026-10-22: Sigeloj, filtriloj kaj klarigo nun uzas tekston de almenaŭ 12 px; piedaj ligiloj kun alteco de almenaŭ 24 px.

- 1.1.0 — 2026-10-14: Rezervkopio kaj etikedado de datumoj (fff-kit).
- 1.0.0 — 2026-10-12: la versio kaj la dato de la lasta ĝisdatigo estas montrataj en la aplikaĵo
- **11 oktobro 2026** (7-a rondo) — nova sekcio «Kie kontroli plue» kun du ligiloj al paĝoj de publika informado (NCCIH — Herbs at a Glance; NIH Office of Dietary Supplements — fact sheets), ilia ekzisto konfirmita per retserĉo en oktobro 2026; la teksto deklaras, ke la faktfolioj ne citas individuajn studojn. Neniu nova kuracista enhavo estis aldonita; la aplikaĵo restas unulingva (RO), ĉar traduki la tekstojn pri pruvoj/avertoj enkondukus nekontrolitan klinikan enhavon. 0 eraroj, axe 0 malobservoj ĉe 1280×800 kaj 360×740.
- **11 oktobro 2026** — filtrilo laŭ nivelo de pruvoj, «Rekomenci filtrilojn», la fulmoklavo `/`, malhela etoso, presa stilo; CSP kun haŝo de la skripto anstataŭ `'unsafe-inline'`. Neniu nova kuracista enhavo estis aldonita; la tekstoj de la eroj estas neŝanĝitaj.
- **11 oktobro 2026** — riparita ordo de titoloj (vide kaŝita `h2` «Manĝaĵoj kaj plantoj» aperis antaŭ la kartoj, kaj la subtitoloj «Kiel ĝi fakte funkcias?» estas `h3` anstataŭ `h4`, sen videbla ŝanĝo); axe-core: 0 malobservoj ĉe 1280×800 kaj 360×740; kontrolite, ke la serĉa filtrilo funkcias. La enhavo (la niveloj de pruvoj) ne estis modifita; la aplikaĵo ne havas versionumeron.
