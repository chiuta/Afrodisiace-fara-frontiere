# Afrodisiace fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 2.1.3 · **Naposledy aktualizované:** 2026-11-22

**Stav:** stabilná · **Offline:** úplne (žiadne sieťové požiadavky)

Jazyky rozhrania: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Kultúrny a botanický súbor 22 potravín a rastlín tradične spájaných s túžbou, pričom pri každom hesle je vyznačená úroveň dôkazov. Jediný súbor HTML, offline.

**Naživo:** https://chiuta.github.io/Afrodisiace-fara-frontiere/

![Snímka obrazovky](screenshot.en.png)

## Čo to je

Vzdelávací a kultúrny sprievodca: 22 hesiel (10 pre oboch, 6 pre mužov, 6 pre ženy), každé s krátkym príbehom/tradíciou a pečaťou dôkazov: „Tradícia“, „Predbežné“ alebo „Niektoré štúdie“. Žiadna úroveň neznamená „preukázaná účinnosť“. Nejde o lekárske poradenstvo.

## Funkcie

- Zoznam 22 hesiel, ktorý možno filtrovať podľa publika (Všetky / Pre oboch / Pre mužov / Pre ženy).
- Ďalší filter podľa úrovne dôkazov (Tradícia / Predbežné / Niektoré štúdie), kombinovateľný s publikom a vyhľadávaním; tlačidlo „Obnoviť filtre“, keď nie sú žiadne výsledky; klávesom `/` sa kurzor presunie do vyhľadávacieho poľa.
- Automatická tmavá téma (`prefers-color-scheme: dark`) a tlačový štýl (bez ovládacích prvkov a generátora).
- Vyhľadávanie v názvoch a opisoch, nerozlišuje diakritiku ani veľké a malé písmená (napr. „sofran“ nájde „Șofranul“).
- Sekcie „Ako to vlastne funguje?“ (uvádzané mechanizmy, s výhradami) a „Za hranicami potravín“ (spánok, pohyb, stres, alkohol, vzťah).
- „Generátor romantického večera“: náhodne vyberie 3 heslá (Fisherovo–Yatesovo zamiešanie) ako kulinárske nápady, nie ako liečbu.
- Viditeľná upozorňujúca poznámka nad zoznamom a podrobná poznámka na konci (liekové interakcie, tehotenstvo, zdravotné príčiny).

## Používateľská príručka

1. Prečítajte si poznámku „Vzdelávacie, nie lekárske poradenstvo“ nad zoznamom.
2. Vyberte publikum tlačidlami filtra alebo píšte do vyhľadávacieho poľa.
3. Prečítajte si pečať každého hesla (legenda je nad zoznamom) a jeho text.
4. Voliteľné: stlačte „Prekvap ma“ pre tri náhodné nápady.
5. Pred užívaním akéhokoľvek doplnku si prečítajte „Dôležitá poznámka“ a poraďte sa s lekárom alebo lekárnikom.

## Súkromie a sieť

- Nepoužíva `localStorage`, `sessionStorage`, IndexedDB ani cookies.
- Nevykonáva žiadne sieťové volania a nenačítava žiadne externé zdroje; neobsahuje externé odkazy. Politika CSP stránky zakazuje externé pripojenia a povoľuje iba vlastný skript stránky, podľa hašu (bez `'unsafe-inline'` pre skripty).
- Nepýta žiadne povolenia prehliadača.

## Obmedzenia a upozornenia

- **Vzdelávací a kultúrny obsah, nie lekárske poradenstvo.** Opisuje tradície a presvedčenia; neexistujú pevné vedecké dôkazy, že niektorá potravina alebo rastlina zo zoznamu lieči problémy s túžbou alebo sexuálnou funkciou.
- Neodkladajte lekársku konzultáciu a nenahrádzajte predpísanú liečbu. Pretrvávajúce alebo náhle problémy môžu mať zdravotné príčiny.
- Bylinné doplnky môžu interagovať s liekmi a nie sú kontrolované ako lieky; počas tehotenstva/dojčenia sa im bez súhlasu lekára vyhnite.
- Texty sú redakčné zhrnutia napísané autorom; tvrdenia o štúdiách sú všeobecné, bez bibliografických odkazov, a v tomto repozitári neboli systematicky overené voči primárnym zdrojom.
- Sprievodca je určený dospelým.

## Lokálne použitie / offline

Stiahnite si `index.html` a otvorte ho v prehliadači; nepotrebuje internet.

## Bezpečnostné upozornenia (2026-10-27)

Nový viditeľný blok „Špecifické bezpečnostné upozornenia“ (8 jazykov) nasleduje po všeobecnej poznámke: kantaridín („španielska muška“; Karras et al., *Am J Emerg Med* 1996;14(5):478-483; Moed, Shwayder, Chang, *Arch Dermatol* 2001;137(10):1357-1360), yohimbín/yohimbe (NCCIH), výrobky z ropušieho jedu (CDC, *MMWR* 1995;44(46):853-855), doplnky s nedeklarovaným sildenafilom/tadalafilom (verejné oznámenia FDA; riziko pri nitrátoch), plus núdzová linka. Uvádza sa v ňom, že „tradičné“ neznamená bezpečné, a pri žiadnej nebezpečnej látke neposkytuje **žiadne návody na prípravu ani dávky**.

### Kontrola zdrojov (2026-10-27, 2.0.2)

- **Potvrdené**: Moed, Shwayder & Chang, „Cantharidin Revisited: A Blistering Defense of an Ancient Medicine“, *Arch Dermatol* 2001;137(10):1357-1360 (stránka JAMA Network); CDC, MMWR 24. novembra 1995, zv. 44, č. 46, „Deaths Associated with a Purported Aphrodisiac - New York City, February 1993-May 1995“ (stránka CDC: začína na s. 853); NCCIH „Yohimbe: Usefulness and Safety“ (aktualizované v máji 2025: spája sa s nepravidelným tepom srdca, problémami s krvným tlakom, srdcovými infarktmi a záchvatmi; vyhnúť sa pri inhibítoroch MAO a tricyklických antidepresívach; v mnohých krajinách obmedzené alebo zakázané; „nedostatok výskumu“ na tvrdenie, že pomáha pri akomkoľvek ochorení); FDA „Public Notification: SexRx Contains Hidden Drug Ingredients“ (potvrdený názov a adresa). Dátumy a adresy boli doplnené do textov v aplikácii.
- **Nepotvrdené**: záverečná strana `855` správy MMWR (stránka CDC uvádza iba začiatočnú stranu) a Karras et al. 1996 (v tomto kole znova neoverené).

## Licencia

MIT — pozri súbor LICENSE.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Zhrnutie

Jednosúborový offline súbor v rumunčine o 22 potravinách a bylinách tradične spájaných s túžbou. Každé heslo nesie odznak dôkazov (tradícia / predbežné / niektoré malé štúdie); žiadne nie je prezentované ako preukázané. Vyhľadávanie ignoruje diakritiku, náhodný výber používa Fisherovo–Yatesovo zamiešanie a nad zoznamom sa zobrazuje banner s lekárskym vylúčením zodpovednosti. Žiadne ukladanie, žiadne sieťové volania, žiadne externé zdroje. Iba na vzdelávacie účely, nie lekárske poradenstvo. Licencia: MIT (pozri súbor LICENSE).

## História / Zoznam zmien

- 1.2.6 — 2026-10-23: Kľúče úložiska teraz nesú predponu aplikácie (`afrodisiace-fara-frontiere.lang`); existujúce údaje (jazyk) sa pri spustení automaticky migrujú a staré kópie `.fff.json` možno stále importovať. fff-kit 1.2.0: opravené úložisko bez predpony
- 1.2.4 — 2026-10-22: fff-kit 1.1.4: dotykové plochy a minimálna veľkosť textu
- 1.2.3 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 iterácií, ochrana proti clickjackingu
- 1.2.2 — 2026-10-22: Pečate, filtre a legenda teraz používajú text s veľkosťou aspoň 12 px; odkazy v pätičke s výškou aspoň 24 px.

- 1.1.0 — 2026-10-14: Zálohovanie a označovanie údajov (fff-kit).
- 1.0.0 — 2026-10-12: v aplikácii sa zobrazuje verzia a dátum poslednej aktualizácie
- **11. októbra 2026** (kolo 7) — nová sekcia „Kde si to overiť ďalej“ s dvoma odkazmi na stránky verejných informácií (NCCIH — Herbs at a Glance; NIH Office of Dietary Supplements — fact sheets), ktorých existencia bola potvrdená webovým vyhľadávaním v októbri 2026; text uvádza, že informačné listy necitujú jednotlivé štúdie. Nebol pridaný žiadny nový lekársky obsah; aplikácia zostáva v jednom jazyku (RO), pretože preklad textov o dôkazoch/upozorneniach by priniesol neoverený klinický obsah. 0 chýb, axe 0 porušení pri 1280×800 a 360×740.
- **11. októbra 2026** — filter podľa úrovne dôkazov, „Obnoviť filtre“, skratka `/`, tmavá téma, tlačový štýl; CSP s hašom skriptu namiesto `'unsafe-inline'`. Nebol pridaný žiadny nový lekársky obsah; texty hesiel sú nezmenené.
- **11. októbra 2026** — opravené poradie nadpisov (vizuálne skrytý `h2` „Potraviny a rastliny“ sa objavoval pred kartami a podnadpisy „Ako to vlastne funguje?“ sú `h3` namiesto `h4`, bez viditeľnej zmeny); axe-core: 0 porušení pri 1280×800 a 360×740; overené, že vyhľadávací filter funguje. Obsah (úrovne dôkazov) nebol upravený; aplikácia nemá číslo verzie.
