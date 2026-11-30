# Afrodisiace fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Wersja:** 2.1.3 · **Ostatnia aktualizacja:** 2026-11-22

**Status:** stabilna · **Offline:** pełny (bez żądań sieciowych)

Języki interfejsu: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Kulturowe i botaniczne kompendium 22 pokarmów i roślin tradycyjnie kojarzonych z pożądaniem, z oznaczonym poziomem dowodów przy każdym haśle. Pojedynczy plik HTML, offline.

**Na żywo:** https://chiuta.github.io/Afrodisiace-fara-frontiere/

![Zrzut ekranu](screenshot.en.png)

## Czym jest

Edukacyjny i kulturowy przewodnik: 22 hasła (10 dla obojga, 6 dla mężczyzn, 6 dla kobiet), każde z krótką historią/tradycją i pieczęcią dowodów: „Tradycja”, „Wstępne” lub „Niektóre badania”. Brak poziomu nie oznacza „udowodnionej skuteczności”. To nie jest porada medyczna.

## Funkcje

- Lista 22 haseł, filtrowana według odbiorców (Wszystkie / Dla obojga / Dla mężczyzn / Dla kobiet).
- Dodatkowy filtr według poziomu dowodów (Tradycja / Wstępne / Niektóre badania), który można łączyć z odbiorcami i wyszukiwaniem; przycisk „Resetuj filtry”, gdy nie ma wyników; klawisz `/` przenosi kursor do pola wyszukiwania.
- Automatyczny ciemny motyw (`prefers-color-scheme: dark`) i styl do druku (bez elementów sterujących i generatora).
- Wyszukiwanie w nazwach i opisach, niewrażliwe na znaki diakrytyczne i wielkość liter (np. „sofran” znajduje „Șofranul”).
- Sekcje „Jak to właściwie działa?” (przywoływane mechanizmy, z zastrzeżeniami) i „Poza pokarmami” (sen, ruch, stres, alkohol, relacja).
- „Generator romantycznego wieczoru”: losuje 3 hasła (tasowanie Fishera–Yatesa) jako pomysły kulinarne, nie jako leczenie.
- Widoczna uwaga ostrzegawcza nad listą i szczegółowa uwaga na końcu (interakcje z lekami, ciąża, przyczyny medyczne).

## Przewodnik użytkownika

1. Przeczytaj uwagę „Edukacyjne, nie porada medyczna” nad listą.
2. Wybierz odbiorców przyciskami filtra lub wpisz coś w polu wyszukiwania.
3. Przeczytaj pieczęć każdego hasła (legenda jest nad listą) i jego tekst.
4. Opcjonalnie: naciśnij „Zaskocz mnie”, aby otrzymać trzy losowe pomysły.
5. Przed zażyciem jakiegokolwiek suplementu przeczytaj „Ważna uwaga” i porozmawiaj z lekarzem lub farmaceutą.

## Prywatność i sieć

- Nie używa `localStorage`, `sessionStorage`, IndexedDB ani plików cookie.
- Nie wykonuje żadnych wywołań sieciowych i nie ładuje zasobów zewnętrznych; nie zawiera zewnętrznych odnośników. Polityka CSP strony zabrania połączeń zewnętrznych i zezwala tylko na własny skrypt strony, według skrótu (bez `'unsafe-inline'` dla skryptów).
- Nie prosi o żadne uprawnienia przeglądarki.

## Ograniczenia i ostrzeżenia

- **Treści edukacyjne i kulturowe, nie porada medyczna.** Opisuje tradycje i przekonania; nie ma solidnych dowodów naukowych, że jakikolwiek pokarm lub roślina z listy leczy problemy z pożądaniem lub funkcją seksualną.
- Nie odkładaj konsultacji lekarskiej i nie zastępuj przepisanego leczenia. Uporczywe lub nagłe problemy mogą mieć przyczyny medyczne.
- Suplementy ziołowe mogą wchodzić w interakcje z lekami i nie są kontrolowane jak leki; unikaj ich w ciąży/podczas karmienia piersią bez zgody lekarza.
- Teksty są redakcyjnymi streszczeniami napisanymi przez autora; stwierdzenia o badaniach są ogólne, bez odniesień bibliograficznych, i nie zostały w tym repozytorium systematycznie sprawdzone ze źródłami pierwotnymi.
- Przewodnik jest przeznaczony dla dorosłych.

## Użycie lokalne / offline

Pobierz `index.html` i otwórz go w przeglądarce; nie potrzebuje internetu.

## Ostrzeżenia dotyczące bezpieczeństwa (2026-10-27)

Nowy widoczny blok „Szczegółowe ostrzeżenia dotyczące bezpieczeństwa” (8 języków) następuje po uwadze ogólnej: kantarydyna („hiszpańska mucha”; Karras et al., *Am J Emerg Med* 1996;14(5):478-483; Moed, Shwayder, Chang, *Arch Dermatol* 2001;137(10):1357-1360), johimbina/johimbe (NCCIH), produkty z jadu ropuchy (CDC, *MMWR* 1995;44(46):853-855), suplementy z niedeklarowanym sildenafilem/tadalafilem (publiczne komunikaty FDA; ryzyko w przypadku azotanów), a także linia alarmowa. Stwierdza, że „tradycyjne” nie znaczy bezpieczne, i nie podaje **żadnych instrukcji przygotowania ani dawek** dla żadnej niebezpiecznej substancji.

### Sprawdzenie źródeł (2026-10-27, 2.0.2)

- **Potwierdzone**: Moed, Shwayder & Chang, „Cantharidin Revisited: A Blistering Defense of an Ancient Medicine”, *Arch Dermatol* 2001;137(10):1357-1360 (strona JAMA Network); CDC, MMWR 24 listopada 1995, t. 44, nr 46, „Deaths Associated with a Purported Aphrodisiac - New York City, February 1993-May 1995” (strona CDC: zaczyna się na s. 853); NCCIH „Yohimbe: Usefulness and Safety” (zaktualizowano w maju 2025: wiązana z nieregularnym biciem serca, problemami z ciśnieniem krwi, zawałami serca i drgawkami; unikać z inhibitorami MAO i trójpierścieniowymi lekami przeciwdepresyjnymi; ograniczona lub zakazana w wielu krajach; „za mało badań”, by stwierdzić, że pomaga w jakimkolwiek schorzeniu); FDA „Public Notification: SexRx Contains Hidden Drug Ingredients” (potwierdzono tytuł i adres). Daty i adresy dodano do tekstów w aplikacji.
- **Niepotwierdzone**: strona końcowa `855` raportu MMWR (strona CDC podaje tylko stronę początkową) oraz Karras et al. 1996 (nie sprawdzono ponownie w tej rundzie).

## Licencja

MIT — zob. plik LICENSE.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Podsumowanie

Jednoplikowe, offline'owe rumuńskojęzyczne kompendium 22 pokarmów i ziół tradycyjnie kojarzonych z pożądaniem. Każde hasło ma odznakę dowodów (tradycja / wstępne / niektóre małe badania); żadne nie jest przedstawiane jako udowodnione. Wyszukiwanie ignoruje znaki diakrytyczne, losowy wybór używa tasowania Fishera–Yatesa, a nad listą wyświetlany jest baner z zastrzeżeniem medycznym. Brak przechowywania danych, brak wywołań sieciowych, brak zasobów zewnętrznych. Wyłącznie edukacyjne, nie porada medyczna. Licencja: MIT (zob. plik LICENSE).

## Historia / Dziennik zmian

- 1.2.6 — 2026-10-23: Klucze magazynu mają teraz prefiks aplikacji (`afrodisiace-fara-frontiere.lang`); istniejące dane (język) są automatycznie migrowane przy uruchomieniu, a stare kopie `.fff.json` nadal można zaimportować. fff-kit 1.2.0: naprawiono magazyn bez prefiksu
- 1.2.4 — 2026-10-22: fff-kit 1.1.4: cele dotykowe i minimalny rozmiar tekstu
- 1.2.3 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 iteracji, ochrona przed clickjackingiem
- 1.2.2 — 2026-10-22: Pieczęcie, filtry i legenda używają teraz tekstu o rozmiarze co najmniej 12 px; odnośniki w stopce o wysokości co najmniej 24 px.

- 1.1.0 — 2026-10-14: Kopia zapasowa i oznaczanie danych (fff-kit).
- 1.0.0 — 2026-10-12: w aplikacji wyświetlana jest wersja i data ostatniej aktualizacji
- **11 października 2026** (runda 7) — nowa sekcja „Gdzie sprawdzić dalej” z dwoma odnośnikami do stron z informacjami publicznymi (NCCIH — Herbs at a Glance; NIH Office of Dietary Supplements — fact sheets), których istnienie potwierdzono wyszukiwaniem w sieci w październiku 2026; tekst stwierdza, że karty informacyjne nie cytują poszczególnych badań. Nie dodano żadnych nowych treści medycznych; aplikacja pozostaje w jednym języku (RO), ponieważ tłumaczenie tekstów o dowodach/ostrzeżeniach wprowadziłoby niezweryfikowane treści kliniczne. 0 błędów, axe 0 naruszeń przy 1280×800 i 360×740.
- **11 października 2026** — filtr według poziomu dowodów, „Resetuj filtry”, skrót `/`, ciemny motyw, styl do druku; CSP ze skrótem skryptu zamiast `'unsafe-inline'`. Nie dodano żadnych nowych treści medycznych; teksty haseł są niezmienione.
- **11 października 2026** — poprawiono kolejność nagłówków (wizualnie ukryty `h2` „Pokarmy i rośliny” pojawiał się przed kartami, a podnagłówki „Jak to właściwie działa?” to `h3` zamiast `h4`, bez widocznej zmiany); axe-core: 0 naruszeń przy 1280×800 i 360×740; sprawdzono, że filtr wyszukiwania działa. Treść (poziomy dowodów) nie została zmodyfikowana; aplikacja nie ma numeru wersji.
