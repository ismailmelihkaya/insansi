# İnsansı

Yapay zekâ ile yazılmış Türkçe metni, söylediğini değiştirmeden insan yazmış gibi okunur hâle getiren bir agent skill'i. Claude Code, Codex, Cursor, Gemini CLI ve skill destekleyen her agent'ta çalışır.

İngilizce [Humanizer](https://github.com/blader/humanizer) skill'inden esinlenildi. Fark şu: Türkçe yapay zekâ metninin kendine özgü izleri var. "Umarım bu e-posta sizi iyi bulur", "bir sonraki seviyeye taşımak", "-mektedir" zincirleri, "ve"den önce virgül ya da "geniş bir ürün yelpazesine sahiptir" gibi. İnsansı bunları da yakalıyor. Ayrıca dilekçeden bakkal mesajına kadar meslek profilleriyle geliyor.

**Önce:**
> Günümüzün hızla değişen dünyasında e-ticaret her zamankinden daha önemli! 🚀 Küçük işletmelere özel kapsamlı ve yenilikçi e-ticaret sitesi çözümlerimizle işletmenizi bir sonraki seviyeye taşıyoruz. Ürünlerinizi ve stoğunuzu tek panelden yönetme imkânına sahip olacak, siparişlerinizi WhatsApp üzerinden anında alacaksınız. Bu sadece bir site değil, aynı zamanda büyümenizin anahtarı. Hızlı, güvenilir, ve bir hafta içinde teslim edilen hizmet anlayışımızla siz değerli müşterilerimizin yanındayız. Herhangi bir sorunuz olması durumunda bizimle iletişime geçmekten çekinmeyin!

**Sonra:**
> Küçük işletmeler için e-ticaret sitesi kuruyoruz. Ürünlerinizi ve stoğunuzu tek panelden yönetiyorsunuz, siparişler WhatsApp'ınıza düşüyor. Site bir hafta içinde teslim ediliyor. Sorunuz olursa bize yazın.

İnsansı insan okur için düzeltir. **Yapay zekâ dedektörlerini atlatmak için yapılmadı** ve dedektörlerin bunu yakalayıp yakalamayacağı konusunda hiçbir vaatte bulunmaz.

## En güçlü beş iz

1. **"X değil, Y":** "Bu sadece bir ürün değil, bir yaşam tarzı."
2. **Tek satırlık kapanışlar:** "İşte asıl fark bu." "Bunu bir düşünün."
3. **Derin görünen sözler:** "Özünde asıl mesele..."
4. **Konuya girmeden hazırlık:** "Gelin birlikte bakalım." "Peki ama neden?"
5. **Kimseyle tartışmak:** "Yanlış anlaşılmasın, şunu demiyorum ama..."

İnsansı toplam [26 kalıba](#26-kalıp) bakar.

## Meslek profilleri

Her mesleğin kendi dili ve kendi yapay zekâ izleri var. Dilekçede "arz ve talep ederim" iz değildir, gelenektir; esnaf mesajında "Değerli müşterimiz, geri bildiriminiz bizim için çok kıymetli" ise tam bir çağrı merkezi kokusudur. İnsansı metnin türünü anlayınca ilgili profili okur.

| Profil | Ne için | Öne çıkan kural |
|---|---|---|
| [Hukuk](profiller/hukuk.md) | Dilekçe, ihtarname, sözleşme, müvekkil yazışması | Karar künyelerine asla dokunmaz, yenisini uydurmaz; hepsini doğrulama listesine koyar. HMK m.119 unsurlarından eksik olanı söyler. |
| [Muhasebe](profiller/muhasebe.md) | Mükellef bilgilendirmesi, beyanname hatırlatması, mali rapor | Rakam, oran, tarih ve kanun maddesi harfiyen kalır; mevzuat uydurmaz. |
| [Pazarlama](profiller/pazarlama.md) | Reklam, ürün açıklaması, sosyal medya, "Hakkımızda" | Sıfatın yerine olgu koyar; kanıtsız "en iyi" iddialarını işaretler. |
| [Eğitim](profiller/egitim.md) | Veli mesajı, karne görüşü, duyuru, kurs tanıtımı | Öğrenciye dair bilgi uydurmaz; her karne görüşü için somut gözlem ister. |
| [Esnaf](profiller/esnaf.md) | Bakkal, peynirci, halıcı, lastikçi vb.: WhatsApp, Instagram, Google yorum cevabı | Kurumsal değil esnaf sesiyle yazar; esnafın vermediği indirim veya telafi sözünü eklemez. |
| [İş yazışması](profiller/is-yazismasi.md) | E-posta, LinkedIn, teklif, toplantı notu | E-postayı kararla başlatır; "Kolay gelsin", "İyi çalışmalar" gibi doğal kalıpları korur. |

Yeni bir meslek mi eklemek istiyorsunuz? [Katkı](#katkı) bölümüne bakın.

## Kurulum

Kurduktan sonra `/insansi` ile çalıştırın.

### Claude Code

```text
/plugin marketplace add ismailmelihkaya/insansi
/plugin install insansi@insansi
```

Eski sürümlerde: `npx skills add ismailmelihkaya/insansi --global --agent claude-code`

### Codex

```bash
npx skills add ismailmelihkaya/insansi --global --agent codex
```

### Claude.ai ve Claude Desktop

Bu repoyu ZIP olarak indirin (**Code → Download ZIP**) ve Ayarlar'dan skill olarak yükleyin.

### Diğer agent'lar

```bash
npx skills add ismailmelihkaya/insansi --global --agent '*'
```

Gemini CLI, GitHub Copilot, Windsurf ve Skills CLI'ın desteklediği diğer agent'lara kurar. Yalnızca o projeye kurmak için `--global` kısmını silin. Desteklenmeyen bir agent için `SKILL.md` dosyasını ve `profiller` klasörünü agent'ın skill klasörüne kopyalayın.

## Kullanım

```
/insansi

[metninizi buraya yapıştırın]
```

Ya da düz cümleyle:

```
Bu metni insansılaştır: [metin]
Bu dilekçeyi yapay zekâ kokusundan arındır: [metin]
docs/hakkimizda.md dosyasındaki yazıyı düzelt
```

### Kendi sesiniz

Sonucun sizin gibi durması için kendi yazınızdan örnek verin:

```
/insansi

Benim yazımdan bir örnek:
[kendi yazdığınız 2-3 paragraf]

Şimdi bunu düzelt:
[yapay zekâ metni]
```

İnsansı örneğin cümle uzunluğuna, kelime seçimine, noktalamasına ve hitabına (siz veya sen) uyar.

## Nasıl çalışır

Dil modeli her adımda en olası devamı seçer; bu yüzden en geniş okur kitlesine uyan genel cümleyi kurar. İnsan tek bir okur için yazar. İnsansı'nın aradığı her iz bu varsayılan seçimin bir biçimi: bilgi yerine önem sinyali veren cümle, kurala bağlı ritim, İngilizceden çevrilmiş deyim, sıradan bilgiyi dönüm noktası gibi gösteren şişirme, sohbetten kalan cümleler.

İnsansı önce varsa meslek profilini seçer. Sonra izleri işaretler, bir taslak yazar, taslağı kalıplara ve orijinaldeki her rakama, isme, tarihe karşı kontrol eder, son hâli yazar. Metin genel kalıyorsa bilgi uydurmaz; eksik bilgiyi sorar ya da daha sade bir cümle kurar.

Yapıştırılan metinde ilk yeniden yazımı, sağ çıkan izleri ve son hâli gösterir. Dosya verildiğinde yalnızca düzyazıyı değiştirir; koda, verilere ve bağlantılara dokunmaz. WhatsApp mesajı, şikâyet ve öfkeli yorum gibi gündelik metinler genellikle zaten insan yazısıdır; ilgisiz iki iz bir arada olmadıkça dokunmaz.

## 26 kalıp

Kalıplar güçlüden zayıfa sıralı. İlk beşi tek görüldüğünde düzeltilir. *Tek başına zayıf* olanlar için aynı bölümde başka izler de olmalı.

### A. Söylemek yerine sahnelemek

| # | Kalıp | Önce | Sonra |
|---|---|---|---|
| 1 | **"X değil, Y" karşıtlığı** | "Sadece bir uygulama değil, bir yaşam tarzı" | Noktayı doğrudan söyle |
| 2 | **Tek satırlık kapanışlar ve dramatik parçalar** | "İşte asıl fark bu." "Kâğıt yok. Kuyruk yok." | Tekrarlayan kapanışı sil, parçaları somut bir cümlede birleştir |
| 3 | **Derin görünen sözler** | "Özünde mesele...", "Güvenin anahtarı..." | Sözü somut iddiayla değiştir |
| 4 | **Konuya girmeden önce hazırlık** | "Günümüzün hızla değişen dünyasında", "Gelin birlikte bakalım" | Hazırlığı sil, noktayı söyle |
| 5 | **Kimseyle tartışmak** | "Yanlış anlaşılmasın...", "Bazıları ... diyebilir" | Kimsenin söylemediği itirazı sil |

### B. Kurala bağlı ritim

| # | Kalıp | Önce | Sonra |
|---|---|---|---|
| 6 | **Zorunlu üçlüler** | "hızlı, güvenilir ve uygun fiyatlı" | Anlamın gerektirdiği sayıda madde |
| 7 | **Aynı başlangıçların tekrarı** | "Firmamız... Firmamız... Firmamız..." | Birleştir veya özneyi değiştir |
| 8 | **Uzun tire (—)** | "Yönetmelik — uyarı yapılmadan — ..." | Virgül, nokta, iki nokta veya parantez |
| 9 | **Yığılmış çekinceler** (*tek başına zayıf*) | "olabileceğini söylemek mümkün olabilir" | Yalnızca gerekli çekince |
| 10 | **"-mektedir" zinciri ve öznesiz edilgen** (*tek başına zayıf*) | "hazırlanmakta ve kargoya verilmektedir" | "hazırlayıp kargoya veriyoruz" |
| 11 | **İsimleştirme zinciri** | "iyileştirilmesinin sağlanması amacıyla" | Eylemi fiil olarak geri getir |

### C. Çeviri kokusu

| # | Kalıp | Önce | Sonra |
|---|---|---|---|
| 12 | **İngilizceden kalıp çeviriler** | "Umarım bu e-posta sizi iyi bulur", "geniş bir ürün yelpazesine sahiptir" | Türkçe söz dizimiyle baştan kur |
| 13 | **İngilizce yazım ve noktalama alışkanlıkları** | "35% Artış Ve Hedefler", "2.5 milyon", "hızlı, güvenli, ve" | "%35 artış", "2,5 milyon", "ve"den önce virgül yok |

### D. Şişirme ve ödünç otorite

| # | Kalıp | Önce | Sonra |
|---|---|---|---|
| 14 | **Yapay zekânın sevdiği kelimeler** | "kapsamlı, yenilikçi, kilit rol, ışık tutmak" | Sade kelime veya somut bilgi |
| 15 | **Şişirilmiş önem** | "önemli bir dönüm noktası", "parlak bir gelecek" | Bilgiyi tut, önemi at |
| 16 | **Yüzeysel "-arak / -erek" eklemeleri** | "...yansıtarak huzur veriyor ve katkı sağlıyor" | Kaynağın desteklediği kadarını tut |
| 17 | **Reklam dili** | "büyüleyici atmosferin tam kalbinde yer alan" | Şeyin ne olduğunu söyle |
| 18 | **Ödünç otorite** | "Uzmanlar ... vurguluyor" | Gerçek kaynağı adlandır ya da iddiayı sil |
| 19 | **"-dır" ve "var" yerine dolambaçlı fiil** | "sergi alanı olarak hizmet vermektedir" | "sergi alanıdır" |

### E. Kurala bağlı biçim

| # | Kalıp | Önce | Sonra |
|---|---|---|---|
| 20 | **Süs amaçlı kalın yazı** | "**Hız:** Sitemiz artık hızlı." | Kalını kaldır, düz yazıya çevir |
| 21 | **Süslü başlıklar, emoji ve oklar** | "🚀 **Lansman:** ..." | Emoji ve süsü kaldır |

### F. Sohbet ve taslak kalıntıları

| # | Kalıp | Önce | Sonra |
|---|---|---|---|
| 22 | **Sohbet botu kalıntısı** | "Elbette! İşte metniniz: ... Umarım beğenirsiniz!" | Ambalajı sil, içeriği tut |
| 23 | **Bilgi sınırı ve tahmin** | "Kesin bilgi bulunmamakla birlikte ... tahmin edilmektedir" | Kaynağın neyi göstermediğini söyle veya sil |
| 24 | **Metnin kendini anlatması** | "Bu yazımızda sizler için derledik" | Konuyu anlat |

### G. Yanlış okur ve hitap

| # | Kalıp | Önce | Sonra |
|---|---|---|---|
| 25 | **Hitap tutarsızlığı ve kalıp hitaplar** | "Değerli müşterilerimiz, ... hemen göz at!" | Tek hitap, baştan sona |
| 26 | **Okurun bildiğini yeniden anlatmak** | Kararı son satıra saklayan cevap | Kararla başla |

## Neye dokunmaz

- Alıntılara, özel adlara, başlıklara.
- Mesleğin yerleşik kalıplarına: dilekçedeki "arz ve talep ederim", resmî yazıdaki "-mektedir".
- "Kolay gelsin", "Saygılarımla", "İyi çalışmalar" gibi selam ve kapanışlara.
- Yazarın sesini taşıyan ayrıntılara: tuhaf bir ayrıntı, karışık bir duygu, yöresel söyleyiş, kendini düzelten bir ara not.

## Sınırlar

- İnsansı dili düzeltir, içeriği doğrulamaz. Hukuki, mali ve tıbbi metinlerde son kontrol uzmana aittir.
- Kalıp listesi Türkçe yapay zekâ çıktılarına dair gözlemlere dayanıyor; bilimsel bir dedektör değil. Bir kalıbın tek başına görülmesi metnin yapay zekâ ile yazıldığını kanıtlamaz.
- Ödev, tez veya sınav metinlerini "yapay zekâ yazmadı" diye göstermek için kullanılmamalı. Hem işe yaramaz hem de akademik dürüstlüğe aykırıdır.

## Katkı

En çok ihtiyaç duyulan katkı yeni meslek profilleri ve gerçek hayattan önce/sonra örnekleri.

Yeni profil eklemek için `profiller/` altına bir dosya açın ve diğer profillerin yapısını izleyin:

1. **Kapsam:** hangi metin türleri.
2. **Önce şu kuralları uygula:** o meslekte asla değişmemesi gerekenler (terimler, rakamlar, biçim gelenekleri) ve uydurulmaması gereken bilgiler.
3. **Tipik izler:** o meslekte yapay zekânın yaptığı hatalar, gerçek örneklerle.
4. **Doğru ses.**
5. **Önce/sonra örneği.**
6. **Kontrol listesi.**

Sonra `SKILL.md` içindeki profil tablosuna ve bu README'deki tabloya bir satır ekleyin. Sağlık, emlak, turizm, inşaat ve kamu yazışması profilleri sırada bekliyor.

## Kaynaklar

- [Humanizer](https://github.com/blader/humanizer) (blader, MIT): yapı, süreç ve kalıp sınıflandırması.
- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing): Humanizer'ın kalıp listesinin kaynağı.
- Türkçe kalıplar (§10-§13, §25) ve meslek profilleri bu projede derlendi.

## Lisans

MIT. Ayrıntılar [LICENSE](LICENSE) dosyasında.
