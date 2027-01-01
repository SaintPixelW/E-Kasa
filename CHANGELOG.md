# Sürüm Notları

## v0.5.2 — 01.01.2027

Ağ yazıcısı otomatik kurulumu.

- **Otomatik Kur ve Test Et** artık aynı ağdaki TCP 9100 yazıcılarını da tarar, test fişiyle dener ve çalışan ilk yazıcıyı kaydeder. Sürücüsü kurulu olmayan veya bozuk kuyruklu ağ yazıcıları IP adresi üzerinden doğrudan kullanılabilir.
- Açılışta otomatik yazıcı seçimi ağ yazıcılarını da kapsar.
- C812A/C814A USB caller-ID ve diğer v0.5.1 özellikleri aynen devam eder.

## v0.5.1 — 01.01.2027

C812A/C814A USB arayan numara cihazı desteği ve yazıcı düzeltmeleri.

### C812A / C814A USB Caller ID

- C812A/C814A USB arayan numara cihazı artık doğrudan desteklenir; cihaz bilgisayara takıldığında E-Kasa otomatik algılar ve aramaları göstermeye başlar.
- **Önemli:** C812A/C814A'nın USB kablosu tabletteki başka bir uygulamaya (ör. Yeppos) bağlıysa E-Kasa aramaları göremez. Kabloyu tabletten çıkarıp kasa bilgisayarına takın. Tek cihaz aynı anda iki yere bağlanamaz.
- Ayarlar'da cihaz türü olarak `Cidshow USB (C812A/C814A)` seçilebilir; Tanılama raporunda cihazın bağlı olup olmadığı görünür.

### Yazıcı

- Otomatik yazıcı kurulumu artık her adayı gerçek test fişiyle dener; yalnız çalışan yazıcıyı kaydeder. POSSIFY yazıcılar tanınır.
- "Yazıcı kuyruğu silinmiş / bulunamadı" hatasında Test Baskı otomatik kurulumu yeniden çalıştırır; kırık yazıcı kuyruğu atlanıp diğer yazıcılar denenir.

## v0.5.0 — 30.12.2026

Hızlı satış, indirim, isteğe bağlı fiş ve otomatik kurulum sürümü.

### Hızlı Satış

- Kasa ekranında **Gel Al** butonu: masa seçmeden hemen adisyon açılır.
- Ödeme penceresinde **Tahsil Et** tek tıkla kalan tutarı alıp adisyonu kapatır; tam tutarda Enter da yeterlidir.

### İndirim

- Adisyon düzenleyicide **İndirim %** kutusu: 0–100 arası yüzde girip uygulayın; tutar hesaptan düşer, fiş ve raporlara net yansır.

### Fiş Yazdır

- Her ödemede fiş basılmaz. Ödeme penceresindeki **Fiş Yazdır** kutusu varsayılan olarak kapalıdır; yalnız işaretlerseniz fiş yazdırılır.

### Otomatik Kurulum

- Yazıcılar: Ayarlar'da **Otomatik Kur ve Test Et** uygun termal yazıcıyı seçer, genişliği (58/80 mm) ayarlar ve test fişi yazdırır; uygulama açılışında da yazıcı yoksa uygun olanı otomatik seçer.
- Arayan numara: Ayarlar'da **Otomatik Kur (telefonu arayın)** tüm COM portlarını ve hızları dener, gelen aramayı bulduğu ayarı kaydeder. Aramalar başka bir uygulamaya/tablete (ör. Yeppos) düşüyorsa E-Kasa bu aramayı göremez; arayan numara cihazı bilgisayara bağlı olmalıdır.
- Tanılama raporuna COM portları ve cihaz listesi eklendi.

## v0.4.3 — 30.12.2026

Pencere düğmeleri, kolay ürün ekleme ve isteğe bağlı destek sürümü.

### Pencere

- Ana pencerede küçültme, büyütme/geri yükleme ve kapatma düğmeleri yeniden görünür.
- Büyütülmüş başlangıç, F11 ile tam ekran/pencereli geçiş ve küçük ekran uyumu korunur.

### Ürünler

- Ürünler sayfasında belirgin **Kategori Ekle** butonu eklendi.
- Hiç kategori yokken sayfa ne yapılacağını açıkça gösterir; **Yeni Ürün**'e basınca önce kategori adı sorulur, kategori eklenince ürün penceresi otomatik açılır.

### İsteğe Bağlı Destek

- E-Kasa tamamen ücretsizdir ve reklam içermez. Bağış yapmak kesinlikle zorunlu değildir; tüm özellikler bağış yapmadan da eksiksiz çalışır.
- Destek olmak isteyenler için sol menüde ve Ayarlar'da **Bağış Yap** butonu; Solana (SOL) QR kodu ve kopyalanabilir adres.
- Bağış hatırlatması haftada en fazla bir kez gösterilir; "Bu hatırlatmayı bir daha gösterme" seçilebilir.
- Kullanım koşulları güncellendi (ücretsiz/reklamsız kullanım, isteğe bağlı bağışlar ve sorumluluk sınırı).

## v0.4.2 — 30.12.2026

Tanılama gizlilik yaması.

- Tanılama raporu ve canlı akış, Windows kullanıcı klasörü yollarını ve ağ paylaşımı bilgisayar adlarını `(kullanici)` / `(bilgisayar)` olarak maskeler.
- Yazıcı listesindeki ağ adresi/port adları maskelenir; yerel USB/COM portları rakam maskeli kalır.
- Kesilmiş günlük dosyaları Türkçe karakterleri bozmadan çözülür; hız denemesinden sonra bağlantı kurulamazsa pencere yanlışlıkla "bağlandı" demez, uyarı gösterir.

## v0.4.1 — 30.12.2026

Ekran uyumu ve arayan numara düzeltme sürümü.

### Ekran uyumu

- Uygulama büyütülmüş pencerede açılır; F11 ile tam ekran/pencereli geçiş yapılır, büyütülmüşken Esc normal boyuta döner.
- 800×560 ve daha küçük ekranlarda/DPI ölçeklerinde sayfalar ve pencereler taşmaz; dar ekranda menü otomatik daralır.
- Ödeme ve diğer pencereler ekrana sığar; içerik gerektiğinde kaydırılır.

### Arayan numara

- Otomatik seçim cihazı daha doğru bulur: portu serbest bırakır, tüm hızları dener, USB/arayan cihazı sistem portlarına tercih eder; AT yanıtlayan cihazı modem moduna alır.
- Cihaz türü (Seri metin / Modem AT) elle seçilebilir; "Hızları Dene" ile 9600/19200/4800/115200 sırayla denenir.
- Durum net görünür: "arama bekleniyor" ve ilk aramada "veri geliyor"; daha fazla numara biçimi (PHONE NUMBER, TEL, CID, NUMARA vb.) ve GİZLİ NUMARA tanınır.
- Yeni Tanılama penceresi: maskeli canlı veri, "Hızları Dene", "Raporu Kaydet" (telefon numarası ve kişisel bilgi içermeyen rapor).
- Kurulu 0.4.0 sürümünden yükseltme, veriler ve ayarlar korunarak yapılır.

## v0.4.0 — 29.12.2026

Stabilizasyon sürümü: günlük kullanımda karşılaşılabilecek veri, güncelleme ve donanım sorunları giderildi; arayüz ve erişilebilirlik iyileştirildi.

### Düzeltmeler ve sağlamlaştırma

- **Stok iadesi:** Aynı gün iptal edilen satışlarda düşülen stok ürünler geri eklenir; stok takibi sonradan kapatılmış olsa bile iade çalışır. Mevcut veritabanları otomatik olarak yeni sürüme yükseltilir.
- **Boş adisyon:** Ürün eklenmemiş boş adisyon ödenemez.
- **Müşteri ve telefon arama:** Boşluklu, 0'lı veya ülke kodlu telefon numaralarıyla arama; Türkçe karakter ve büyük/küçük harf duyarsız ad, adres, not araması.
- **Raporlar:** Tarih aralığı sınırları saniye hassasiyetinde doğru uygulanır; Excel çıktısındaki tarih hücreleri tarih biçimli yazılır; tarih aralığı değiştirildiğinde eski rapor temizlenir ve "Raporla" uyarısı gösterilir.
- **Ayarlar:** Bozuk ayar dosyası, geçersiz kodlama, port veya baud değerleri güvenli varsayılanlara döner.
- **Kayıt adları:** Kategori, masa ve ödeme türü adlarında Türkçe büyük/küçük harf duyarsız çift kayıt engellenir.
- **Adisyon birleştirme:** Aynı ürün, fiyat ve KDV oranına sahip kalemler tek satırda toplanır.
- **Ödeme türleri:** Son kalan ödeme türünün silinmesi engellenir.
- **Ödeme sonrası:** Fiş yazdırma veya stok uyarısı hata verse bile adisyon kapanışı ve ekran yenilenmesi tamamlanır.

### Güncelleme güvenliği

- Güncelleme denetimi ve indirmeleri yalnızca güvenli adreslere (GitHub) izin verir; yönlendirmeler ve dosya boyutu sınırları denetlenir.
- Güncelleme dosyasının SHA-256 özeti zorunludur; doğrulanamayan dosya kurulmaz.
- Kurulum betiği dosyayı `msiexec` öncesinde yeniden doğrular; uygulama 60 saniye içinde kapanmazsa güncelleme iptal edilir, hata halinde uygulama yeniden açılır.
- Güncelleme ve kurulum günlükleri `%ProgramData%\E-Kasa\logs\update.log` dosyasına yazılır.

### Donanım yolları

- **Fiş yazıcısı:** CP857/CP1254/CP437 için kod sayfası seçimi, Türkçe karakter ve satır sarma düzeltmeleri, ağ yazıcısında 5 saniyelik gönderim zaman aşımı, Windows kuyruğunda güvenli sayfa yönetimi, manuel IP/port doğrulaması ve daha isabetli ağ taraması.
- **Arayan numara:** CP1254/CP857 metin çözümü, `RING` göndermeyen cihazlar ve gizli numaralar için iyileştirmeler, ham veri günlüğünün 5 MB'ta döndürülmesi, popup penceresinin ana monitörde konumlanması.

### Arayüz ve erişilebilirlik

- Göz yormayan sıcak koyu temada kontrast ve devre dışı düğme okunabilirliği iyileştirildi.
- Ödeme penceresinde ödeme türü açılışta seçili gelir; tutar kutusunda Enter ile satır eklenir, kalan sıfır olunca Tamamla düğmesi odaklanır.
- Güncelleme bildirimi üstte içerik kaydırmadan görünür; ilerleme çubuğu ve Kapat düğmesi içerir.
- Ayarlar sayfasında yazıcı seçimi ve fiş ayarları iki ayrı karttır; tarama sırasında ilgili düğmeler pasif olur.
- Raporlarda tarih değişikliği uyarısı, boş tablolarda "Kayıt yok." mesajı; ürün, müşteri ve satış tablolarında okunaklı sütunlar.
- Kasa kartlarında açık adisyon etiketi, tutar ve açılış saati ayrı satırlarda; Bugünün Satışları satırları daha rahat tıklanır.
- Takvim ve tablo gezinmesi klavye ile erişilebilir; boş ekranlar için yönlendirici mesajlar eklendi.

### Marka ve vitrin

- Yeni E-Kasa logosu, uygulama simgesi, vitrin banner'ı ve sosyal önizleme görseli.
- Ürün diliyle yeniden yazılmış kurulum ve kullanım kılavuzu, 8 güncel ekran görüntüsü (Bugünün Satışları ve Güncellemeler dahil), genişletilmiş lisans sözleşmesi ve üçüncü taraf bildirimleri.

## v0.3.0 — 29.12.2026

- Sıcak koyu, göz yormayan tema tüm ekran, pencere ve popup'larda.
- Koyu başlık çubukları.
- Ürün, müşteri ve ayarlar listelerinde hatalı görünen tip adları düzeltildi.
- Rapor tarih alanı kırpılması düzeltildi.
- Vitrinde koyu tema ekran görüntüleri.

## v0.2.1 — 29.12.2026

- Güncelleme indirmeleri kullanıcıya özel klasöre (`%LOCALAPPDATA%\E-Kasa\updates`) taşındı.
- Kurulum öncesi SHA-256 doğrulaması betik içinde yeniden yapılır.
- İndirme süresi 30 dakikalık güvenlik sınırına çıkarıldı; uygulama 60 saniyede kapanmazsa güncelleme iptal edilir.
- Güncelleme sırasında "Denetle" düğmesi pasif olur; eski güncelleme dosyaları temizlenir.

## v0.2.0 — 29.12.2026

- Otomatik güncelleme: GitHub Releases denetimi, SHA-256 doğrulamalı indirme, tek tıkla kurulum ve yeniden başlatma.
- Ayarlar > Güncellemeler bölümü ve üst bildirim çubuğu.
- Sürüm yayınlarına `.msi.sha256` doğrulama dosyası eklendi.
- Genel vitrin: gerçek ekran görüntüleri, yenilenmiş kurulum kılavuzu ve lisans sözleşmesi.

## v0.1.1 — 28.12.2026

- Rapor dışa aktarmalarda tarih aralığı düzeltildi.
- Stok uyarıları eklendi: ödeme sonrası stoğu sıfıra veya altına düşen ürünler ile sıfır/negatif stok girişi uyarılır.
- Veri klasörü bilgisayardaki tüm Windows kullanıcıları için yazılabilir hale getirildi.
- Başlangıç hatalarında uygulama temiz kapanır; ikinci kez açılmaya çalışıldığında "E-Kasa zaten açık." uyarısı gösterilir.
- Ayarlar kaydedilirken tüm alanlar tutarlı biçimde kaydedilir; rapor dosya adı raporun tarih aralığını kullanır.
- Ödeme sonrası stok kontrolü hata verse bile fiş yazdırma ve adisyon kapanışı devam eder.

## v0.1.0 — 28.12.2026

- İlk sürüm: masa ve açık adisyon akışı, parçalı ödeme, kategori/ürün yönetimi, isteğe bağlı stok takibi.
- Yönetilebilir ödeme türleri: Nakit, Kredi Kartı, Hediye, Yemek Kartı.
- ESC/POS termal fiş yazdırma (Windows kuyruğu ve ağ yazıcısı), test baskı.
- Müşteri kaydı ve USB arayan numara popup'ı.
- Tarih filtreli raporlar, Excel/PDF dışa aktarma ve KDV dökümü.
- Aynı gün satış iptali ve Bugünün Satışları ekranı.
- Ayarlar ekranı ve Windows kurulum paketi (MSI).
