# E-Kasa Son Kullanıcı Lisans Sözleşmesi (EULA)

**Sürüm 1.1 — 30.12.2026**

## Taraflar ve Kabul

Bu sözleşme, E-Kasa yazılımının ("Yazılım") geliştiricisi **SaintPixelW** ("Geliştirici") ile Yazılımı kuran veya kullanan kişi ya da işletme ("Kullanıcı") arasında akdedilir.

Yazılımı kurarak, çalıştırarak veya kullanarak bu sözleşmenin tüm koşullarını okuduğunuzu ve kabul ettiğinizi beyan edersiniz. Koşulları kabul etmiyorsanız Yazılımı kurmayın ve kullanmayın; kuruluysa kaldırın.

## 1. Lisans

- Geliştirici, Kullanıcıya Yazılımı **ücretsiz**, **reklamsız**, **münhasır olmayan**, **devredilemez** ve **geri alınabilir** bir lisansla kullanma hakkı verir.
- Bu hak, Kullanıcının kendi işletmesine ait bilgisayarlarda Yazılımı kurup kullanmasını kapsar.
- Bağış yapmak isteğe bağlıdır ve bu lisans kapsamındaki hakları genişletmez, değiştirmez veya bağış yapmama hiçbir özelliği kısıtlamaz.
- Yazılımın kaynak kodu kapalıdır. Bu sözleşme, Yazılım üzerindeki fikri mülkiyet haklarının herhangi bir kısmını devretmez; tüm haklar Geliştiricide saklıdır.

## 2. Kısıtlamalar

Kullanıcı, yürürlükteki emredici hukuk kurallarının açıkça izin verdiği durumlar saklı kalmak kaydıyla:

- Yazılımı kopyalayamaz, dağıtamaz, satamaz, kiralayamaz, alt lisanslayamaz veya hizmet olarak (SaaS benzeri) üçüncü kişilere sunamaz.
- Yazılımı değiştiremez, üzerinde türev çalışma oluşturamaz veya Yazılımla birlikte gelen dosyaları tersine mühendislik, decompile veya disassemble yöntemleriyle çözümleyemez.
- Yazılımdaki telif hakkı, lisans veya mülkiyet bildirimlerini kaldıramaz.
- Güncelleme doğrulamasını (SHA-256 kontrolü dahil) atlatamaz, engelleyemez veya kurulumu yetkisiz biçimde yönlendiremez.
- Yazılımı hukuka aykırı, üçüncü kişilerin haklarını ihlal eden veya kötü amaçlı bir faaliyet için kullanamaz.

## 3. Üçüncü Taraf Bileşenler

Yazılım, üçüncü taraflara ait açık kaynak bileşenler içerir. Bu bileşenler kendi lisansları kapsamında dağıtılır ve lisans listesi ile metinleri `THIRD-PARTY-NOTICES.txt` dosyasında yer alır. Bu sözleşme ile üçüncü taraf lisansı arasında çelişki bulunması halinde, ilgili üçüncü taraf bileşeni bakımından üçüncü taraf lisansı uygulanır.

## 4. Veri ve Gizlilik

- Yazılımın kullandığı satış, adisyon, ürün, müşteri, stok ve ayar verileri Kullanıcının bilgisayarında, `%ProgramData%\E-Kasa` klasöründeki yerel SQLite veritabanında (`ekasa.db`) tutulur.
- Geliştirici bu verilere erişmez ve bu verileri toplamaz. Veriler buluta gönderilmez; reklam veya kullanım analitiği (telemetri) yapılmaz.
- Tanılama verileri de otomatik olarak hiçbir yere gönderilmez. Uygulamadaki Tanılama penceresi yalnızca yerel günlükleri canlı ve maskeli gösterir; Kullanıcı "Raporu Kaydet" dediğinde rapor yalnızca Kullanıcının seçtiği yerel dosyaya yazılır. Raporun paylaşılması tamamen Kullanıcının kararıdır. Tanılama raporları telefon numaralarını, kullanıcı/bilgisayar adı yollarını ve yazıcı ağ adreslerini maskeleyecek şekilde hazırlanır; buna rağmen paylaşmadan önce gözden geçirmek Kullanıcının sorumluluğundadır.
- Yazılım interneti yalnızca şu durumlarda kullanır: açılışta GitHub sürüm API'si üzerinden güncelleme denetimi (istek sırasında sürüm bilgisi, User-Agent ve IP adresi gibi olağan bağlantı verileri GitHub tarafından görülebilir), Kullanıcının onayıyla güncelleme indirmesi ve ağ üzerinden fiş yazıcısı kullanımı.
- Veritabanı ve günlük dosyaları şifrelenmez. Aynı bilgisayardaki Windows kullanıcıları bu dosyalara erişebilir. Müşteri verileri, kişisel verilerin korunması (KVKK dahil) ve veri güvenliği bakımından gerekli önlemleri almak Kullanıcının sorumluluğundadır.
- Verilerin yedeklenmesi, doğruluğu ve saklanması Kullanıcının sorumluluğundadır. Arayan numara cihazı kullanılıyorsa ham arama verileri `%ProgramData%\E-Kasa\logs\callerid-raw.log` dosyasına yazılır.

## 5. Bağışlar (İsteğe Bağlı)

- E-Kasa tamamen **ücretsizdir** ve **reklam içermez**. Bağış yapmak **kesinlikle zorunlu değildir**; bağış yapmamak Yazılımın hiçbir özelliğini kısıtlamaz.
- Kullanıcı dilerse Solana (SOL) ağı üzerinden gönüllü bağış yapabilir. Yazılım yalnızca bağış adresini ve QR kodunu gösterir; ödeme işlemez, cüzdan bağlamaz, bağışı doğrulamaz ve bağış karşılığında hiçbir taahhüt vermez.
- Bağışlar herhangi bir mal veya hizmet, lisans genişletmesi, garanti, destek taahhüdü ya da iade hakkı oluşturmaz; gönüllü bağışlar iade edilmez.
- Kullanıcı bağış gönderimini yalnızca kendi cüzdanı ve kendi sorumluluğunda yapar. Yanlış ağ, yanlış adres, üçüncü taraf cüzdan/borsa hataları, işlem ücretleri, kur dalgalanmaları, hesap erişiminin kaybı ve bağışlara ilişkin vergisel/yasal yükümlülükler dahil oluşabilecek her türlü sonuçtan Geliştirici sorumlu değildir.
- Bağış adresi ve QR kodu zaman zaman değişebilir; güncel adres uygulama içinde gösterilir.

## 6. Güncellemeler

- Yazılım açılışta yeni sürüm olup olmadığını sessizce denetler. Güncelleme kurulumu yalnızca Kullanıcının onayıyla başlar ve zorunlu değildir.
- Güncellemeler Geliştiricinin belirlediği koşullarla sunulur; indirilen dosyanın bütünlüğü SHA-256 doğrulamasıyla kontrol edilir.
- Güncelleme sonrasında Yazılımın yeni sürümü için bu sözleşmenin güncel metni geçerli olur.

## 7. Mali ve Mevzuat Reddi

- E-Kasa bir ÖKC (yeni nesil yazar kasa) değildir; mali fiş, e-fatura veya e-arşiv belgesi düzenlemez ve mali fiş yükümlülüğünü karşılamaz. Yazıcıdan basılan fiş işletme içi satış fişidir.
- KDV hesaplamaları ve rapor çıktıları Kullanıcının bilgi amaçlı kontrolü içindir; vergisel ve mali yükümlülüklerin doğruluğundan Kullanıcı sorumludur.
- Yazılım mali, vergisel veya hukuki danışmanlık sağlamaz.

## 8. Garanti Reddi

Yazılım **"olduğu gibi"** ve mevcut haliyle sunulur. Yürürlükteki emredici hükümler saklı kalmak kaydıyla Geliştirici; satılabilirlik, belirli bir amaca uygunluk, kesintisiz veya hatasız çalışma, donanım/yazıcı/arayan numara uyumluluğu ve veri kaybı olmaması dahil açık veya örtülü hiçbir garanti vermez. Kullanıcı, Yazılımı kullanmadan önce verilerini yedeklemek ve kendi işletmesinde test etmekle yükümlüdür; Yazılımın kullanımından doğabilecek tüm riskler Kullanıcıya aittir.

## 9. Sorumluluk Sınırı

Yürürlükteki emredici hükümler ile Geliştiricinin kastı veya ağır ihmalinden doğan sorumluluk saklı kalmak kaydıyla Geliştirici; doğrudan veya dolaylı her türlü zarar, kâr kaybı, veri kaybı, iş kesintisi, cihaz/yazıcı/arayan numara uyumsuzluğu, hatalı fiş/rapor/KDV hesabı, bağış işlemleri, üçüncü taraf hizmetleri ve Kullanıcının Yazılımı kullanmasından doğan her türlü sonuçtan sorumlu değildir. Oluşabilecek her türlü risk, sonuç ve sorumluluk Kullanıcıya aittir. Bu sözleşme kapsamındaki toplam sorumluluk, Kullanıcının Yazılım için ödediği bedelle (Yazılım ücretsiz olduğundan **0 TL**) sınırlıdır.

## 10. Fesih

Bu sözleşme, Kullanıcının koşulları ihlal etmesi halinde kendiliğinden sona erer. Sona erme halinde Kullanıcı Yazılımı kullanmayı durdurur ve kurulu kopyalarını kaldırır. Lisans kapsamı, sorumluluk sınırı ve uygulanacak hukuk ile ilgili maddeler sona ermeden sonra da yürürlükte kalır.

## 11. Uygulanacak Hukuk ve Yetki

Bu sözleşmeye Türkiye Cumhuriyeti hukuku uygulanır. Uyuşmazlıklarda Türkiye mahkemeleri yetkilidir. Yazılım işletme amacıyla kullanılmak üzere sunulur; tüketici işlemi olarak kullanılmaz. Tüketici mevzuatından doğan emredici haklar saklıdır.

## 12. Değişiklikler

Geliştirici bu sözleşmeyi güncelleyebilir. Güncel metin, sürüm ve tarih bilgisiyle bu sayfada (`EULA.md`) yayımlanır. Değişiklikten sonra Yazılımı kullanmaya devam etmeniz güncel koşulları kabul ettiğiniz anlamına gelir. Koşulları kabul etmiyorsanız Yazılımı kullanmayı durdurun.

## 13. Genel Hükümler

- Bu sözleşmenin herhangi bir hükmü geçersiz veya uygulanamaz sayılırsa, kalan hükümler yürürlükte kalır ve geçersiz hüküm yerine amacına en yakın geçerli hüküm uygulanır.
- Bu sözleşme, Yazılımın kullanımına ilişkin taraflar arasındaki tam anlaşmadır.
- Bu sözleşmenin yorumunda Türkçe metin esas alınır.
- Başlıklar yalnızca okumayı kolaylaştırmak içindir; yorumda belirleyici değildir.

## 14. İletişim

Sorularınız için: <https://github.com/SaintPixelW/E-Kasa/issues>
