# Tüp Barkod Takip Sistemi — Depo Modülü (Mobil Uygulama)

## İçindekiler

1. Depo Modülü Genel Bakış
2. Ekran ve Modül Listesi
3. Depo Operasyonları Akışı
4. Boş Tüp Alım Süreci
5. Tüp Kontrol ve Muhasebeleştirme
6. Tüp Hazırlama Süreci
7. API Entegrasyon (Depo)
8. Veri Modelleri (Depo)
9. Durum Yönetimi (Depo)
10. Test Stratejisi (Depo)

---

## 1. Depo Modülü Genel Bakış

Depo modülü, sevkiyattan dönen boş tüplerin yönetimi ve dolu tüplerin hazırlanması süreçlerini dijitalleştirmek amacıyla oluşturulmuştur. Depo personeli bu modülü kullanarak:

- Şoförlerden gelen boş tüpleri kayıt altına alır
- Tüplerin durumunu ve kalitesini kontrol eder
- Hasarlı veya bakım gerektiren tüpleri ayırır
- Tüpleri kategorize eder ve depo envanterini yönetir
- Sevkiyat için gerekli dolu tüpleri hazırlar ve okutarak onaylar

### Temel Amaçlar

- Boş tüplerin depo giriş çıkışının hatasız bir şekilde kayıt altına alınması
- Tüp durumunun gerçek zamanlı olarak takip edilmesi
- Depo envanterinin doğru bir şekilde tutulması
- Hasarlı veya ayırt edilmesi gereken tüplerin tanımlanması
- Sevkiyat hazırlığında tüplerin hızlı ve doğru bir şekilde bulunması

---

## 2. Ekran ve Modül Listesi

### 2.1 Giriş Modülü

| Ekran | Açıklama |
|---|---|
| Giriş Ekranı | Depo personeli kimlik doğrulaması (kullanıcı adı/şifre) |
| Rol Seçimi | Depo personelinin görev seçimi (Alım, Kontrol, Hazırlama) |

### 2.2 Boş Tüp Alım Modülü

| Ekran | Açıklama |
|---|---|
| Alım Beklemede | Gelmesi beklenen sevkiyatlar / İrsaliye listesi |
| İrsaliye Detay | Gelen sevkiyata ait tüp listesi ve bilgileri |
| Tüp Alım Tarama | Boş tüpü barkod ile tarayarak alım onayı |
| Alım Özeti | Alınan tüplerin toplu görünümü ve işlem onayı |

### 2.3 Tüp Kontrol ve Muhasebeleştirme Modülü

| Ekran | Açıklama |
|---|---|
| Kontrol Beklemede | Kontrol edilmesi gereken tüpler listesi |
| Tüp Kontrol Formu | Tüpün durumu, kalitesi, eksiklikleri |
| Kontrol Tarama | Kontrol edilen tüpün barkodu ile sonuç onayı |
| Kontrol Sonuç | İyi, Onarım Gerekli, Hatalı, İade vb. kategorilendirme |

### 2.4 Tüp Hazırlama Modülü

| Ekran | Açıklama |
|---|---|
| Hazırlama İstek Listesi | Hazırlanması gereken ürünler ve talebiler |
| Hazırlama Detay | Talep edilen tüp özellikleri (ürün, miktar) |
| Depo Tarama | Depodaki tüpleri tarayarak hazırlanan ürün kaydı |
| Hazırlama Onay | Hazırlanan tüplerin toplu görünümü ve işlem onayı |

### 2.5 Depo Yönetimi Modülü

| Ekran | Açıklama |
|---|---|
| Stok Görünümü | Depo envanteri ve tüp kategorileri |
| Tüp Arama | Barkod veya seri no ile tüp arama |
| İşlem Geçmişi | Depo içi tüm işlemlerin günlüğü |

---

## 3. Depo Operasyonları Akışı

### Genel İş Akışı

```
Sevkiyattan Dönen Boş Tüpler
    ↓
[Alım] → Gelen Tüpleri Kayıt Et
    ↓
[Kontrol] → Tüp Durumunu Değerlendir
    ↓
├─→ İyi Durum → Depo Envanterine Ekle
├─→ Onarım Gerekli → Onarım Alanına Yönlendir
├─→ Hatalı/İade → İşlem Tamamla
    ↓
[Hazırlama] → Sevkiyat Talebine Göre Tüp Seç
    ↓
Hazırlanan Tüpler → Sevkiyata Gönder
```

---

## 4. Boş Tüp Alım Süreci

### Alım Başlatma

Depo personeli "Alım Beklemede" ekranını açmadan önce cihazın MAC adresi kontrol edilir. MAC adrese atanmış personel değilse oturum açılamaz.

1. Depo personeli "Alım Beklemede" ekranını açar
2. Sevkiyattan dönen irsaliyeler listelenmiş olarak görülür
3. Personel alınacak irsaliyeyi seçer ve "Alıma Başla" butonuna tıklar

### Tüp Okuma ve Alım

1. İrsaliye detay ekranında sevkiyattan gelen tüplerin listesi gösterilir
2. Depo personeli, her tüpün barkodunu tarayarak birer birer alım işlemini gerçekleştirir
3. Her okutma sonrasında sistem tüpü API'ye gönderip durum güncellemesini yapar
4. Barkod tarama modu **tekil okuma** veya **toplu okuma** olabilir

### Alım Kontrolleri

- **Irsaliye Eşleşmesi:** Okutulan tüp, irsaliyede kayıtlı bir tüp ile eşleşmelidir. Eşleşmezse uyarı verilir
- **Eksik/Fazla Tüp:** Tüm beklenen tüpler okutuldu ise tamamlama onayı sunulur; değilse eksik tüpler kaydedilir
- **Çift Alım Önleme:** Aynı tüp iki kez okunamaz

### Alım Onayı

1. Tüm tüpler okutulduktan sonra alım özeti ekranı açılır
2. Alınan tüplerin listesi ve tarih-saat damgası gösterilir
3. Depo personeli "Alımı Onayla" butonuna tıklar
4. Alım verisi API'ye gönderilir ve tüm tüplerin durum bilgileri (gelen, depoda) güncellenir

### Eksik Tüp Ele Alması

- Beklenen tüplerden bazıları alınmamışsa irsaliye "Eksik" olarak işaretlenir
- Eksik tüplerle ilgili bildirim yönetim paneline gönderilir
- Personel isteğe bağlı olarak eksik tüpü sonradan ekleyebilir

---

## 5. Tüp Kontrol ve Muhasebeleştirme

### Kontrol Başlatma

1. Depo personeli "Kontrol Beklemede" ekranını açar
2. Alınan ancak henüz kontrol edilmemiş tüpler listelenmiş olarak görülür
3. Personel kontrol edilecek tüpü seçer

### Tüp Kontrolü

Kontrol formu şu bilgileri içerir:

**Fiziksel Kontrol**
- Tüp kaynağında çatlak/delik var mı?
- Tüp üzerinde deformasyon var mı?
- Valf kötü durumda mı?

**Etiket ve Yazı**
- Ürün etiketi okunabilir mi?
- Ürün kodu doğru mu?

**Tartı (Opsiyonel)**
- Tüpün beklenen ağırlık aralığı içinde mi?

### Kontrol Sonucu Kaydı

Personel kontrol sonucuna göre kategorilendirme yapar:

| Kategori | Açıklama | Sonraki İşlem |
|---|---|---|
| **İyi** | Tüp sağlam ve hazırlanmaya uygun | Depo Envanterine Ekle |
| **Onarım Gerekli** | Küçük hasarlar, valf sorunu | Onarım Alanına Yönlendir |
| **Hatalı/İade** | Ağır hasar, ürün uyuşmazlığı | Müşteriye İade İşlemi |
| **Karantina** | Kontrol Edilememiş | Açıklama İçin Bekleme |

### Kontrol Sonucu Onayı

1. Personel kontrol sonucunu kaydettikten sonra "Tarama" moduna geçer
2. Kontrol edilen tüpün barkodunu okutarak kontrol işlemini onaylar
3. Sistem tüpün durumunu API'ye gönderir
4. Tüp, belirlenen kategoriye göre depo sistemi içinde işaretlenir

---

## 6. Tüp Hazırlama Süreci

### Hazırlama İsteğinin Alınması

1. Depo personeli "Hazırlama İstek Listesi" ekranını açar
2. Sevkiyat tarafından talep edilen ürünler (ürün kodu, miktar) listelenmiş olarak görülür
3. Personel hazırlanması gereken talebi seçer

### Tüp Arama ve Tarama

1. Hazırlama detay ekranında talep edilen tüpün özellikler gösterilir
2. Personel depo sisteminden veya manuel olarak talep edilen tüpü bulur
3. Bulunan her tüpün barkodunu tarayarak hazırlama işlemini başlatır
4. Tarama, **tekil** veya **toplu** yapılabilir

### Hazırlama Kontrolleri

- **Ürün Eşleşmesi:** Okutulan tüp, talep edilen ürün kodunda olmalıdır
- **Durum Kontrolü:** Tüp "İyi" kategorisinde olmalıdır (Onarım Gerekli veya Hatalı tüpler seçilemez)
- **Eksik Ürün:** Talep edilen miktar karşılanamıyorsa bildirim verilir

### Hazırlama Onayı

1. Gerekli miktar hazırlandıktan sonra hazırlama özeti ekranı açılır
2. Hazırlanan tüplerin listesi gösterilir
3. Personel "Hazırlama Tamamla" butonuna tıklar
4. Hazırlama verisi API'ye gönderilir ve tüplerin durumu "hazırlanan" olarak güncellenir
5. Hazırlanan tüpler sevkiyat modülüne aktarılmaya hazırlanır

---

## 7. API Entegrasyon (Depo)

### Temel Prensipler

- Tüm API iletişimi HTTPS üzerinden yapılır
- Bearer token tabanlı kimlik doğrulama kullanılır
- İstekler zaman aşımı süresiyle sınırlandırılır
- Başarısız istekler belirli stratejide yeniden denenir

### Depo Endpoint Grupları

**Alım İşlemleri**
- Gelmesi beklenen irsaliyeler listesi
- İrsaliye detayı (içerideki tüpler)
- Tüp alımı kayıt et (tekil)
- Toplu tüp alımı kayıt et
- Alımı onayla

**Kontrol İşlemleri**
- Kontrol beklemede tüpler listesi
- Tüp kontrol sonucu kayıt et
- Kontrol onayı işle

**Hazırlama İşlemleri**
- Hazırlama talepleri listesi
- Talep detayı
- Tüp hazırlama kaydı (tekil)
- Toplu hazırlama kaydı
- Hazırlamayı onayla

**Stok İşlemleri**
- Depo envanteri sor
- Tüp arama (barkod/seri no)
- Stok güncelle
- İşlem geçmişi

**Barkod İşlemleri**
- Barkod ile tüp sor
- Tüp durumunu güncelle

### İstek / Yanıt Stratejisi

- Tüm API hataları merkezi bir işleyici üzerinden yönetilir
- HTTP 401 alındığında token yenileme mekanizması devreye girer
- HTTP 5xx hatalarında üstel geri çekilme ile yeniden deneme yapılır
- Ağ bağlantısı yoksa işlemler yerel kuyruğa alınır

---

## 8. Veri Modelleri (Depo)

### İrsaliye (Waybill/Shipment)

İrsaliye modeli; irsaliye kimliği, gönderen şoför bilgisi, içerideki tüp listesi, giriş zaman damgası, alım durumu ve personel bilgisini içerir.

### Tüp Durum Geçişi (Cylinder State)

Tüp durum geçişi modeli; tüp seri numarası, eski durum (sevkiyattan dönen), yeni durum (depo alımı/kontrol sonucu), işlem türü, personel, zaman damgası ve açıklamasını içerir.

### Kontrol Kaydı (Inspection Record)

Kontrol kaydı modeli; kontrol kimliği, tüp seri numarası, fiziksel durum notu, kontrol sonucu (İyi/Onarım/Hatalı), personel bilgisi ve kontrol zaman damgasını içerir.

### Hazırlama Talebi (Preparation Request)

Hazırlama talebi modeli; talep kimliği, talep eden (sevkiyat), talep edilen ürün kodu, miktar, talep tarihi, durum (bekleme/hazırlanıyor/tamamlandı) ve hazırlayan personeli içerir.

### Hazırlama Kaydı (Preparation Record)

Hazırlama kaydı modeli; hazırlama kimliği, talep kimliği referansı, hazırlanan tüp listesi, personel bilgisi, tamamlama zaman damgası ve detayları içerir.

### Depo Envanteri (Warehouse Inventory)

Depo envanteri modeli; ürün kodu, toplam tüp sayısı, kategoriye göre dağılım (İyi, Onarım, Hatalı), tarafından düzenlenen envanteri içerir.

---

## 9. Durum Yönetimi (Depo)

### Durum Kategorileri

**Kimlik Doğrulama Durumu**
Depo personeli oturumu, token geçerliliği ve yükleme durumu bu kategoride yönetilir.

**MAC Adres Doğrulama (El Terminali)**
- El terminalinin MAC adresi kontrol edilir
- Personele atanan MAC adres dışında oturum açılamaz
- Farklı MAC adresli cihazdan oturum açmaya çalışırsa sistem reddeder
- Sistem yöneticisine yetkisiz erişim denemesi bildirilir

**Alım Durumu**
Gelmesi beklenen irsaliyeler, mevcut alım işlemi, okutulan tüpler, alım onayı ve API yükleme durumu bu kategoride yönetilir.

**Kontrol Durumu**
Kontrol beklemede tüpler, mevcut kontrol işlemi, kontrol formu verileri, kontrol sonucu seçimi ve API durumu bu kategoride yönetilir.

**Hazırlama Durumu**
Hazırlama talepleri, mevcut hazırlama işlemi, hazırlanan tüpler listesi, hazırlama onayı ve API yükleme durumu bu kategoride yönetilir.

**Depo Envanteri Durumu**
Mevcut stok bilgileri, ürün kategorileri ve real-time sayımlar bu kategoride yönetilir.

**Bağlantı Durumu**
İnternet bağlantısı ve API erişilebilirliği bu kategoride izlenir.

---

## 10. Test Stratejisi (Depo)

### Birim Testler

- Tüp durum geçişi kuralları
- Kontrol kategorilendirme mantığı
- Hazırlama talep eşleştirmesi
- Barcode doğrulama

### Entegrasyon Testleri

- API katmanı iletişimi
- Sevkiyat modülü ile veri sinkronizasyonu
- Yerel depolama ve kuyruk mekanizması
- Offline operasyonlar

### Senaryo Testleri

- Tam alım süreci (başlangıçtan onaylamaya kadar)
- Eksik tüp alım senaryosu
- Tüp kontrol ve kategorilendirme
- Hazırlama talep tamamlama
- Stok envanteri doğruluğu

### Cihaz Testleri

- Hedef el terminali modellerinde gerçek cihaz testleri
- Farklı Android sürümlerinde uyumluluk
- Barcode tarama güvenilirliği
- Zayıf ağ koşullarında offline çalışma
