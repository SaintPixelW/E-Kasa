# E-Kasa

Windows'ta tek bilgisayarda çalışan, çevrimdışı, ücretsiz kasa/POS uygulaması. Küçük işletmeler (dükkan, büfe, kuaför, kafe, tamirci vb.) için günlük satış akışı: adisyon aç → ürün ekle → ödeme al → fiş bas.

## İndir

En son sürüm: <https://github.com/SaintPixelW/E-Kasa/releases/latest> (`E-Kasa-Setup-x.y.z.msi`)

## Özellikler

- Kategori ve ürün yönetimi (ekle, düzenle, sil); ürün bazında isteğe bağlı stok takibi
- Masa bazlı adisyonlar (masa grid'i) ve masa olmadan açık adisyon
- Parçalı ödeme; varsayılan ödeme türleri Nakit, Kredi Kartı, Hediye ve Yemek Kartı (Ayarlar'dan yönetilebilir)
- ESC/POS termal fiş yazıcı desteği: USB/Windows yazıcı kuyruğu ve ağ (IP:9100); yazıcıların otomatik algılanması, test baskı, ödeme sonrası otomatik veya elle yazdırma
- Müşteri kaydı (telefon, ad, adres, not); USB arayan-numara cihazıyla gelen aramada müşteri popup'ı (numara kayıtlıysa adıyla görünür, değilse kaydet kısayolu çıkar)
- Tarih aralığı seçilebilir raporlar: satışlar, ödeme türleri, ürün ve kategori bazında toplamlar, KDV dökümü, iptal edilen satışlar
- Raporları Excel (.xlsx) ve PDF olarak dışa aktarma
- Tamamen çevrimdışı çalışır; veriler işletmenin bilgisayarında yerel SQLite dosyasında tutulur

## Kurulum

1. [Releases](https://github.com/SaintPixelW/E-Kasa/releases/latest) sayfasından `E-Kasa-Setup-x.y.z.msi` dosyasını indirin.
2. MSI dosyasını çalıştırın ve kurulum adımlarını izleyin.

MSI dosyası imzasız olduğu için Windows SmartScreen "bilinmeyen yayıncı" uyarısı gösterebilir. Uyarıda **Daha fazla bilgi** bağlantısına tıklayıp **Yine de çalıştır** ile kuruluma devam edebilirsiniz.

## Sistem gereksinimleri

- Windows 10 veya Windows 11 (x64)
- İnternet bağlantısı gerekmez; .NET runtime kurulumu ayrıca yapılmaz
- Veriler bilgisayarda kalır: `%ProgramData%\E-Kasa` klasöründe saklanır (ağ yalnızca ağ yazıcısı için kullanılır)

## Lisans

Ücretsiz kullanım. Ayrıntılar için [EULA.md](EULA.md).
