# E-Kasa

Windows'ta tek bilgisayarda çalışan, çevrimdışı, ücretsiz kasa/POS uygulaması.

[![Sürüm](https://img.shields.io/github/v/release/SaintPixelW/E-Kasa?label=s%C3%BCr%C3%BCm&color=0F4C46)](https://github.com/SaintPixelW/E-Kasa/releases/latest)
[![İndirme](https://img.shields.io/github/downloads/SaintPixelW/E-Kasa/total?label=indirme&color=0F4C46)](https://github.com/SaintPixelW/E-Kasa/releases/latest)
![Platform](https://img.shields.io/badge/Windows-10%2F11%20x64-0F4C46)

## İndir

**[Releases sayfasından indir](https://github.com/SaintPixelW/E-Kasa/releases/latest)**

Dosya: `E-Kasa-Setup-x.y.z.msi` — Windows 10/11 x64 • Ücretsiz • Çevrimdışı • Tek bilgisayar

E-Kasa; kafe, büfe, dükkan, kuaför, tamirci gibi küçük işletmelerin günlük satışlarını tek bilgisayarda yürütmesi için tasarlanmıştır. Akış kısadır: adisyon aç → ürün ekle → ödeme al → fiş bas. Kurulumdan sonra internet bağlantısına ihtiyaç duymaz; tüm veriler işletmenin bilgisayarında kalır.

## Ekran Görüntüleri

Aşağıdaki görüntüler uygulamanın kendisinden, örnek verilerle ve koyu temayla alınmıştır.

**Kasa** — Masa grid'i, dolu masalar ve açık adisyonlar

![Kasa ekranı: masa grid'i ve açık adisyonlar](assets/kasa.png)

**Adisyon** — Kategori sekmeleri, hızlı ürün ekleme, kalemler ve toplam

![Adisyon düzenleme ekranı](assets/adisyon.png)

**Ödeme** — Ödeme alma penceresi: ödeme türü seçimi, tutar, kalan bakiye ve ödeme satırı

![Ödeme alma penceresi](assets/odeme.png)

**Ürünler** — Kategoriler ve ürün listesi (fiyat, KDV, stok)

![Ürünler sayfası](assets/urunler.png)

**Raporlar** — Bugünün özeti: ciro, adisyon, kalem, KDV, ödeme türleri, ürün ve kategori toplamları

![Raporlar sayfası: özet sekmesi](assets/raporlar.png)

**Ayarlar** — İşletme bilgileri, ödeme türleri, masalar ve fiş yazıcısı

![Ayarlar sayfası](assets/ayarlar.png)

## Özellikler

### Arayüz

- Göz yormayan sıcak koyu tema: bütün gün metin ve tablo okumaya uygun, düşük parlaklıklı arayüz.

### Kasa & Adisyon

- Masa grid'i: boş ve dolu masalar tek ekranda; dolu masada tutar ve açılış saati görünür.
- Masa seçmeden açık adisyon açabilme (paket, tezgah vb.) ve adisyona etiket verebilme.
- Adisyona hızlı ürün ekleme: kategori filtresi, arama, adet artırma/azaltma, kalem silme.
- Parçalı ödeme: aynı adisyonu birden fazla ödeme türüyle kapatabilme (ör. Yemek Kartı + Nakit).
- Masa taşıma ve açık adisyonları birleştirme.
- Adisyona müşteri ilişkilendirme.
- Aynı gün içinde ödenmiş satışı iptal etme; iptal edilen satışlar raporlarda ayrıca listelenir.
- **Bugünün Satışları**: günün ödenmiş adisyonları, ödeme bilgileri, fişi yeniden yazdırma ve aynı gün iptal.

### Ürün & Stok

- Kategori ve ürün yönetimi: ekleme, düzenleme, silme, arama.
- Ürün bazında ad, fiyat ve KDV oranı.
- İsteğe bağlı stok takibi: ödeme alındığında stok düşülür, iptalde geri eklenir; stoğu 0 veya altına düşen ürünler için ödeme sonrası uyarı gösterilir.

### Ödeme Türleri

- Varsayılan olarak Nakit, Kredi Kartı, Hediye ve Yemek Kartı gelir.
- Ayarlar > Ödeme Türleri bölümünden yeni tür eklenebilir, adı değiştirilebilir veya silinebilir.
- Tüm türler yalnızca ödeme kaydıdır; kart provizyonu veya banka entegrasyonu yapılmaz.

### Fiş Yazıcısı

- ESC/POS termal fiş yazıcı desteği; 80 mm ve 58 mm kâğıt genişliği.
- Bağlantı seçenekleri: Windows yazıcı kuyruğu (USB/sürücü) veya ağ üzerinden TCP 9100 (IP:9100).
- Otomatik algılama: Windows yazıcıları, USB yazıcı aygıtları ve yerel ağdaki 9100 portu açık yazıcılar taranır; manuel IP/port ekleme de mümkündür.
- Kodlama seçenekleri: CP857, CP1254, CP437.
- Test baskı; ödeme sonrası otomatik fiş yazdırma (kapatılabilir) veya Bugünün Satışları ekranından elle fiş yazdırma.

### Müşteri & Arayan Numara

- Müşteri kayıtları: ad, telefon, adres, not; ad, telefon, adres veya not üzerinden arama.
- Gelen arama popup'ı: USB modem (COM port üzerinden AT komutu) veya seri metin çıktısı veren arayan-numara cihazı desteklenir; TAPI kullanılmaz.
- Numara kayıtlıysa müşteri adı, adresi ve notu görünür; kayıtlı değilse **Müşteri Olarak Kaydet** ile tek tıkla kayıt yapılabilir.
- Ayarlar > Arayan Numara Cihazı: cihazları tarama, otomatik seçim, baud seçimi, bağlantı durumu; test için telefonu arayın.

### Raporlar

- Tarih aralığı seçimi: Başlangıç/Bitiş veya Bugün, Dün, Bu Hafta, Bu Ay kısayolları.
- Özet kartları: Ciro, Adisyon sayısı, Kalem adedi, KDV Toplamı ve İptal.
- Sekmeler: Özet (ödeme türleri, KDV dökümü, ürün ve kategori toplamları), Satış Detayı (kalem bazında) ve İptaller.
- Raporu Excel (.xlsx) veya PDF olarak dışa aktarma.

### Ayarlar

| Bölüm | Ne yapar |
| --- | --- |
| İşletme | İşletme adı, adres, telefon ve fiş alt yazısı |
| Ödeme Türleri | Ödeme türü ekleme, adını değiştirme, silme |
| Masalar | Masa ekleme, adını değiştirme, silme |
| Fiş Yazıcısı | Yazıcı tarama, manuel IP/port ekleme, kâğıt genişliği, kodlama, otomatik yazdırma, test baskı |
| Arayan Numara Cihazı | Cihaz tarama, otomatik seçim, baud, bağlanma ve durum |
| Veri Klasörü | Veri klasörünü açma |
| Güncellemeler | Sürüm bilgisi, güncelleme denetimi, indirme ve kurma |

## Otomatik Güncelleme

- Uygulama her açılışta GitHub'daki resmi sürüm akışını (`SaintPixelW/E-Kasa` Releases) sessizce denetler.
- Yeni sürüm varsa üstte bildirim çubuğu çıkar; **İndir ve Kur** ile indirme ve kurulum başlar, **Kapat** ile gizlenebilir.
- Ayarlar > Güncellemeler bölümünde sürüm bilgisi ve sürüm notları görünür; **Denetle** ile denetim elle çalıştırılabilir.
- İndirilen MSI'ın SHA-256 özeti GitHub'daki sürüm bilgisi veya `.msi.sha256` dosyasıyla karşılaştırılır; doğrulanamayan dosya kurulmaz.
- Kurulum per-machine yapıldığı için Windows yönetici izni (UAC) isteyebilir. Uygulama kapanır, kurulum tamamlanınca yeniden açılır.

## Kurulum

1. [Releases](https://github.com/SaintPixelW/E-Kasa/releases/latest) sayfasından `E-Kasa-Setup-x.y.z.msi` dosyasını indirin.
2. İndirilen dosyayı çalıştırın. Windows yönetici izni (UAC) ister; kurulum bilgisayardaki tüm kullanıcılar için `Program Files\E-Kasa` klasörüne yapılır.
3. MSI imzasız olduğu için Windows SmartScreen "bilinmeyen yayıncı" uyarısı gösterebilir: **Daha fazla bilgi** → **Yine de çalıştır** ile devam edin.
4. Kurulum sihirbazını tamamlayın. Masaüstüne ve Başlat menüsüne `E-Kasa` kısayolu eklenir.
5. Uygulamayı açın ve aşağıdaki ilk ayarları yapın.

## İlk Ayarlar

1. **İşletme bilgileri:** Ayarlar > İşletme bölümünde işletme adı, adres, telefon ve fiş alt yazısını girip **Kaydet**'e basın.
2. **Masalar:** Ayarlar > Masalar bölümünde masalarınızı (ör. Masa 1, Masa 2...) ekleyin, gerekirse adlarını değiştirin.
3. **Ödeme türleri:** Ayarlar > Ödeme Türleri bölümünde Nakit, Kredi Kartı, Hediye ve Yemek Kartı hazır gelir; ihtiyacınıza göre yeni tür ekleyin, adını değiştirin veya silin.
4. **Fiş yazıcısı:** Ayarlar > Fiş Yazıcısı bölümünde **Tara** ile yazıcıları bulun, listeden seçip **Seç**'e basın (veya ağ yazıcısı için IP ve port girip **Ekle ve Seç**). Kâğıt genişliği (80/58 mm), kodlama (CP857/CP1254/CP437) ve "Otomatik yazdır" seçeneklerini ayarlayıp **Kaydet** ve ardından **Test Baskı** yapın.
5. **Arayan numara cihazı:** Ayarlar > Arayan Numara Cihazı bölümünde **Cihazları Tara** ile cihazı bulun, seçin (veya **Otomatik Seç**), baud değerini belirleyip **Kaydet ve Bağlan**'a basın. Test için telefonu arayın; numara ekranda görünmelidir.

## SSS

### Verilerim nerede?

Veriler `%ProgramData%\E-Kasa` klasöründeki yerel SQLite veritabanında (`ekasa.db`) tutulur. Hiçbir veri bilgisayarınızdan dışarı gitmez; yedeklemek için bu klasörü kopyalamanız yeterlidir.

### İnternet gerekir mi?

Hayır. Uygulama çevrimdışı çalışır. İnternet yalnızca otomatik güncelleme denetimi ve ağ üzerinden (IP:9100) fiş yazıcısı kullanıldığında gerekir.

### Güncellemeler nasıl gelir?

Uygulama açılışta GitHub Releases'i denetler; yeni sürüm varsa bildirim çubuğu çıkar. Ayarlar > Güncellemeler bölümünden **İndir ve Kur** ile güncellenir. İndirilen MSI'ın SHA-256 değeri doğrulanır; doğrulanamayan dosya kurulmaz.

### Fiş yazıcım uyumlu mu?

ESC/POS komutlarını destekleyen termal fiş yazıcıları desteklenir. USB/Windows yazıcı kuyruğu veya ağ üzerinden IP:9100 kullanılabilir. Ayarlar > Fiş Yazıcısı bölümünde **Tara** ile yazıcınızı bulup **Test Baskı** yapabilirsiniz.

### Arayan numara nasıl çalışır?

COM port üzerinden USB modem (AT komutuyla) veya seri metin gönderen bir arayan-numara cihazı bağlanır; TAPI desteklenmez. Arama geldiğinde numara kayıtlıysa müşteri adıyla popup açılır, değilse tek tıkla müşteri olarak kaydedilebilir.

### Yemek kartı / kart provizyonu var mı?

Hayır. E-Kasa banka veya yemek kartı provizyonu yapmaz. Nakit, Kredi Kartı, Hediye ve Yemek Kartı yalnızca ödeme türü kaydıdır; tutarlar raporlarda bu türlere göre toplanır.

### Kaynak kodu açık mı?

Hayır. E-Kasa ücretsiz, kapalı kaynak bir yazılımdır. Ayrıntılar için [EULA.md](EULA.md) dosyasına bakın.

### Hangi Windows sürümlerini destekler?

Windows 10 ve Windows 11 (x64). Ek .NET kurulumu gerekmez.

## Sistem Gereksinimleri

| | |
| --- | --- |
| İşletim sistemi | Windows 10 / Windows 11 (x64) |
| Çalışma zamanı | Ek .NET kurulumu gerekmez (uygulama kendi çalışma zamanını içerir) |
| İnternet | Gerekmez (güncelleme denetimi ve ağ yazıcısı hariç) |
| Veri konumu | `%ProgramData%\E-Kasa` (yerel SQLite) |
| İsteğe bağlı donanım | ESC/POS termal fiş yazıcısı; USB modem veya seri arayan-numara cihazı |

## Lisans

E-Kasa ücretsiz kullanım için sunulmuştur; kaynak kodu kapalıdır. Kurulum ve kullanım koşulları için [EULA.md](EULA.md) dosyasına bakın.
