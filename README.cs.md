# Afrodisiace fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verze:** 2.1.3 · **Naposledy aktualizováno:** 2026-11-22

**Stav:** stabilní · **Offline:** úplně (žádné síťové požadavky)

Jazyky rozhraní: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Kulturní a botanický soubor 22 potravin a rostlin tradičně spojovaných s touhou, s vyznačenou úrovní důkazů u každého hesla. Jediný soubor HTML, offline.

**Živě:** https://chiuta.github.io/Afrodisiace-fara-frontiere/

![Snímek obrazovky](screenshot.en.png)

## Co to je

Vzdělávací a kulturní průvodce: 22 hesel (10 pro oba, 6 pro muže, 6 pro ženy), každé s krátkým příběhem/tradicí a pečetí důkazů: „Tradice“, „Předběžné“ nebo „Některé studie“. Žádná úroveň neznamená „prokázaná účinnost“. Nejde o lékařskou radu.

## Funkce

- Seznam 22 hesel, který lze filtrovat podle publika (Všechny / Pro oba / Pro muže / Pro ženy).
- Další filtr podle úrovně důkazů (Tradice / Předběžné / Některé studie), kombinovatelný s publikem a vyhledáváním; tlačítko „Obnovit filtry“, když nejsou žádné výsledky; klávesa `/` přesune kurzor do vyhledávacího pole.
- Automatický tmavý motiv (`prefers-color-scheme: dark`) a tiskový styl (bez ovládacích prvků a generátoru).
- Vyhledávání v názvech a popisech, nerozlišuje diakritiku ani velká a malá písmena (např. „sofran“ najde „Șofranul“).
- Sekce „Jak to vlastně funguje?“ (uváděné mechanismy, s výhradami) a „Mimo potraviny“ (spánek, pohyb, stres, alkohol, vztah).
- „Generátor romantického večera“: náhodně vybere 3 hesla (Fisherovo–Yatesovo zamíchání) jako kulinářské nápady, nikoli jako léčbu.
- Viditelná upozorňující poznámka nad seznamem a podrobná poznámka na konci (lékové interakce, těhotenství, zdravotní příčiny).

## Uživatelská příručka

1. Přečtěte si poznámku „Vzdělávací, nikoli lékařská rada“ nad seznamem.
2. Vyberte publikum tlačítky filtru nebo pište do vyhledávacího pole.
3. Přečtěte si pečeť každého hesla (legenda je nad seznamem) a jeho text.
4. Volitelně: stiskněte „Překvap mě“ pro tři náhodné nápady.
5. Před užíváním jakéhokoli doplňku si přečtěte „Důležitá poznámka“ a poraďte se s lékařem nebo lékárníkem.

## Soukromí a síť

- Nepoužívá `localStorage`, `sessionStorage`, IndexedDB ani cookies.
- Neprovádí žádná síťová volání a nenačítá žádné externí zdroje; neobsahuje externí odkazy. Politika CSP stránky zakazuje externí připojení a povoluje pouze vlastní skript stránky, podle haše (bez `'unsafe-inline'` pro skripty).
- Nevyžaduje žádná oprávnění prohlížeče.

## Omezení a upozornění

- **Vzdělávací a kulturní obsah, nikoli lékařská rada.** Popisuje tradice a přesvědčení; neexistují pevné vědecké důkazy, že některá potravina nebo rostlina ze seznamu léčí problémy s touhou nebo sexuální funkcí.
- Neodkládejte lékařskou konzultaci a nenahrazujte předepsanou léčbu. Přetrvávající nebo náhlé potíže mohou mít zdravotní příčiny.
- Bylinné doplňky mohou interagovat s léky a nejsou kontrolovány jako léky; během těhotenství/kojení se jim bez souhlasu lékaře vyhněte.
- Texty jsou redakční shrnutí napsaná autorem; tvrzení o studiích jsou obecná, bez bibliografických odkazů, a v tomto repozitáři nebyla systematicky ověřena vůči primárním zdrojům.
- Průvodce je určen dospělým.

## Lokální použití / offline

Stáhněte si `index.html` a otevřete jej v prohlížeči; nepotřebuje internet.

## Bezpečnostní upozornění (2026-10-27)

Nový viditelný blok „Specifická bezpečnostní upozornění“ (8 jazyků) následuje po obecné poznámce: kantaridin („španělská moucha“; Karras et al., *Am J Emerg Med* 1996;14(5):478-483; Moed, Shwayder, Chang, *Arch Dermatol* 2001;137(10):1357-1360), yohimbin/yohimbe (NCCIH), přípravky z ropuší jedu (CDC, *MMWR* 1995;44(46):853-855), doplňky s nedeklarovaným sildenafilem/tadalafilem (veřejná oznámení FDA; riziko u nitrátů), plus tísňová linka. Uvádí, že „tradiční“ neznamená bezpečné, a u žádné nebezpečné látky neposkytuje **žádné návody k přípravě ani dávky**.

### Kontrola zdrojů (2026-10-27, 2.0.2)

- **Potvrzeno**: Moed, Shwayder & Chang, „Cantharidin Revisited: A Blistering Defense of an Ancient Medicine“, *Arch Dermatol* 2001;137(10):1357-1360 (stránka JAMA Network); CDC, MMWR 24. listopadu 1995, sv. 44, č. 46, „Deaths Associated with a Purported Aphrodisiac - New York City, February 1993-May 1995“ (stránka CDC: začíná na s. 853); NCCIH „Yohimbe: Usefulness and Safety“ (aktualizováno v květnu 2025: spojováno s nepravidelným tepem, problémy s krevním tlakem, srdečními infarkty a záchvaty; vyhnout se při inhibitorech MAO a tricyklických antidepresivech; v mnoha zemích omezeno nebo zakázáno; „nedostatek výzkumu“ k tvrzení, že pomáhá při jakémkoli stavu); FDA „Public Notification: SexRx Contains Hidden Drug Ingredients“ (potvrzen název a adresa). Data a adresy byly doplněny do textů v aplikaci.
- **Nepotvrzeno**: závěrečná strana `855` zprávy MMWR (stránka CDC uvádí pouze počáteční stranu) a Karras et al. 1996 (v tomto kole znovu neověřeno).

## Licence

MIT — viz soubor LICENSE.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Shrnutí

Jednosouborový offline soubor v rumunštině o 22 potravinách a bylinách tradičně spojovaných s touhou. Každé heslo nese odznak důkazů (tradice / předběžné / některé malé studie); žádné není prezentováno jako prokázané. Vyhledávání ignoruje diakritiku, náhodný výběr používá Fisherovo–Yatesovo zamíchání a nad seznamem se zobrazuje banner s lékařským prohlášením o vyloučení odpovědnosti. Žádné ukládání, žádná síťová volání, žádné externí zdroje. Pouze pro vzdělávací účely, nikoli lékařská rada. Licence: MIT (viz soubor LICENSE).

## Historie / Seznam změn

- 1.2.6 — 2026-10-23: Klíče úložiště nyní nesou předponu aplikace (`afrodisiace-fara-frontiere.lang`); stávající data (jazyk) se při spuštění automaticky migrují a staré kopie `.fff.json` lze stále importovat. fff-kit 1.2.0: opraveno úložiště bez předpony
- 1.2.4 — 2026-10-22: fff-kit 1.1.4: dotykové plochy a minimální velikost textu
- 1.2.3 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 iterací, ochrana proti clickjackingu
- 1.2.2 — 2026-10-22: Pečeti, filtry a legenda nyní používají text o velikosti alespoň 12 px; odkazy v patičce s výškou alespoň 24 px.

- 1.1.0 — 2026-10-14: Zálohování a označování dat (fff-kit).
- 1.0.0 — 2026-10-12: v aplikaci se zobrazuje verze a datum poslední aktualizace
- **11. října 2026** (kolo 7) — nová sekce „Kde si to ověřit dál“ se dvěma odkazy na stránky veřejných informací (NCCIH — Herbs at a Glance; NIH Office of Dietary Supplements — fact sheets), jejichž existence byla potvrzena webovým vyhledáváním v říjnu 2026; text uvádí, že informační listy necitují jednotlivé studie. Nebyl přidán žádný nový lékařský obsah; aplikace zůstává v jednom jazyce (RO), protože překlad textů o důkazech/upozorněních by přinesl neověřený klinický obsah. 0 chyb, axe 0 porušení při 1280×800 a 360×740.
- **11. října 2026** — filtr podle úrovně důkazů, „Obnovit filtry“, zkratka `/`, tmavý motiv, tiskový styl; CSP s hašem skriptu místo `'unsafe-inline'`. Nebyl přidán žádný nový lékařský obsah; texty hesel jsou beze změny.
- **11. října 2026** — opraveno pořadí nadpisů (vizuálně skrytý `h2` „Potraviny a rostliny“ se objevoval před kartami a podnadpisy „Jak to vlastně funguje?“ jsou `h3` místo `h4`, bez viditelné změny); axe-core: 0 porušení při 1280×800 a 360×740; ověřeno, že vyhledávací filtr funguje. Obsah (úrovně důkazů) nebyl upraven; aplikace nemá číslo verze.
