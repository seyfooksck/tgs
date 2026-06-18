# Tüp Barkod Takip Sistemi — Mobil Uygulama Proje Planı

## İçindekiler

1. Proje Genel Bakış
2. Teknoloji Seçimleri
3. Mimari Yapı
4. Ekran ve Modül Listesi
5. Kimlik Doğrulama Akışı
6. Barkod Okuma Akışı
7. Teslimat Yönetimi Akışı
8. API Entegrasyon Katmanı
9. Veri Modelleri
10. Durum Yönetimi
11. Hata Yönetimi ve Offline Strateji
12. Güvenlik Gereksinimleri
13. Performans ve UX Gereksinimleri
14. Test Stratejisi
15. Geliştirme Fazları

---

## 1. Proje Genel Bakış

Bu proje, LPG veya endüstriyel gaz tüplerinin saha dağıtım sürecini dijitalleştirmek amacıyla geliştirilecek bir Android el terminali uygulamasıdır. Uygulama, şoförlerin sahada barkod okuyarak tüp teslim süreçlerini kayıt altına almasını sağlar. Tüm veriler merkezi bir yönetim paneline bağlı API üzerinden yönetilir; mobil tarafta herhangi bir sunucu bileşeni bulunmaz.

### Temel Amaçlar

- Tüp seri numaralarının barkod ile hızlı ve hatasız okunması
- Teslim işlemlerinin anlık olarak kayıt altına alınması
- Şoför bazlı tüp hareketlerinin izlenmesi
- Tüp içerik (gaz türü) ve firma eşleştirmesinin doğrulanması
- Yönetim paneline gerçek zamanlı veri akışının sağlanması

---

## 2. Teknoloji Seçimleri

### Mobil Geliştirme Ortamı

- **Framework:** Flutter (Dart)
- **Hedef Platform:** Android (el terminali cihazlar)
- **Minimum Android Versiyonu:** Android 8.0 (API Level 26)
- **Hedef Android Versiyonu:** Android 13+ (API Level 33+)

### Barkod Okuma

- El terminalinin yerleşik barkod okuyucusu birincil yöntemdir
- Yerleşik okuyucu mevcut değilse kamera tabanlı barkod kütüphanesi yedek olarak kullanılır
- Desteklenen barkod formatları: QR Code, Code 128, Code 39, EAN-13, Data Matrix

### API İletişimi

- HTTP/HTTPS REST API
- JSON veri formatı
- Token tabanlı kimlik doğrulama (JWT veya API Key)

### Yerel Depolama

- Kimlik bilgilerinin güvenli saklanması için şifreli depolama
- Geçici önbellek için hafıza içi depolama
- Kritik işlemlerin kuyruklanması için küçük bir yerel veri deposu

---

## 3. Mimari Yapı

### Katmanlı Mimari

Uygulama dört ana katmandan oluşur:

**Sunum Katmanı**
Kullanıcı arayüzü ekranları ve widget'lar bu katmanda yer alır. Flutter widget ağacı ve sayfa yönlendirme bu katmanın sorumluluğundadır.

**Durum Yönetimi Katmanı**
Uygulama genelindeki durum bu katmanda yönetilir. Ekran durumları, yükleme göstergeleri ve kullanıcı oturumu bu katmanda tutulur.

**Domain Katmanı**
İş kuralları ve use case'ler bu katmanda tanımlanır. Barkod doğrulama mantığı, teslim akışı kuralları ve gaz türü eşleştirme bu katmanda işlenir.

**Veri Katmanı**
API çağrıları, yerel önbellek ve ağ durumu yönetimi bu katmanda gerçekleştirilir. Repository pattern ile sunum katmanından soyutlanır.

### Klasör Yapısı

Uygulama klasörleri şu şekilde organize edilecektir:

- **features/** — Her özellik kendi alt klasöründe ekran, durum ve model dosyalarını içerir
- **core/** — Tüm uygulama genelinde kullanılan servisler, sabitler ve yardımcı sınıflar
- **shared/** — Ortak widget'lar ve tema dosyaları
- **config/** — Ortam yapılandırmaları (geliştirme, test, üretim)

---

## 4. Ekran ve Modül Listesi

### 4.1 Kimlik Doğrulama Modülü

| Ekran | Açıklama |
|---|---|
| Giriş Ekranı | Kullanıcı adı / şifre ile şoför girişi |
| Oturum Yenileme | Sessiz token yenileme; kullanıcı yönlendirilmeden gerçekleşir |
| Çıkış Onayı | Çıkış öncesi bekleyen işlem kontrolü |

### 4.2 Ana Sayfa Modülü

| Ekran | Açıklama |
|---|---|
| Dashboard | Günlük özet: teslim edilen tüp sayısı, bekleyen görevler |
| Bildirimler | API'den gelen görev atamaları veya uyarılar |

### 4.3 Barkod Okuma Modülü

| Ekran | Açıklama |
|---|---|
| Barkod Tarama | Kamera veya donanım okuyucu ile seri no okuma |
| Tüp Detay Önizleme | Okunan barkoda ait tüp bilgileri (gaz türü, son dolum, atanmış firma) |
| Toplu Okuma | Birden fazla tüpün ardışık okunması |

### 4.4 Teslimat Modülü

| Ekran | Açıklama |
|---|---|
| Sevkiyat Listesi | Günün teslimat rotası: hangi firmalara gidileceği ve sıralanması (API'den gelen firma bilgileri) |
| Aktif Teslimat Listesi | Şoföre atanmış teslimatlar |
| Teslimat Detay | Firma bilgisi (API'den gelen), adres, teslim edilecek tüp listesi |
| Teslimat Onay | Tüp tesliminin onaylanması, irsaliye oluşturma ve yazıcıya yazdırma |
| Teslimat Geçmişi | Geçmiş teslimatlara bakış ve irsaliye kayıtları |

### 4.5 Profil ve Ayarlar Modülü

| Ekran | Açıklama |
|---|---|
| Profil | Şoför adı, araç bilgisi, aktif rota |
| Uygulama Ayarları | Barkod okuma modu, ses/titreşim tercihleri |
| Hakkında | Uygulama sürümü, API bağlantı durumu |

---

## 5. Kimlik Doğrulama Akışı

### Giriş Süreci

1. Kullanıcı, kullanıcı adı ve şifresini giriş ekranına girer
2. Uygulama, kimlik bilgilerini API'ye gönderir
3. API başarılı yanıt verirse erişim token'ı ve yenileme token'ı alınır
4. Token'lar cihazın güvenli depolama alanına şifreli olarak kaydedilir
5. Kullanıcı ana ekrana yönlendirilir

### Oturum Yönetimi

- Erişim token'ı süresi dolduğunda yenileme token'ı ile otomatik yenileme yapılır
- Yenileme token'ı da geçersizse kullanıcı giriş ekranına yönlendirilir
- Uygulama arka plandan ön plana geldiğinde token geçerliliği kontrol edilir
- Kullanıcı uygulamayı tamamen kapatıp (Oturum Sonlandırma yapılmadan) tekrar açarsa, güvenli depolama alanında saklı token doğrulanır; token geçerli ise kullanıcı ana ekrana, geçersiz ise giriş ekranına yönlendirilir

### MAC Adres Tabanlı Güvenlik (El Terminali)

- **MAC Adres Doğrulaması**: El terminalinin MAC adresi kontrol edilir; şoföre atanan MAC adres dışında başka cihazdan oturum açılamaz
- **Tekli Oturum Kısıtlaması**: Şoför aynı anda sadece 1 cihazdan oturum açabilir; farklı MAC adresli cihazdan oturum açmak istediğinde eski oturum otomatik sonlandırılır
- **Cihaz Tanımlama**: Giriş yapılan cihazın MAC adresi ve adı sistem tarafından kaydedilir
- **Yetkisiz Cihaz Engelleme**: Atanmış MAC adres dışında cihazdan erişim denemesi reddedilir ve sistem yöneticisine bildirim gönderilir
- **Cihaz Değişikliği Uyarısı**: Şoföre atanan cihazdan farklı bir MAC adresli cihazda giriş denemesi durumunda sistem yöneticisine alarm gönderilir

### Şoför Rolü

- Sistemde şoförler yönetim panelinden önceden oluşturulur
- Şoför kendi hesabı ile giriş yapar; hesap oluşturma mobil tarafta mevcut değildir
- Her şoförün görüntüleyebildiği teslimat verileri yalnızca kendi atamalarıyla sınırlıdır

---

## 6. Barkod Okuma Akışı

### Okuma Süreci

1. Şoför barkod tarama ekranını açar
2. Kamera önizlemesi veya donanım okuyucu tetiklenir
3. Barkod başarıyla okunduğunda seri numara elde edilir
4. Seri numara API'ye gönderilerek tüp bilgisi sorgulanır
5. API yanıtında tüp detayları ekranda gösterilir
6. Şoför bilgileri onaylar veya işlemi iptal eder

### Donanım Okuyucu Entegrasyonu

- El terminali üreticisinin sağladığı SDK veya intent tabanlı iletişim kullanılır
- Okuyucu çıktısı text alanına yönlendirilebiliyorsa otomatik form doldurma yöntemi tercih edilir
- Donanım okuyucusu mevcut değilse kamera tabanlı çözüme otomatik geçiş yapılır

### Barkod Doğrulama

- Okunan barkodun beklenen formata uygunluğu önce yerel olarak kontrol edilir
- Format geçersizse kullanıcıya anında geri bildirim verilir ve tekrar okuma istenir
- Geçerli format tespit edildiğinde API sorgusu başlatılır

### Toplu Okuma Modu

- Birden fazla tüpün tek seferde okunması için özel bir mod bulunur
- Her başarılı okuma listeye eklenir
- Liste tamamlandığında toplu onay işlemi yapılır

---

## 7. Teslimat Yönetimi Akışı

### Teslimat Başlatma

1. Şoför aktif teslimat listesinden ilgili siparişi seçer
2. Teslimat detaylarını inceler (firma adı, adres, tüp listesi)
3. Sahaya çıkmadan önce "Yola Çık" onayı verir

### Tüp Teslimi

1. Hedef firmaya varıldığında teslim edilecek tüpler barkod ile tek tek okutulur
2. Her okunan tüp, siparişteki tüplerle eşleştirilir
3. **Sahada Dinamik Eşleştirme:** Müşteri (firma) teslim anında ürün talebini değiştirebilir ("bu ürünü istemiyorum, bundan lazım" gibi). Bu durumda araçta bulunan tüpler müşterinin talep ettiği ürünlere göre yeniden eşleştirilir. Aplikasyon, araçtaki mevcut tüpler arasından müşteri talebine uygun olanları seçer ve eşleştirme listesi güncellenir
4. Eşleşmeyen barkod tespit edilirse uyarı verilir
5. Tüm tüpler okutulduğunda teslim onay ekranı açılır
6. **İrsaliye Oluşturma ve Yazdırma:** Şoför onayladıktan sonra sistem dinamik eşleştirme sonuçlarına göre irsaliye belgesi (detaylı teslim raporu) oluşturur. Belge araç içerisindeki yazıcıya yazdırması için gönderilir. Aynı irsaliye merkez yönetim sisteminde de yedek olarak saklanır
7. Teslimat verisi (zaman damgası, konum isteğe bağlı, tüp listesi, irsaliye referansı) **dinamik eşleştirme sonuçuyla birlikte** API'ye gönderilir

### İade Tüp Alımı (Boş Tüp Teslim Alma)

Teslimat tamamlandıktan sonra şoför, firmadan alınması gereken boş tüplerin barkodlarını okutarak sisteme kaydeder:

1. Dolu tüpler teslim edildikten sonra "Boş Tüp Teslim Al" modu etkinleştirilir
2. Firmadan alınan her boş tüpün barkodu okutulur (tekil veya toplu okuma modu kullanılabilir)
3. Her okunan tüp, sisteme boş durum olarak işaretlenerek kaydedilir
4. Boş tüplerin seri numaraları, durum değişikliği ve zaman damgası API'ye gönderilir
5. Alınan boş tüplerle ilgili veriler irsaliyede de kayıt olur
6. Boş tüpü alma işlemi isteğe bağlı olarak iptal edilebilir (o tüp alınmamış sayılır)

### Teslimat İptal ve Sorun Bildirimi

- Teslimat tamamlanamadıysa şoför iptal gerekçesini seçer
- Sorunlu tüp tespit edildiğinde (hasar, yanlış gaz türü vb.) şoför bildirim gönderebilir

---

## 8. API Entegrasyon Katmanı

### Temel Prensipler

- Tüm API iletişimi HTTPS üzerinden yapılır
- Kimlik doğrulama için Authorization başlığında Bearer token kullanılır
- İstekler zaman aşımı süresiyle sınırlandırılır
- Başarısız istekler belirli bir strateji dahilinde yeniden denenir

### Endpoint Grupları

**Kimlik Doğrulama**
- Giriş (token al)
- Token yenile
- Çıkış yap

**Tüp İşlemleri**
- Barkod ile tüp sorgula
- Tüp durum güncelle

**Teslimat İşlemleri**
- Şoföre atanan teslimatları listele
- Teslimat detayı getir
- Teslimat tamamla
- Teslimat iptal et

**İade Tüp İşlemleri**
- Boş tüp barkodu sorgula
- Boş tüp alımı kayıt et (tekil)
- Boş tüp alımları toplu kayıt et
- Boş tüp alımı iptal et

**Şoför İşlemleri**
- Profil bilgisi getir
- Günlük özet istatistikleri al

### İstek / Yanıt Stratejisi

- Tüm API hataları merkezi bir işleyici üzerinden yönetilir
- HTTP 401 alındığında token yenileme mekanizması devreye girer
- HTTP 5xx hatalarında üstel geri çekilme (exponential backoff) ile yeniden deneme yapılır
- Ağ bağlantısı yoksa işlemler yerel kuyruğa alınır

---

## 9. Veri Modelleri

### Şoför (Driver)

Şoför modeli; kimlik numarası, ad soyad, kullanıcı adı, araç bilgisi ve aktif durum bilgilerini içerir.

### Tüp (Cylinder)

Tüp modeli; seri numarası, barkod değeri, gaz türü (ürün adı ve kodu), kapasite, son dolum tarihi, mevcut durumu (dolu, boş, karantina) ve atanmış firma bilgisini içerir.

### Teslimat (Delivery)

Teslimat modeli; teslimat kimliği, hedef firma bilgisi, teslim edilecek tüp listesi, atanmış şoför, planlanan tarih, gerçekleşme tarihi, durum (bekliyor, devam ediyor, tamamlandı, iptal) ve onay zaman damgasını içerir.

### Firma (Company)

Firma modeli; kimlik numarası, ticari unvan, adres ve iletişim bilgilerini içerir.

### İade Tüp İşlemi (Return Cylinder)

İade tüp modeli; işlem kimliği, tüp seri numarası, eski durum (dolu), yeni durum (boş), hangi teslimatdan alındığı, alındığı tarih-saat damgası, şoför bilgisi ve onay durumunu içerir.

### API Yanıt Sarmalayıcısı

Tüm API yanıtları tutarlı bir yapıda sarmalanır: başarı durumu, veri yükü, hata mesajı ve sayfalama meta verisi.

---

## 10. Durum Yönetimi

### Yaklaşım

Uygulama genelinde tek bir durum yönetim çözümü kullanılır. Önerilen yaklaşımlar BLoC/Cubit veya Riverpod'dur; ekip deneyimine göre seçim yapılabilir.

### Durum Kategorileri

**Kimlik Doğrulama Durumu**
Kullanıcı oturumu, token geçerliliği ve yükleme durumu bu kategoride yönetilir.

**MAC Adres Doğrulama (El Terminali)**
- El terminalinin MAC adresi kontrol edilir
- Şoföre atanan MAC adres dışında oturum açılamaz
- Farklı MAC adresli cihazdan oturum açmaya çalışırsa sistem reddeder
- Farklı cihazdan oturum açmak istediğinde eski oturum otomatik sonlandırılır
- Sistem yöneticisine yetkisiz erişim denemesi bildirilir

**Barkod Okuma Durumu**
Tarama modu (kamera/donanım), son okunan barkod, tüp sorgu sonucu ve hata durumu bu kategoride yönetilir.

**Boş Tüp Okuma Durumu**
Boş tüp okuma modu (aktif/pasif), son okunan boş tüp, alımı gerçekleştirilen tüpler listesi, toplu okuma hedefi ve API yükleme durumu bu kategoride yönetilir.

**Teslimat Durumu**
Aktif teslimat listesi, seçili teslimat, okutulmuş tüpler ve API yükleme durumu bu kategoride yönetilir.

**Bağlantı Durumu**
İnternet bağlantısı ve API erişilebilirliği bu kategoride izlenir.

---

## 11. Hata Yönetimi ve Offline Strateji

### Hata Kategorileri

**Ağ Hataları**
İnternet bağlantısı kesilmesi, API erişilememesi ve zaman aşımı durumları bu kategoridedir.

**İş Mantığı Hataları**
Tanımlanmayan barkod, yetkisiz teslim girişimi, tüp durum uyuşmazlığı bu kategoridedir.

**Sistem Hataları**
Beklenmedik çökmeler ve bellek yetersizliği bu kategoridedir.

### Offline Çalışma Stratejisi

Uygulama, zayıf sinyal bölgelerinde de kullanılabilir olmalıdır:

- Teslimat onayları bağlantı yokken yerel kuyruğa alınır
- Bağlantı yeniden sağlandığında kuyruktaki işlemler otomatik senkronize edilir
- Kullanıcı bağlantı durumunu her zaman ekranda görebilir
- Daha önce yüklenmiş teslimat listesi kısa süreli önbellekten sunulur

### Kullanıcı Geri Bildirimi

- Hata mesajları teknik jargon içermez, anlaşılır Türkçe ifadeler kullanılır
- Başarılı işlemler için kısa titreşim ve görsel geri bildirim verilir
- Bağlantı sorunlarında yeniden deneme butonu sunulur

---

## 12. Güvenlik Gereksinimleri

### Token Güvenliği

- Erişim ve yenileme token'ları yalnızca cihazın güvenli depolama alanında saklanır
- Token'lar hiçbir zaman log dosyalarına yazılmaz
- Uygulama arka plana geçtiğinde hassas ekranlar otomatik kilitlenir (yapılandırılabilir süre)

### Veri Güvenliği

- API iletişimi yalnızca HTTPS ile yapılır; sertifika pinleme uygulanması değerlendirilir
- Yerel önbellekte kişisel veri mümkün olduğunca sınırlı tutulur
- Cihaz kaybolduğunda yönetim panelinden uzaktan oturum sonlandırma desteklenmesi API tarafından sağlanmalıdır

### Uygulama Güvenliği

- Ekran görüntüsü alma kısıtlaması hassas ekranlarda etkinleştirilir
- Kök yetkisi alınmış (rooted) cihaz tespiti yapılarak uyarı verilebilir
- ProGuard/R8 ile kod karartma üretim derlemelerinde etkinleştirilir

### MAC Adres Tabanlı Güvenlik (El Terminali)

- **MAC Adres Doğrulaması**: Giriş sırasında el terminalinin MAC adresi kontrol edilir
- **Zorunlu MAC Adres Eşleşmesi**: Şoföre atanan MAC adres dışında başka cihazdan oturum açılamaz
- **Tekli Oturum Kısıtlaması**: Şoför aynı anda sadece 1 cihazdan oturum açabilir; farklı MAC adresli cihazdan oturum açmak istediğinde eski oturum otomatik sonlandırılır
- **Yetkisiz Erişim Engelleme**: Listelenmemiş MAC adreslerinden gelen erişim denemesi reddedilir
- **Cihaz Tanımlama ve Takibi**: Giriş yapılan cihazın MAC adresi ve adı sistem tarafından kaydedilir
- **Yetkisiz Erişim Bildirimi**: Atanmış MAC adres dışında cihazdan erişim denemesi durumunda sistem yöneticisine bildirim gönderilir

---

## 13. Performans ve UX Gereksinimleri

### Performans Hedefleri

- Uygulama soğuk başlatma süresi 3 saniyenin altında olmalıdır
- Barkod okunduktan sonra API yanıtı 2 saniye içinde gelmelidir; bu süre aşılırsa yükleme göstergesi devreye girer
- Ekran geçişleri 16ms kare süresi hedefinde akıcı olmalıdır
- Bellek kullanımı normal çalışmada 150 MB altında kalmalıdır

### Donanım Uyumluluğu

El terminalleri çeşitli ekran boyutlarına ve donanım özelliklerine sahip olabilir:

- Farklı ekran çözünürlükleri ve piksel yoğunlukları desteklenmelidir
- Fiziksel klavye veya düğme girişleri desteklenmelidir (bazı terminaller dokunmatik ekransızdır)
- Düşük RAM (2 GB altı) cihazlarda verimli çalışma sağlanmalıdır

### Kullanılabilirlik

- Saha koşullarında güneş ışığı altında okunabilirlik için yüksek kontrast tema seçeneği sunulur
- Eldivenle kullanım gözetilerek büyük dokunma hedefleri (en az 48dp) kullanılır
- Barkod okuma ve teslimat onay gibi sık kullanılan işlemler en az adımla tamamlanabilmelidir
- Arayüz dili Türkçe olacaktır

---

## 14. Test Stratejisi

### Birim Testler

- Barkod format doğrulama mantığı
- Tüp durum hesaplama kuralları
- API yanıt ayrıştırma ve hata işleme
- Token yönetimi işlemleri

### Entegrasyon Testleri

- API katmanı ile sahte sunucu kullanılarak iletişim testleri
- Yerel depolama okuma/yazma döngüleri
- Offline kuyruk ve senkronizasyon akışı

### Kullanıcı Arayüzü Testleri

- Kritik akışların (giriş, barkod okuma, teslimat tamamlama) uçtan uca testi
- Hata durumlarında ekran davranışı doğrulaması

### Cihaz Testleri

- Hedef el terminali modellerinde gerçek cihaz testleri
- Farklı Android sürümlerinde uyumluluk kontrolü
- Düşük bağlantı senaryolarında uygulama davranışı

---

## 15. Geliştirme Fazları

### Faz 1 — Temel Altyapı

Bu fazda projenin iskelet yapısı kurulur. Flutter projesi oluşturulur, klasör yapısı düzenlenir, API istemcisi yapılandırılır ve kimlik doğrulama ekranları ile oturum yönetimi tamamlanır. Faz sonu çıktısı: şoför girişi yapılabilen, token ile korunan bir uygulama.

### Faz 2 — Barkod Okuma

Bu fazda barkod altyapısı geliştirilir. Kamera tabanlı okuma entegre edilir, donanım okuyucu desteği eklenir, API ile tüp sorgulama bağlantısı kurulur ve tüp detay ekranı tamamlanır. Faz sonu çıktısı: barkod okuyup tüp bilgisi çekebilen çalışan bir modül.

### Faz 3 — Teslimat Yönetimi

Bu fazda teslimat akışının tamamı hayata geçirilir. Teslimat listesi, detay ve onay ekranları geliştirilir, tüp eşleştirme ve toplu okuma modu tamamlanır, iadeye tüp kaydı eklenir. Faz sonu çıktısı: uçtan uca teslim akışı.

### Faz 4 — Offline Destek ve Stabilizasyon

Bu fazda bağlantısız çalışma senaryoları ele alınır. Yerel kuyruk mekanizması, senkronizasyon mantığı ve bağlantı durumu göstergesi geliştirilir. Kapsamlı hata yönetimi ve kullanıcı geri bildirim iyileştirmeleri yapılır.

### Faz 5 — Test, Optimizasyon ve Yayın Hazırlığı

Bu fazda tüm test süreçleri yürütülür. Gerçek el terminali cihazlarında performans testleri yapılır, ProGuard yapılandırması tamamlanır, Play Store veya kurumsal dağıtım için yapı hazırlanır. API takımı ile son entegrasyon testleri gerçekleştirilir.

---

## Ekler

### API Sözleşmesi Gereksinimleri

Mobil uygulama geliştirme sürecinde API takımından beklenen belgeler:

- Tüm endpoint'lerin istek ve yanıt şemaları
- Hata kodu kataloğu ve açıklamaları
- Token ömürleri ve yenileme kuralları
- Sayfalama mekanizması standardı
- Geliştirme ortamı base URL ve test hesap bilgileri

### El Terminali Cihaz Gereksinimleri

Uygulama dağıtımından önce netleştirilmesi gereken donanım detayları:

- Hedef cihaz marka ve modeli
- Android versiyonu
- Barkod okuyucu entegrasyon yöntemi (intent, SDK, metin girişi yönlendirme)
- MDM (Mobile Device Management) çözümü kullanılıp kullanılmayacağı
- Uygulama dağıtım yöntemi (Play Store, kurumsal APK dağıtımı)