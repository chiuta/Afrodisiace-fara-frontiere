# Afrodisiace fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.1.3 · **Son güncelleme:** 2026-11-22

**Durum:** kararlı · **Çevrimdışı:** tam (ağ isteği yok)

Arayüz dilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Geleneksel olarak arzuyla ilişkilendirilen 22 yiyecek ve bitkiden oluşan, her maddede kanıt düzeyinin belirtildiği kültürel ve botanik bir derleme. Tek bir HTML dosyası, çevrimdışı.

**Canlı:** https://chiuta.github.io/Afrodisiace-fara-frontiere/

![Ekran görüntüsü](screenshot.en.png)

## Nedir

Eğitici ve kültürel bir rehber: 22 madde (10'u ikisi için, 6'sı erkekler için, 6'sı kadınlar için); her birinde kısa bir hikâye/gelenek ve bir kanıt mührü bulunur: "Gelenek", "Ön bulgu" veya "Bazı çalışmalar". Hiçbir düzey "etkili olduğu kanıtlanmış" anlamına gelmez. Tıbbi tavsiye değildir.

## Özellikler

- Hedef kitleye göre süzülebilen 22 maddelik liste (Tümü / İkisi için / Erkekler için / Kadınlar için).
- Kanıt düzeyine göre ek bir süzgeç (Gelenek / Ön bulgu / Bazı çalışmalar); hedef kitle ve aramayla birleştirilebilir; sonuç yokken bir "Süzgeçleri sıfırla" düğmesi; `/` tuşu imleci arama kutusuna taşır.
- Otomatik koyu tema (`prefers-color-scheme: dark`) ve bir yazdırma stili (denetimler ve üretici olmadan).
- Adlarda ve açıklamalarda arama; aksan işaretlerine ve büyük/küçük harfe duyarsız (ör. "sofran", "Șofranul" sözcüğünü bulur).
- "Gerçekte nasıl işler?" (öne sürülen mekanizmalar, çekinceleriyle) ve "Yiyeceklerin ötesinde" (uyku, egzersiz, stres, alkol, ilişki) bölümleri.
- "Romantik akşam üreteci": tedavi olarak değil, mutfak fikri olarak rastgele 3 madde seçer (Fisher–Yates karıştırması).
- Listenin üstünde görünür bir uyarı notu ve sonunda ayrıntılı bir not (ilaç etkileşimleri, hamilelik, tıbbi nedenler).

## Kullanım kılavuzu

1. Listenin üstündeki "Eğitim amaçlıdır, tıbbi tavsiye değildir" notunu okuyun.
2. Süzgeç düğmeleriyle hedef kitleyi seçin veya arama kutusuna yazın.
3. Her maddenin mührünü (açıklama listenin üstündedir) ve metnini okuyun.
4. İsteğe bağlı: üç rastgele fikir için "Beni şaşırt" düğmesine basın.
5. Herhangi bir takviye almadan önce "Önemli not"u okuyun ve doktorunuzla veya eczacınızla konuşun.

## Gizlilik ve ağ

- `localStorage`, `sessionStorage`, IndexedDB veya çerez kullanmaz.
- Ağ çağrısı yapmaz ve harici kaynak yüklemez; harici bağlantı içermez. Sayfanın CSP ilkesi harici bağlantıları yasaklar ve yalnızca sayfanın kendi betiğine, karma (hash) ile izin verir (betikler için `'unsafe-inline'` yoktur).
- Hiçbir tarayıcı izni istemez.

## Sınırlar ve uyarılar

- **Eğitici ve kültürel içerik, tıbbi tavsiye değildir.** Gelenekleri ve inançları anlatır; listedeki herhangi bir yiyeceğin veya bitkinin arzu ya da cinsel işlev sorunlarını tedavi ettiğine dair sağlam bir bilimsel kanıt yoktur.
- Tıbbi başvuruyu geciktirmeyin ve reçete edilmiş bir tedavinin yerine kullanmayın. Süren veya ani başlayan sorunların tıbbi nedenleri olabilir.
- Bitkisel takviyeler ilaçlarla etkileşebilir ve ilaçlar gibi denetlenmez; hamilelik/emzirme döneminde tıbbi onay olmadan kaçının.
- Metinler yazar tarafından kaleme alınmış editoryal özetlerdir; çalışmalara ilişkin ifadeler genel niteliktedir, kaynakçası yoktur ve bu depoda birincil kaynaklarla sistematik olarak karşılaştırılmamıştır.
- Rehber yetişkinler içindir.

## Yerel / çevrimdışı kullanım

`index.html` dosyasını indirin ve bir tarayıcıda açın; internet gerektirmez.

## Güvenlik uyarıları (2026-10-27)

Genel notun ardından yeni, görünür bir "Özel güvenlik uyarıları" bloğu (8 dil) yer alır: kantaridin ("İspanyol sineği"; Karras et al., *Am J Emerg Med* 1996;14(5):478-483; Moed, Shwayder, Chang, *Arch Dermatol* 2001;137(10):1357-1360), yohimbin/yohimbe (NCCIH), kurbağa zehri ürünleri (CDC, *MMWR* 1995;44(46):853-855), beyan edilmemiş sildenafil/tadalafil içeren takviyeler (FDA kamuya duyurular; nitrat riski) ve bir acil durum hattı. "Geleneksel"in "güvenli" anlamına gelmediğini belirtir ve herhangi bir tehlikeli madde için **hazırlama talimatı veya doz vermez**.

### Kaynak kontrolü (2026-10-27, 2.0.2)

- **Doğrulandı**: Moed, Shwayder & Chang, "Cantharidin Revisited: A Blistering Defense of an Ancient Medicine", *Arch Dermatol* 2001;137(10):1357-1360 (JAMA Network sayfası); CDC, MMWR 24 Kasım 1995, cilt 44, sayı 46, "Deaths Associated with a Purported Aphrodisiac - New York City, February 1993-May 1995" (CDC sayfası: s. 853'te başlar); NCCIH "Yohimbe: Usefulness and Safety" (Mayıs 2025'te güncellendi: düzensiz kalp atışı, tansiyon sorunları, kalp krizleri ve nöbetlerle ilişkilendirilir; MAO inhibitörleri ve trisiklik antidepresanlarla birlikte kullanılmamalıdır; birçok ülkede kısıtlanmış veya yasaklanmıştır; herhangi bir durumda işe yaradığını söylemek için "yeterli araştırma yok"); FDA "Public Notification: SexRx Contains Hidden Drug Ingredients" (başlık ve adres doğrulandı). Tarihler ve adresler uygulama içi metinlere eklendi.
- **Doğrulanmadı**: MMWR raporunun bitiş sayfası `855` (CDC sayfası yalnızca başlangıç sayfasını gösterir) ve Karras et al. 1996 (bu turda yeniden kontrol edilmedi).

## Lisans

MIT — LICENSE dosyasına bakın.

## Yazar

Alexio — Alexandru-Ionuț Chiuță, iletişim: alexio@trom.tf

## Özet

Geleneksel olarak arzuyla ilişkilendirilen 22 yiyecek ve otu kapsayan, Romence, tek dosyalı, çevrimdışı bir derleme. Her madde bir kanıt rozeti taşır (gelenek / ön bulgu / bazı küçük çalışmalar); hiçbiri kanıtlanmış olarak sunulmaz. Arama aksan işaretlerini yok sayar, rastgele seçici bir Fisher–Yates karıştırması kullanır ve listenin üstünde bir tıbbi sorumluluk reddi başlığı gösterilir. Depolama yok, ağ çağrısı yok, harici kaynak yok. Yalnızca eğitim amaçlıdır, tıbbi tavsiye değildir. Lisans: MIT (LICENSE dosyasına bakın).

## Geçmiş / Değişiklik günlüğü

- 1.2.6 — 2026-10-23: Depolama anahtarları artık uygulama önekini taşır (`afrodisiace-fara-frontiere.lang`); mevcut veriler (dil) başlangıçta otomatik olarak taşınır ve eski `.fff.json` kopyaları hâlâ içe aktarılabilir. fff-kit 1.2.0: öneksiz depolama düzeltildi
- 1.2.4 — 2026-10-22: fff-kit 1.1.4: dokunma hedefleri ve asgari metin boyutu
- 1.2.3 — 2026-10-22: fff-kit 1.1.2: 600.000 yinelemeli PBKDF2, clickjacking koruması
- 1.2.2 — 2026-10-22: Mühürler, süzgeçler ve açıklama artık en az 12 px metin kullanır; alt bilgi bağlantıları en az 24 px yüksekliktedir.

- 1.1.0 — 2026-10-14: Yedekleme ve veri etiketleme (fff-kit).
- 1.0.0 — 2026-10-12: sürüm ve son güncelleme tarihi uygulamada gösterilir
- **11 Ekim 2026** (7. tur) — kamuya açık bilgi sayfalarına iki bağlantı içeren yeni "Sonra nereden kontrol edilir" bölümü (NCCIH — Herbs at a Glance; NIH Office of Dietary Supplements — fact sheets); varlıkları Ekim 2026'da bir web aramasıyla doğrulandı; metin, bilgi sayfalarının tek tek çalışmalara atıf yapmadığını belirtir. Yeni tıbbi içerik eklenmedi; uygulama tek dilde (RO) kalır, çünkü kanıt/uyarı metinlerini çevirmek doğrulanmamış klinik içerik getirirdi. 0 hata, axe 0 ihlal (1280×800 ve 360×740).
- **11 Ekim 2026** — kanıt düzeyine göre süzgeç, "Süzgeçleri sıfırla", `/` kısayolu, koyu tema, yazdırma stili; `'unsafe-inline'` yerine betik karmalı CSP. Yeni tıbbi içerik eklenmedi; madde metinleri değişmedi.
- **11 Ekim 2026** — başlık sırası düzeltildi (kartlardan önce görsel olarak gizlenmiş bir `h2` "Yiyecekler ve bitkiler" görünüyordu ve "Gerçekte nasıl işler?" alt başlıkları `h4` yerine `h3` oldu; görünür bir değişiklik yok); axe-core: 1280×800 ve 360×740'ta 0 ihlal; arama süzgecinin çalıştığı doğrulandı. İçerik (kanıt düzeyleri) değiştirilmedi; uygulamanın sürüm numarası yoktu.
