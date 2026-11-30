# Afrodisiace fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versioni:** 2.1.3 · **Përditësimi i fundit:** 2026-11-22

**Statusi:** i qëndrueshëm · **Jashtë linje:** plotësisht (pa kërkesa rrjeti)

Gjuhët e ndërfaqes: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Një përmbledhje kulturore dhe botanike e 22 ushqimeve dhe bimëve të lidhura tradicionalisht me dëshirën, me nivelin e provave të shënuar në çdo zë. Një skedar i vetëm HTML, jashtë linje.

**Drejtpërdrejt:** https://chiuta.github.io/Afrodisiace-fara-frontiere/

![Pamje ekrani](screenshot.en.png)

## Çfarë është

Një udhëzues arsimor dhe kulturor: 22 zëra (10 për të dy, 6 për meshkuj, 6 për femra), secili me një histori/traditë të shkurtër dhe një vulë provash: „Traditë“, „Paraprake“ ose „Disa studime“. Mungesa e nivelit nuk do të thotë „efikasitet i provuar“. Nuk është këshillë mjekësore.

## Veçoritë

- Listë me 22 zëra, e filtrueshme sipas audiencës (Të gjithë / Për të dy / Për meshkuj / Për femra).
- Një filtër shtesë sipas nivelit të provave (Traditë / Paraprake / Disa studime), i kombinueshëm me audiencën dhe kërkimin; një buton „Rivendos filtrat“ kur nuk ka rezultate; tasti `/` e çon kursorin te kutia e kërkimit.
- Temë e errët automatike (`prefers-color-scheme: dark`) dhe stil shtypjeje (pa kontrollet dhe gjeneratorin).
- Kërkim në emra dhe përshkrime, që nuk dallon diakritikët dhe shkronjat e mëdha e të vogla (p.sh. „sofran“ gjen „Șofranul“).
- Seksionet „Si funksionon në të vërtetë?“ (mekanizma të përmendur, me rezerva) dhe „Përtej ushqimeve“ (gjumi, ushtrimet, streshi, alkooli, marrëdhënia).
- „Gjeneratori i mbrëmjes romantike“: zgjedh rastësisht 3 zëra (përzierja Fisher–Yates) si ide kulinare, jo si trajtim.
- Një shënim paralajmërues i dukshëm mbi listë dhe një shënim i hollësishëm në fund (ndërveprime me ilaçe, shtatzënia, shkaqe mjekësore).

## Udhëzuesi i përdoruesit

1. Lexoni shënimin „Arsimore, jo këshillë mjekësore“ mbi listë.
2. Zgjidhni audiencën me butonat e filtrit ose shkruani në kutinë e kërkimit.
3. Lexoni vulën e çdo zëri (legjenda është mbi listë) dhe tekstin e tij.
4. Opsionale: shtypni „Më befaso“ për tri ide të rastësishme.
5. Para se të merrni ndonjë suplement, lexoni „Shënim i rëndësishëm“ dhe flisni me mjekun ose farmacistin tuaj.

## Privatësia dhe rrjeti

- Nuk përdor `localStorage`, `sessionStorage`, IndexedDB apo cookies.
- Nuk bën asnjë thirrje rrjeti dhe nuk ngarkon burime të jashtme; nuk përmban lidhje të jashtme. Politika CSP e faqes ndalon lidhjet e jashtme dhe lejon vetëm skriptin e vet të faqes, sipas hash-it (pa `'unsafe-inline'` për skriptet).
- Nuk kërkon asnjë leje të shfletuesit.

## Kufizime dhe paralajmërime

- **Përmbajtje arsimore dhe kulturore, jo këshillë mjekësore.** Përshkruan tradita dhe besime; nuk ka prova të forta shkencore se ndonjë ushqim apo bimë në listë trajton probleme të dëshirës ose të funksionit seksual.
- Mos e shtyni konsultën mjekësore dhe mos zëvendësoni një trajtim të përshkruar. Problemet e vazhdueshme ose të papritura mund të kenë shkaqe mjekësore.
- Suplementet bimore mund të ndërveprojnë me ilaçet dhe nuk kontrollohen si ilaçet; shmangini gjatë shtatzënisë/ushqyerjes me gji pa miratim mjekësor.
- Tekstet janë përmbledhje redaktoriale të shkruara nga autori; pohimet për studimet janë të përgjithshme, pa referenca bibliografike, dhe nuk janë kontrolluar sistematikisht me burimet parësore në këtë depo.
- Udhëzuesi është i destinuar për të rritur.

## Përdorim lokal / jashtë linje

Shkarkoni `index.html` dhe hapeni në një shfletues; nuk ka nevojë për internet.

## Paralajmërime sigurie (2026-10-27)

Një bllok i ri i dukshëm „Paralajmërime specifike sigurie“ (8 gjuhë) vijon pas shënimit të përgjithshëm: kantaridina („miza spanjolle“; Karras et al., *Am J Emerg Med* 1996;14(5):478-483; Moed, Shwayder, Chang, *Arch Dermatol* 2001;137(10):1357-1360), johimbina/johimbe (NCCIH), produktet nga helmi i zhabës (CDC, *MMWR* 1995;44(46):853-855), suplementet me sildenafil/tadalafil të padeklaruar (njoftimet publike të FDA; rrezik me nitratet), plus një linjë urgjence. Thotë se „tradicionale“ nuk do të thotë i sigurt dhe nuk jep **asnjë udhëzim përgatitjeje dhe asnjë dozë** për asnjë substancë të rrezikshme.

### Kontrolli i burimeve (2026-10-27, 2.0.2)

- **Konfirmuar**: Moed, Shwayder & Chang, „Cantharidin Revisited: A Blistering Defense of an Ancient Medicine“, *Arch Dermatol* 2001;137(10):1357-1360 (faqja e JAMA Network); CDC, MMWR 24 nëntor 1995, vëll. 44, nr. 46, „Deaths Associated with a Purported Aphrodisiac - New York City, February 1993-May 1995“ (faqja e CDC: fillon në f. 853); NCCIH „Yohimbe: Usefulness and Safety“ (përditësuar në maj 2025: e lidhur me rrahje të parregullta të zemrës, probleme të tensionit të gjakut, infarkte dhe konvulsione; shmanget me frenuesit e MAO dhe antidepresantët triciklikë; e kufizuar ose e ndaluar në shumë vende; „nuk ka mjaftueshëm kërkime“ për të thënë se ndihmon në ndonjë gjendje); FDA „Public Notification: SexRx Contains Hidden Drug Ingredients“ (titulli dhe adresa të konfirmuara). Datat dhe adresat u shtuan te tekstet në aplikacion.
- **Të pakonfirmuara**: faqja përfundimtare `855` e raportit MMWR (faqja e CDC tregon vetëm faqen e fillimit) dhe Karras et al. 1996 (nuk u rikontrollua në këtë raund).

## Licenca

MIT — shihni skedarin LICENSE.

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Përmbledhje

Një përmbledhje në rumanisht, me një skedar të vetëm dhe jashtë linje, e 22 ushqimeve dhe bimëve të lidhura tradicionalisht me dëshirën. Çdo zë mbart një shenjë provash (traditë / paraprake / disa studime të vogla); asnjë nuk paraqitet si e provuar. Kërkimi i injoron diakritikët, zgjedhja e rastësishme përdor përzierjen Fisher–Yates, dhe mbi listë shfaqet një banderolë me mohimin mjekësor të përgjegjësisë. Pa ruajtje, pa thirrje rrjeti, pa burime të jashtme. Vetëm për qëllime arsimore, jo këshillë mjekësore. Licenca: MIT (shihni skedarin LICENSE).

## Historiku / Regjistri i ndryshimeve

- 1.2.6 — 2026-10-23: Çelësat e ruajtjes tani mbartin parashtesën e aplikacionit (`afrodisiace-fara-frontiere.lang`); të dhënat ekzistuese (gjuha) migrohen automatikisht gjatë nisjes, dhe kopjet e vjetra `.fff.json` mund të importohen ende. fff-kit 1.2.0: ruajtja pa parashtesë u korrigjua
- 1.2.4 — 2026-10-22: fff-kit 1.1.4: objektivat e prekjes dhe madhësia minimale e tekstit
- 1.2.3 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 përsëritje, mbrojtje kundër clickjacking
- 1.2.2 — 2026-10-22: Vulat, filtrat dhe legjenda tani përdorin tekst prej të paktën 12 px; lidhjet e fundfaqes me lartësi të paktën 24 px.

- 1.1.0 — 2026-10-14: Kopje rezervë dhe etiketim i të dhënave (fff-kit).
- 1.0.0 — 2026-10-12: versioni dhe data e përditësimit të fundit shfaqen në aplikacion
- **11 tetor 2026** (raundi 7) — seksion i ri „Ku të kontrolloni më tej“ me dy lidhje te faqe informacioni publik (NCCIH — Herbs at a Glance; NIH Office of Dietary Supplements — fact sheets), ekzistenca e të cilave u konfirmua me një kërkim në rrjet në tetor 2026; teksti thotë se fletët informuese nuk citojnë studime individuale. Nuk u shtua përmbajtje e re mjekësore; aplikacioni mbetet në një gjuhë të vetme (RO), sepse përkthimi i teksteve mbi provat/paralajmërimet do të sillte përmbajtje klinike të pakontrolluar. 0 gabime, axe 0 shkelje në 1280×800 dhe 360×740.
- **11 tetor 2026** — filtër sipas nivelit të provave, „Rivendos filtrat“, shkurtorja `/`, tema e errët, stili i shtypjes; CSP me hash skripti në vend të `'unsafe-inline'`. Nuk u shtua përmbajtje e re mjekësore; tekstet e zërave janë të pandryshuara.
- **11 tetor 2026** — rregullohet renditja e titujve (një `h2` i fshehur vizualisht „Ushqime dhe bimë“ shfaqej para kartave, dhe nëntitujt „Si funksionon në të vërtetë?“ janë `h3` në vend të `h4`, pa ndryshim të dukshëm); axe-core: 0 shkelje në 1280×800 dhe 360×740; u verifikua që filtri i kërkimit funksionon. Përmbajtja (nivelet e provave) nuk u modifikua; aplikacioni nuk ka numër versioni.
