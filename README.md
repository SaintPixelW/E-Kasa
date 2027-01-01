<img src="assets/banner.png" alt="E-Kasa — çevrimdışı Windows kasa/POS uygulaması" width="100%">

# E-Kasa

**Tek bilgisayarda çalışan, tamamen çevrimdışı, ücretsiz Windows kasa/POS uygulaması.**

[![Sürüm](https://img.shields.io/github/v/release/SaintPixelW/E-Kasa?label=s%C3%BCr%C3%BCm&color=3F8F7B)](https://github.com/SaintPixelW/E-Kasa/releases/latest)
[![İndirme](https://img.shields.io/github/downloads/SaintPixelW/E-Kasa/total?label=indirme&color=3F8F7B)](https://github.com/SaintPixelW/E-Kasa/releases/latest)
![Platform](https://img.shields.io/badge/Windows-10%2F11%20x64-3F8F7B)
![Lisans](https://img.shields.io/badge/lisans-%C3%BCcretsiz%20%C2%B7%20kapal%C4%B1%20kaynak-E0B25C)
[![Son sürüm](https://img.shields.io/github/release-date/SaintPixelW/E-Kasa?label=son%20s%C3%BCr%C3%BCm&color=3F8F7B)](https://github.com/SaintPixelW/E-Kasa/releases/latest)

**[Windows için ücretsiz indir](https://github.com/SaintPixelW/E-Kasa/releases/latest)** · [Kurulum](#kurulum-ve-ayarlar) · [Sık Sorulanlar](#sık-sorulanlar) · [Sürüm Notları](https://github.com/SaintPixelW/E-Kasa/releases)

Ücretsiz · Reklamsız · Hesap gerektirmez · Abonelik yok · İnternet gerektirmez · Veriler sizde kalır

## Neden E-Kasa?

Kafe, büfe, dükkan, kuaför veya atölyenizde günlük satışı tek bilgisayardan yürütmek için tasarlandı. Ekran kalabalık değil; akış kısa: adisyon aç, ürün ekle, ödeme al, istersen fiş bas. Tüm veriler işletmenizin bilgisayarında kalır; bulut hesabı, abonelik veya sürekli internet gerekmez.

| | Kasa defteri / Excel | E-Kasa |
| --- | --- | --- |
| Satış akışı | Her satırı elle yazmak, toplamı elle kontrol etmek | Masalar ve açık adisyonlar tek ekranda; ürünler tek dokunuşla eklenir |
| Ödeme | Ödeme türünü ve tutarı ayrı ayrı not etmek | Parçalı ödeme (ör. Nakit + Kredi Kartı) aynı adisyonu kapatır |
| Fiş | Elle yazmak veya ayrı bir program kullanmak | ESC/POS termal yazıcıdan satış fişi yazdırma (isteğe bağlı) |
| Rapor | Formül kurmak, tabloları ayrı ayrı hazırlamak | Tarih aralığı seçip özet, KDV, ürün ve kategori raporunu Excel/PDF alma |
| Stok | Satış düştükçe elle güncellemek | İsteğe bağlı stok takibi: satışta düşer, iptalde geri eklenir, azalan stok uyarır |
| Veri ve maliyet | Dosya kaybolabilir; bulut çözümler aylık ücret ister | Ücretsiz, reklamsız, hesapsız; veriler kendi bilgisayarınızda |

## Kimler için uygun?

- Kafe, çay ocağı, büfe ve küçük restoranlar
- Paket satış yapan tezgahlar ve küçük marketler
- Kuaför, berber, tamirci ve atölyeler gibi adisyonla çalışan işletmeler
- Tek bilgisayarda, internetsiz çalışmak isteyen küçük işletmeler

## Kimler için uygun değil?

- **ÖKC / mali fiş / e-fatura** zorunluluğu olan işletmeler: E-Kasa bir ÖKC değildir ve mali fiş yükümlülüğünü karşılamaz.
- Kart veya yemek kartı **provizyonu** (banka / POS entegrasyonu) gerektiren işletmeler: Ödeme türleri yalnızca kayıt içindir.
- **Çoklu kasa / şube** senkronizasyonu veya ağ üzerinden birden fazla bilgisayarın aynı veriye bağlanmasını isteyenler.
- **Personel yetkisi / kullanıcı hesabı** ayrımına ihtiyaç duyanlar.
- **Kısmi iade, indirim** veya mutfak ekranı gibi ek satış modülleri arayanlar.

## 3 Adımda Başla

1. **İndir:** [Releases](https://github.com/SaintPixelW/E-Kasa/releases/latest) sayfasından `E-Kasa-Setup-0.5.2.msi` dosyasını (ve `.msi.sha256` doğrulama dosyasını) indirin. İndirdiğiniz dosyanın özetini şu komutla kontrol edebilirsiniz:
   ```powershell
   Get-FileHash .\E-Kasa-Setup-0.5.2.msi -Algorithm SHA256
   ```
   Çıkan özet, `.msi.sha256` dosyasındaki değerle aynı olmalıdır.
2. **Kur ve ayarla:** MSI dosyasını çalıştırın (Windows yönetici izni ister). MSI imzasız olduğu için SmartScreen "bilinmeyen yayıncı" uyarısı gösterebilir; **Daha fazla bilgi** → **Yine de çalıştır** ile devam edin. Kurulumdan sonra Ayarlar'dan işletme bilgilerinizi, masalarınızı ve isterseniz yazıcınızı girin.
3. **Satışa başla:** Kasa ekranında masa veya **Gel Al**/**Açık Adisyon** seçin, ürünleri ekleyin, gerekirse **İndirim %** uygulayın ve **Ödeme Al** → **Tahsil Et** ile nakit/kart gibi türleri işleyin. Fiş yalnız ödeme penceresinde **Fiş Yazdır**'ı işaretlerseniz basılır.

## Ekran Görüntüleri

Aşağıdaki görüntüler uygulamanın kendisinden, örnek işletme verileriyle alınmıştır.

| | |
| --- | --- |
| <img src="assets/kasa.png" width="100%" alt="Kasa ekranı: masa grid'i ve açık adisyonlar"><br>**Kasa** — Masalar tek bakışta; dolu masada açık tutar ve saat görünür. | <img src="assets/adisyon.png" width="100%" alt="Adisyon ekranı: ürünler, kalemler ve toplam"><br>**Adisyon** — Kategori ve arama ile hızlı ürün ekleme, kalem adetleri ve toplam. |
| <img src="assets/odeme.png" width="100%" alt="Ödeme alma penceresi: ödeme türü, tutar ve kalan"><br>**Ödeme** — Parçalı ödeme satırları, kalan tutar ve seçili ödeme türü. | <img src="assets/urunler.png" width="100%" alt="Ürünler sayfası: kategoriler, fiyat, KDV ve stok"><br>**Ürünler** — Kategoriler, fiyatlar, KDV oranları ve isteğe bağlı stok. |
| <img src="assets/raporlar.png" width="100%" alt="Raporlar sayfası: ciro, KDV, ödeme, ürün ve kategori özeti"><br>**Raporlar** — Bugün, dün, bu hafta veya tarih aralığı; Excel ve PDF dışa aktarma. | <img src="assets/bugunun-satis.png" width="100%" alt="Bugünün Satışları penceresi: ödenmiş adisyonlar ve işlemler"><br>**Bugünün Satışları** — Günün ödenmiş satışları; fişi yeniden yazdırma ve aynı gün iptal. |
| <img src="assets/ayarlar.png" width="100%" alt="Ayarlar sayfası: işletme bilgileri, ödeme türleri ve masalar"><br>**Ayarlar** — İşletme bilgileri, ödeme türleri, masalar, yazıcı ve arayan numara. | <img src="assets/guncelleme.png" width="100%" alt="Ayarlar güncellemeler bölümü: sürüm ve güncelleme denetimi"><br>**Güncellemeler** — Sürüm bilgisi, denetim ve tek tıkla indirip kurma. |

## Özellikler

### Kasa ve Adisyon

- **Masa grid'i:** Boş ve dolu masalar tek ekranda; dolu masada açık tutar, durum ve açılış saati görünür.
- **Açık adisyon:** Masa seçmeden paket/tezgah satışı için adisyon açabilir, adisyona etiket verebilirsiniz.
- **Hızlı ürün ekleme:** Kategori filtresi ve arama ile ürün ekleme, adet artırma/azaltma, kalem silme.
- **Gel Al:** Masaya bağlı olmadan tek tıkla "Gel Al" adisyonu açar; ürünleri ekleyip hemen tahsil edebilirsiniz.
- **Hızlı tahsil:** Ödeme penceresindeki **Tahsil Et** kalan tutarı seçili türle alıp adisyonu tek tıkla kapatır; tam tutarda Enter da yeterlidir.
- **Manuel indirim:** Adisyon düzenleyicide **İndirim %** kutusuna 0–100 arası yüzde yazıp uygulayın; tutar hesaptan düşer, fiş ve raporlara net yansır.
- **İsteğe bağlı fiş:** Ödeme penceresindeki **Fiş Yazdır** kutusu varsayılan olarak kapalıdır; yalnız işaretlerseniz fiş yazdırılır.
- **Parçalı ödeme:** Aynı adisyonu birden fazla ödeme türüyle kapatabilirsiniz (ör. Yemek Kartı + Nakit).
- **Masa taşıma ve birleştirme:** Açık adisyonu başka masaya taşıyabilir veya iki adisyonu birleştirebilirsiniz.
- **Aynı gün iptal:** Aynı gün içinde ödenmiş satışı iptal edebilirsiniz; iptaller raporda ayrıca listelenir.
- **Bugünün Satışları:** Günün ödenmiş adisyonları, ödeme dökümü, fişi yeniden yazdırma ve aynı gün iptal.

### Ürün ve Stok

- Kategori ve ürün yönetimi: ekleme, düzenleme, silme ve arama. Ürünler sayfasında belirgin **Kategori Ekle** butonu vardır; hiç kategori yokken **Yeni Ürün**'e basarsanız önce kategori adı sorulur, ardından ürün penceresi açılır.
- Ürün bazında ad, fiyat ve KDV oranı.
- İsteğe bağlı stok takibi: ödeme alındığında stok düşer, iptalde geri eklenir; stoğu sıfıra veya altına düşen ürünler için ödeme sonrası uyarı gösterilir.

### Ödeme Türleri

- Varsayılan olarak Nakit, Kredi Kartı, Hediye ve Yemek Kartı hazır gelir.
- Ayarlar > Ödeme Türleri bölümünden yeni tür eklenebilir, adı değiştirilebilir veya silinebilir.
- Ödeme türleri yalnızca kayıt ve raporlama içindir; kart provizyonu veya banka entegrasyonu yapılmaz.

### Fiş Yazıcısı

- ESC/POS termal fiş yazıcı desteği; 80 mm ve 58 mm kâğıt genişliği.
- Windows yazıcı kuyruğu üzerinden USB/sürücü yazıcılar veya ağ üzerinden (IP adresi ve port ile) yazıcı bağlantısı.
- Otomatik tarama, listeden seçim, manuel IP/port ekleme ve test baskı.
- Türkçe karakter desteği; fiş yazdırma her ödemede **Fiş Yazdır** kutusuyla ayrı seçilir (varsayılan kapalı).
- Yazıcı zorunlu değildir; yazıcı olmadan da satış, ödeme ve raporlar çalışır.
- **Otomatik yazıcı kurulumu:** Ayarlar'da **Otomatik Kur ve Test Et** Windows yazıcılarını ve aynı ağdaki TCP 9100 yazıcılarını sırayla test fişiyle dener, 58/80 mm genişliği ayarlar, yalnız çalışan yazıcıyı kaydeder; POSSIFY yazıcılar tanınır. Ağ yazıcıları IP:9100 üzerinden sürücü gerekmeden kullanılabilir. Kırık yazıcı kuyruğunda (Win32 1905/1801) Test Baskı otomatik kurulumu yeniden başlatır.

### Müşteri ve Arayan Numara

- Müşteri kayıtları: ad, telefon, adres ve not; ad, telefon, adres veya nottan arama.
- Arayan numara popup'ı: gelen aramada numara kayıtlıysa müşteri adı, adresi ve notu görünür.
- Kayıtlı olmayan numara için **Müşteri Olarak Kaydet** ile tek tıkla kayıt.
- C812A/C814A USB caller-ID desteği: Cihaz bilgisayara takıldığında E-Kasa otomatik algılar ve aramaları popup'ta gösterir. USB kablo tabletteki başka bir uygulamaya (ör. Yeppos) bağlıysa E-Kasa aramaları göremez; kablo bu bilgisayara takılmalıdır.
- Ayarlar > Arayan Numara Cihazı: cihazları tarama, otomatik seçim, cihaz türü (Seri metin / Modem AT / Cidshow USB), baud seçimi, "Hızları Dene", bağlanma ve durum.
- Tanılama penceresi: canlı maskeli veri, hız deneme ve telefon numarası/kişisel bilgi içermeyen rapor kaydetme.

### Raporlar

- Tarih aralığı: Başlangıç/Bitiş veya Bugün, Dün, Bu Hafta, Bu Ay kısayolları.
- Özet kartları: Ciro, Adisyon, Kalem, KDV Toplamı ve İptal.
- Sekmeler: Özet (ödeme türleri, KDV dökümü, ürün ve kategori toplamları), Satış Detayı ve İptaller.
- Raporu Excel (`.xlsx`) veya PDF olarak dışa aktarma.

### Arayüz

- Göz yormayan sıcak koyu tema: bütün gün metin ve tablo okumaya uygun, düşük parlaklıklı arayüz.
- Pencere başlık çubuğunda küçültme, büyütme/geri yükleme ve kapatma düğmeleri; koyu tema korunur.
- Ekran uyumu: küçük ekranlarda ve yüksek DPI ölçeklerinde sayfalar ve pencereler taşmaz; dar ekranda menü daralır, F11 ile tam ekran/pencereli geçiş yapılır.
- Net durum renkleri ve okunaklı yazı tipleri; klavye ile hızlı giriş (ödeme penceresinde tam tutarda Enter ile tahsil).

### Ayarlar ve Güncelleme

- İşletme bilgileri, ödeme türleri, masalar, fiş yazıcısı (otomatik kurulum), arayan numara cihazı (otomatik kurulum), veri klasörü ve güncellemeler tek yerde.
- İsteğe bağlı destek: Sol menüde ve Ayarlar'da **Bağış Yap** butonu; bağış yapmak kesinlikle zorunlu değildir, tüm özellikler bağışsız çalışır.
- Açılışta sessiz güncelleme denetimi; yeni sürüm varsa bildirim çubuğu.
- Tek tıkla indir ve kur; indirilen dosyanın SHA-256 özeti doğrulanır, doğrulanamayan dosya kurulmaz.

<details>
<summary>Teknik ayrıntılar</summary>

- **Fiş:** ESC/POS komutları; yazıcı bağlantısı Windows yazıcı kuyruğu (RAW) veya TCP 9100. Windows kuyruğunda görünen USB yazıcılar kullanılabilir; kuyruğu olmayan USB aygıtlar bilgi amaçlı listelenir. Kodlama seçenekleri: CP857 (varsayılan), CP1254, CP437; fişte `₺` yerine `TL` yazılır.
- **Arayan numara:** Cidshow C811A/C812A/C814A USB caller-ID cihazları (sürücü gerekmez, otomatik algılanır), USB modem üzerinden AT komutları (COM port) veya seri metin çıktısı veren arayan numara cihazı. TAPI desteği yoktur. Ham veri günlüğü `logs\callerid-raw.log` dosyasına yazılır. Tanılama penceresi ve raporu telefon numaralarını maskeler; işletme, müşteri, kullanıcı, bilgisayar veya ağ adresi bilgisi içermez.
- **Veritabanı:** Yerel SQLite (`ekasa.db`); tüm tutarlar kuruş cinsinden tam sayı olarak tutulur. Veriler `%ProgramData%\E-Kasa` altında; günlükler `logs\` altındadır.
- **Güncelleme:** GitHub Releases API'si (`SaintPixelW/E-Kasa`) kullanılır; indirilen MSI `%LOCALAPPDATA%\E-Kasa\updates` klasörüne iner, gizli PowerShell betiği uygulamanın kapanmasını bekler ve yönetici izniyle kurar. Ayrıntılı günlük: `logs\update.log`.
- **Çevrimdışı:** Uygulama yerel ağ dışında yalnızca güncelleme denetimi ve onaylı güncelleme indirmesi için internete çıkar.

</details>

## Verileriniz ve Gizlilik

- Satışlar, adisyonlar, ürünler, müşteriler ve ayarlar `%ProgramData%\E-Kasa\ekasa.db` dosyasındaki yerel SQLite veritabanında tutulur.
- Bulut yok, hesap yok, reklam yok, telemetri yok. Verileriniz bilgisayarınızdan dışarı gönderilmez.
- Tanılama raporları da hiçbir yere otomatik gönderilmez; yalnızca siz **Raporu Kaydet** dediğinizde seçtiğiniz yerel dosyaya yazılır.
- İnternet yalnızca üç durumda kullanılır: açılıştaki güncelleme denetimi (GitHub API), sizin onayınızla güncelleme indirmesi ve ağ üzerinden fiş yazıcısı.
- **Yedekleme:** Uygulama kapalıyken `%ProgramData%\E-Kasa` klasörünü kopyalamanız yeterlidir. Başka bir bilgisayara taşımak için aynı klasörü yeni bilgisayarda aynı yola kopyalayın.
- Veritabanı şifreli değildir; aynı bilgisayardaki Windows kullanıcıları dosyaya erişebilir. Müşteri verilerinizin korunması (KVKK dahil) işletmenizin sorumluluğundadır.
- Arayan numara cihazı kullanılıyorsa ham arama verileri `%ProgramData%\E-Kasa\logs\callerid-raw.log` dosyasına yazılır.

## Güncellemeler

- Uygulama her açılışta GitHub'daki resmi sürüm akışını sessizce denetler.
- Yeni sürüm varsa üstte bildirim çubuğu çıkar; **İndir ve Kur** ile indirme ve kurulum başlar, **Kapat** ile gizlenebilir.
- Ayarlar > Güncellemeler bölümünde sürüm bilgisi, sürüm notları ve **Denetle** düğmesi bulunur.
- İndirilen MSI'ın SHA-256 özeti doğrulanır; doğrulanamayan dosya kurulmaz.
- Kurulum per-machine yapıldığı için Windows yönetici izni (UAC) isteyebilir. Uygulama kapanır, kurulum tamamlanınca yeniden açılır.
- Güncelleme zorunlu değildir; bildirimi kapatabilirsiniz; bir sonraki açılışta yeniden denetlenir.

## Kurulum ve ayarlar

1. [Releases](https://github.com/SaintPixelW/E-Kasa/releases/latest) sayfasından `E-Kasa-Setup-0.5.2.msi` dosyasını indirin.
2. MSI dosyasını çalıştırın. Windows yönetici izni (UAC) ister; kurulum bilgisayardaki tüm kullanıcılar için `Program Files\E-Kasa` klasörüne yapılır. MSI imzasız olduğu için SmartScreen uyarısı çıkabilir: **Daha fazla bilgi** → **Yine de çalıştır**.
3. Kurulum sihirbazını tamamlayın. Masaüstüne ve Başlat menüsüne `E-Kasa` kısayolu eklenir.
4. Uygulamayı açın ve Ayarlar'dan ilk ayarları yapın:
   - **İşletme:** İşletme adı, adres, telefon ve fiş alt yazısını girip **Kaydet**'e basın.
   - **Masalar:** Masalarınızı ekleyin veya adlarını değiştirin.
   - **Ödeme Türleri:** Nakit, Kredi Kartı, Hediye ve Yemek Kartı hazır gelir; ihtiyacınıza göre düzenleyin.
   - **Fiş Yazıcısı (isteğe bağlı):** **Tara** ile yazıcıyı bulup seçin, kâğıt genişliğini (80/58 mm) belirleyip **Kaydet** ve **Test Baskı** yapın.
   - **Arayan Numara Cihazı (isteğe bağlı):** Cidshow C812A/C814A USB kablosunu bilgisayara takın (otomatik algılanır). Diğer cihazlarda **Cihazları Tara** ile cihazı bulun, seçin (veya **Otomatik Seç**), gerekirse cihaz türünü ve baud değerini belirleyip **Kaydet ve Bağlan**'a basın; veri gelmiyorsa **Tanılama**'yı açıp **Hızları Dene**'yi kullanın.

## Sık Sorulanlar

### Ücretli mi?

Hayır. E-Kasa ücretsizdir; reklam göstermez, hesap açmanızı istemez, abonelik veya ehliyet anahtarı gerektirmez. Kaynak kodu kapalıdır; kullanım koşulları [EULA.md](EULA.md) dosyasındadır. Bağış yapmak kesinlikle zorunlu değildir; tüm özellikler bağış yapmadan da eksiksiz çalışır.

### E-Kasa'yı nasıl destekleyebilirim?

E-Kasa tamamen ücretsizdir ve reklam içermez. Bağış yapmak kesinlikle zorunlu değildir; tüm özellikler bağış yapmadan da eksiksiz çalışır. Destek olmak isterseniz uygulamadaki **Bağış Yap** butonundan Solana (SOL) ağı ile bağış yapabilirsiniz: `3ZQWQ4318ufQUPwzaScXfVXxhSsb8yrkaWubDrxWyLpp`. Yalnızca Solana (SOL) ağı ve uygulamada gösterilen güncel adresi kullanın; farklı ağ veya yanlış adres kullanımından doğabilecek kayıplardan sorumluluk kabul edilmez. Bağışlar gönüllüdür; mal/hizmet, garanti veya destek taahhüdü oluşturmaz.

### ÖKC, mali fiş veya e-fatura düzenliyor mu?

Hayır. E-Kasa bir ÖKC (yeni nesil yazar kasa) değildir ve mali fiş yükümlülüğünü karşılamaz. Yazıcıdan basılan fiş işletme içi satış fişidir; mali fiş veya e-fatura yerine geçmez.

### Birden fazla bilgisayarda kullanabilir miyim?

E-Kasa tek bilgisayar için tasarlanmıştır. Bilgisayarlar arası senkronizasyon, çoklu kasa veya şube desteği yoktur.

### Verilerimi nasıl yedeklerim veya taşırım?

Uygulama kapalıyken `%ProgramData%\E-Kasa` klasörünü kopyalayın. Başka bir bilgisayara taşımak için bu klasörü yeni bilgisayarda aynı yola kopyalayıp E-Kasa'yı açmanız yeterlidir. Veritabanı şifreli değildir; yedeği güvenli bir yerde tutun.

### Windows SmartScreen neden uyarı gösteriyor?

MSI kurulum dosyası dijital olarak imzalanmamıştır; bu yüzden Windows "bilinmeyen yayıncı" uyarısı gösterebilir. **Daha fazla bilgi** → **Yine de çalıştır** ile devam edebilirsiniz. İndirdiğiniz dosyanın SHA-256 özetini sürümle birlikte yayımlanan `.msi.sha256` dosyasıyla karşılaştırabilirsiniz.

### Fiş yazıcısı zorunlu mu?

Hayır. Yazıcı olmadan da satış, ödeme, stok ve raporlar çalışır. ESC/POS destekli termal yazıcınız varsa Ayarlar > Yazıcı Seçimi bölümünde **Otomatik Kur ve Test Et**'e basın; uygun yazıcılar sırayla test edilir, çalışan kaydedilip test fişi yazdırılır. POSSIFY yazıcılar tanınır. "Yazıcı kuyruğu silinmiş/bulunamadı" hatasında (Win32 1905/1801) **Test Baskı** otomatik kurulumu yeniden çalıştırır.

### Arayan numara nasıl çalışır?

Cidshow C811A/C812A/C814A USB caller-ID cihazları tak-çalıştır desteklenir; C812A/C814A bilgisayara takıldığında Ayarlar'da otomatik algılanır. Diğer USB modem veya seri metin çıktısı veren cihazlarda Ayarlar > Arayan Numara Cihazı bölümünden cihaz taranıp seçilir ve **Kaydet ve Bağlan**'a basılır. Telefon aradığında numara kayıtlıysa müşteri bilgisiyle popup açılır; kayıtlı değilse tek tıkla kaydedilebilir. TAPI desteği yoktur.

### Arayan numara görünmüyorsa ne yapmalıyım?

Ayarlar > Arayan Numara Cihazı bölümünde **Otomatik Kur (telefonu arayın)**'a basın ve telefonu birkaç kez arayın; uygulama COM portlarını ve hızları otomatik dener, ilk gelen aramada ayarı kaydeder. Dilerseniz **Cihazları Tara** / **Otomatik Seç** ile cihaz türünü (Seri metin / Modem AT) elle de seçebilirsiniz. Telefon aradığında numara hâlâ görünmüyorsa **Tanılama**'yı açın, telefonu bir kez arayın ve gelen veriyi/cihaz listesini izleyin; veri yoksa **Hızları Dene**'yi kullanın. Sorun sürerse **Raporu Kaydet** ile oluşan tanılama raporunu paylaşın; rapor telefon numarası, işletme/müşteri bilgisi, kullanıcı/bilgisayar adı ve ağ adresi içermez.

**C812A/C814A kullanıyorsanız:** USB kablosu tabletteki başka bir uygulamaya (ör. Yeppos) bağlıysa E-Kasa aramaları göremez. Kabloyu tabletten çıkarıp kasa bilgisayarına takın; E-Kasa cihazı otomatik algılar. Tek USB cihaz aynı anda iki bilgisayara bağlanamaz.

**Önemli:** Aramalar aynı Wi-Fi ağındaki başka bir uygulamaya veya tablete (ör. Yeppos) düşüyorsa E-Kasa bu aramaları göremez; arayan numara cihazının bu bilgisayara bağlı olması gerekir (veya telefon hattına hat ayırıcı ile bağlanması).

### Hata veya öneri nasıl bildiririm?

[GitHub Issues](https://github.com/SaintPixelW/E-Kasa/issues) üzerinden bildirebilirsiniz. Lütfen hata kaydına **müşteri adı, telefon numarası veya satış verisi eklemeyin**; gerekirse `%ProgramData%\E-Kasa\logs\error.log` dosyasındaki ilgili satırı paylaşın.

### Güncelleme zorunlu mu?

Hayır. Uygulama açılışta yeni sürüm olup olmadığını sessizce denetler; kurulumu siz onaylarsınız. Bildirimi kapatabilirsiniz; bir sonraki açılışta yeniden denetlenir.

### İnternet gerekir mi?

Hayır. Uygulama çevrimdışı çalışır. İnternet yalnızca güncelleme denetimi, onayladığınız güncelleme indirmesi ve ağ üzerinden fiş yazıcısı kullanıldığında gerekir.

## Sistem Gereksinimleri

| | |
| --- | --- |
| İşletim sistemi | Windows 10 veya Windows 11 (x64) |
| Çalışma zamanı | Ek .NET kurulumu gerekmez; çalışma zamanı uygulamayla birlikte gelir |
| İnternet | Gerekmez (güncelleme denetimi/indirmesi ve ağ yazıcısı hariç) |
| Veri konumu | `%ProgramData%\E-Kasa` (yerel SQLite veritabanı) |
| İsteğe bağlı donanım | ESC/POS termal fiş yazıcısı (POSSIFY dahil); Cidshow C811A/C812A/C814A USB caller-ID, USB modem veya seri arayan numara cihazı |

## Bilinen Sınırlar

- Tek bilgisayar içindir; bilgisayarlar arası senkronizasyon, çoklu kasa ve şube desteği yoktur.
- ÖKC, mali fiş veya e-fatura düzenlemez; mali fiş yükümlülüğünü karşılamaz.
- Kart ve yemek kartı provizyonu yapmaz; ödeme türleri yalnızca kayıttır.
- TAPI desteği yoktur; arayan numara için Cidshow C811A/C812A/C814A USB caller-ID, USB modem (seri bağlantı) veya seri metin cihazı gerekir. Genel HID/ikili FSK protokolleri desteklenmez.
- MSI kurulum dosyası dijital olarak imzasızdır; SmartScreen uyarısı gösterebilir.
- Kısmi iade, indirim, personel yetkisi / kullanıcı hesabı ve mutfak ekranı yoktur.
- Gerçek termal yazıcı ve USB arayan numara cihazıyla donanım doğrulaması cihaz modeline bağlıdır; kurulumdan sonra test baskı ve test araması yapmanız önerilir.

## Geri Bildirim ve Destek

Hata bildirimi, öneri ve sorularınız için [GitHub Issues](https://github.com/SaintPixelW/E-Kasa/issues) sayfasını kullanabilirsiniz.

Lütfen sorun kaydına **müşteri adı, telefon numarası, adres veya satış verisi paylaşmayın**. Hata günlüğü paylaşmanız gerekiyorsa yalnızca ilgili satırı ve kişisel veri içermeyen kısmı ekleyin.

## Lisans

E-Kasa ücretsiz, reklamsız, kapalı kaynak bir yazılımdır. Bağış yapmak isteğe bağlıdır ve hiçbir özelliği kısıtlamaz. Kullanım koşulları için [EULA.md](EULA.md), uygulamada kullanılan üçüncü taraf bileşenlerin lisansları için [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) dosyasına bakın. Yazılımın yeniden dağıtılması, satılması veya kiralanması yasaktır.

## Sürüm Notları

- Sürümler ve indirilebilir kurulum dosyaları: [Releases](https://github.com/SaintPixelW/E-Kasa/releases)
- Değişiklik geçmişi: [CHANGELOG.md](CHANGELOG.md)
