# TGS — API Servis Gereksinimleri

## İçindekiler

1. [API Genel Yapısı](#1-api-genel-yapısı)
2. [Proje Yapısı](#2-proje-yapısı)
3. [Kimlik Doğrulama](#3-kimlik-doğrulama)
4. [Tüp İşlemleri](#4-tüp-işlemleri)
5. [Teslimat İşlemleri](#5-teslimat-işlemleri)
6. [Depo İşlemleri](#6-depo-işlemleri)
7. [Hata Yönetimi](#7-hata-yönetimi)
8. [Güvenlik](#8-güvenlik)
9. [Cluster & Redis](#9-cluster--redis)
10. [Performans](#10-performans)

---

## 1. API Genel Yapısı

### Base URL

```
Geliştirme: http://localhost:3001/api/v1
Production: https://api.tgs.com/api/v1
```

### Yanıt Formatı

```json
{
  "success": true,
  "statusCode": 200,
  "message": "İşlem başarılı",
  "data": { ... },
  "pagination": {
    "currentPage": 1,
    "pageSize": 20,
    "totalItems": 100,
    "totalPages": 5
  },
  "timestamp": "2026-06-07T10:30:00Z"
}
```

### Hata Formatı

```json
{
  "success": false,
  "statusCode": 400,
  "message": "Hata açıklaması",
  "errors": [
    {
      "code": "ERROR_CODE",
      "field": "fieldName",
      "message": "Detaylı hata"
    }
  ],
  "timestamp": "2026-06-07T10:30:00Z"
}
```

---

## 2. Proje Yapısı

```
/website/src/
├── system/
│   ├── server/api.js           # API sunucu yapılandırması
│   └── config/
│       └── index.js            # API versiyon, CORS ayarları
├── routes/api/
│   └── index.js                # API rotaları
├── controllers/api/            # API kontrolleri
├── middleware/
│   ├── apiAuth.js              # JWT doğrulama
│   ├── errorHandler.js         # Hata yakalama
│   └── encryption.js           # Veri şifreleme
├── utils/
│   ├── responseHelper.js       # API yanıt yardımcıları
│   └── cluster.js              # Cluster yönetimi
└── models/                     # Mongoose modelleri
```

### API Konfigürasyonu (`config/index.js`)

```javascript
API: {
    VERSION: 'v1',
    CORS: {
        ORIGIN: 'http://localhost:3001',
        CREDENTIALS: true
    }
}
```

---

## 3. Kimlik Doğrulama

### Endpoint'ler

| Method | Endpoint | Açıklama |
|--------|----------|----------|
| POST | `/auth/login` | Giriş yap |
| POST | `/auth/refresh` | Token yenile |
| POST | `/auth/logout` | Çıkış yap |

### Giriş İsteği

```http
POST /api/v1/auth/login
Content-Type: application/json
X-Device-MAC: AA:BB:CC:DD:EE:FF

{
  "username": "driver001",
  "password": "securePassword123",
  "macAddress": "AA:BB:CC:DD:EE:FF"
}
```

### Başarılı Yanıt

```json
{
  "success": true,
  "statusCode": 200,
  "message": "Giriş başarılı",
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
    "expiresIn": 3600,
    "user": {
      "id": "usr_123",
      "name": "Ahmet Yılmaz",
      "role": "driver",
      "macAddress": "AA:BB:CC:DD:EE:FF"
    }
  },
  "timestamp": "2026-06-07T10:30:00Z"
}
```

### JWT Token Kullanımı

```http
GET /api/v1/cylinders/scan
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
X-Device-MAC: AA:BB:CC:DD:EE:FF
```

### Kimlik Doğrulama Hataları

| Kod | HTTP | Açıklama |
|-----|------|----------|
| AUTH_INVALID_CREDENTIALS | 401 | Geçersiz kullanıcı adı/şifre |
| AUTH_ACCOUNT_LOCKED | 403 | Hesap kilitli |
| AUTH_MAC_MISMATCH | 403 | MAC adres uyuşmuyor |
| AUTH_TOKEN_EXPIRED | 401 | Token süresi doldu |
| AUTH_TOKEN_INVALID | 401 | Geçersiz token |

---

## 4. Tüp İşlemleri

### Endpoint'ler

| Method | Endpoint | Açıklama |
|--------|----------|----------|
| GET | `/cylinders/scan/:barcode` | Barkod ile tüp sorgula |
| POST | `/cylinders/status` | Tüp durumunu güncelle |
| GET | `/cylinders/:id` | Tüp detayı getir |

### Barkod ile Sorgulama

```http
GET /api/v1/cylinders/scan/123456789012
Authorization: Bearer {token}
```

### Yanıt

```json
{
  "success": true,
  "data": {
    "serialNumber": "TGS-2024-001",
    "barcode": "123456789012",
    "productName": "10kg LPG Tüp",
    "productCode": "LPG-10",
    "gasType": "LPG",
    "capacity": 10,
    "currentStatus": "full",
    "lastFillDate": "2026-05-15",
    "assignedCompany": {
      "id": "comp_123",
      "name": "ABC Ticaret"
    },
    "manufactureDate": "2023-01-10",
    "calibrationDate": "2026-01-10"
  }
}
```

### Durum Güncelleme

```http
POST /api/v1/cylinders/status
Authorization: Bearer {token}

{
  "serialNumber": "TGS-2024-001",
  "oldStatus": "full",
  "newStatus": "empty",
  "reason": "Teslimat tamamlandı",
  "operationType": "delivery",
  "personnelId": "usr_123",
  "timestamp": "2026-06-07T10:30:00Z"
}
```

### Tüp Durumları

| Durum | Açıklama |
|-------|----------|
| `full` | Dolu - teslimata hazır |
| `empty` | Boş - müşteride/deponda |
| `in_transit` | Yolda - teslimatta |
| `inspection_pending` | Kontrol bekliyor |
| `repair_required` | Onarım gerekli |
| `quarantine` | Karantina |
| `damaged` | Hasarlı/iade |

---

## 5. Teslimat İşlemleri

### Endpoint'ler

| Method | Endpoint | Açıklama |
|--------|----------|----------|
| GET | `/deliveries` | Şoför teslimatlarını listele |
| GET | `/deliveries/:id` | Teslimat detayı |
| POST | `/deliveries/:id/complete` | Teslimat tamamla |
| POST | `/deliveries/:id/cancel` | Teslimat iptal |

### Teslimat Listesi

```http
GET /api/v1/deliveries?date=2026-06-07&status=pending
Authorization: Bearer {token}
```

### Yanıt

```json
{
  "success": true,
  "data": {
    "deliveries": [
      {
        "id": "del_123",
        "targetCompany": "ABC Ticaret",
        "address": "İstanbul, Kadıköy...",
        "phone": "0555 123 4567",
        "cylinderCount": 5,
        "status": "pending",
        "routeOrder": 1,
        "plannedTimeWindow": "09:00-12:00"
      }
    ],
    "pagination": {
      "currentPage": 1,
      "pageSize": 20,
      "totalItems": 15,
      "totalPages": 1
    }
  }
}
```

### Teslimat Tamamlama

```http
POST /api/v1/deliveries/del_123/complete
Authorization: Bearer {token}

{
  "deliveredCylinders": [
    {
      "serialNumber": "TGS-2024-001",
      "quantity": 2,
      "deliveryTime": "2026-06-07T11:30:00Z"
    }
  ],
  "emptyCylinders": [
    {
      "serialNumber": "TGS-2023-045",
      "quantity": 2,
      "collectionTime": "2026-06-07T11:35:00Z"
    }
  ],
  "waybill": {
    "customerSignature": "base64_encoded_image",
    "notes": "Teslimat başarılı",
    "location": {
      "lat": 41.0082,
      "lng": 28.9784
    }
  }
}
```

---

## 6. Depo İşlemleri

### Endpoint'ler

| Method | Endpoint | Açıklama |
|--------|----------|----------|
| GET | `/warehouse/waybills` | Bekleyen irsaliyeler |
| GET | `/warehouse/waybills/:id` | İrsaliye detayı |
| POST | `/warehouse/receive` | Tüp alımı kaydet |
| POST | `/warehouse/bulk-receive` | Toplu tüp alımı |
| POST | `/warehouse/inspection` | Kontrol sonucu kaydet |
| GET | `/warehouse/inventory` | Depo envanteri |

### İrsaliye Listesi

```http
GET /api/v1/warehouse/waybills?status=pending
Authorization: Bearer {token}
```

### Depo Alımı

```http
POST /api/v1/warehouse/receive
Authorization: Bearer {token}

{
  "waybillId": "way_123",
  "cylinderSerial": "TGS-2024-001",
  "receiveTime": "2026-06-07T10:30:00Z",
  "personnelId": "usr_456"
}
```

### Kontrol Sonucu

```http
POST /api/v1/warehouse/inspection
Authorization: Bearer {token}

{
  "cylinderSerial": "TGS-2024-001",
  "resultCategory": "good",
  "details": {
    "physicalCondition": "İyi",
    "valveCondition": "Çalışır durumda",
    "labelReadability": "OK",
    "weight": 10.2,
    "notes": "Normal aşınma"
  },
  "inspectorId": "usr_456",
  "inspectionTime": "2026-06-07T11:00:00Z"
}
```

### Kontrol Kategorileri

| Kategori | Sonuç |
|----------|-------|
| `good` | Depo envanterine ekle |
| `repair_required` | Onarım alanına yönlendir |
| `damaged` | Müşteriye iade süreci |
| `quarantine` | Karantina - tekrar kontrol |

---

## 7. Hata Yönetimi

### HTTP Durum Kodları

| Kod | Anlamı |
|-----|--------|
| 200 | Başarılı |
| 201 | Oluşturuldu |
| 400 | Geçersiz istek |
| 401 | Yetkisiz (token) |
| 403 | Yasak (yetki/rol) |
| 404 | Bulunamadı |
| 409 | Çakışma (duplicate) |
| 422 | İş mantığı hatası |
| 429 | Rate limit aşıldı |
| 500 | Sunucu hatası |
| 503 | Servis kullanılamaz |

### Uygulama Hata Kodları

```javascript
// Kimlik Doğrulama
AUTH_INVALID_CREDENTIALS    // Geçersiz kimlik
AUTH_ACCOUNT_LOCKED         // Hesap kilitli
AUTH_MAC_MISMATCH           // MAC uyuşmazlığı
AUTH_TOKEN_EXPIRED          // Token süresi doldu
AUTH_TOKEN_INVALID          // Geçersiz token
AUTH_UNAUTHORIZED_MAC       // Yetkisiz MAC

// Tüp İşlemleri
CYLINDER_NOT_FOUND          // Tüp bulunamadı
CYLINDER_INVALID_BARCODE    // Geçersiz barkod
CYLINDER_DUPLICATE_SCAN     // Çift tarama
CYLINDER_INVALID_STATE      // Geçersiz durum

// Teslimat
DELIVERY_NOT_FOUND          // Teslimat bulunamadı
DELIVERY_MISMATCH           // Tüp teslimatla eşleşmiyor
DELIVERY_ALREADY_COMPLETED  // Zaten tamamlanmış
DELIVERY_EMPTY_LIST         // Boş liste

// Depo
WAYBILL_NOT_FOUND           // İrsaliye bulunamadı
RECEIPT_DUPLICATE           // Çift alım
INSPECTION_INVALID_CATEGORY // Geçersiz kategori
STOCK_INSUFFICIENT          // Stok yetersiz
```

---

## 8. Güvenlik

### Rate Limiting

```javascript
// 15 dakikada 100 istek / IP
windowMs: 15 * 60 * 1000
max: 100
```

### CORS Ayarları

```javascript
{
  origin: 'http://localhost:3001',
  credentials: true
}
```

### Güvenlik Middleware'leri

| Middleware | Amaç |
|------------|------|
| Helmet | HTTP header güvenliği |
| express-rate-limit | DDoS koruması |
| apiAuth | JWT doğrulama |
| encryption | Veri şifreleme |

---

## 9. Cluster & Redis

### Cluster Yapısı

```javascript
// /website/src/utils/cluster.js
- Master: Worker yönetimi
- Worker: API sunucu (Express)
- Worker sayısı: os.cpus().length
- Otomatik restart: Evet
- Graceful shutdown: 10sn timeout
```

### Redis Kullanımı

| Amaç | Açıklama | TTL |
|------|----------|-----|
| Session | Kullanıcı oturumları | 1 saat |
| JWT Blacklist | İptal token listesi | Token süresi |
| Rate Limit | İstek sayacı | 15 dk |
| API Cache | Sık sorgulanan veriler | 5 dk |

### Redis Config

```javascript
// Redis bağlantısı
{
  host: process.env.REDIS_HOST || 'localhost',
  port: process.env.REDIS_PORT || 6379,
  password: process.env.REDIS_PASSWORD
}
```

### Cluster + Redis Senkronizasyon

```
Tüm worker'lar aynı Redis sunucuya bağlanır:
- Session verileri paylaşılır
- Rate limit tüm worker'larda ortak
- Cache verileri senkronize
```

---

## 10. Performans

### Hedefler

| Metrik | Hedef |
|--------|-------|
| Barkod sorgulama | < 500ms |
| Teslimat listesi | < 1sn |
| Token yenileme | < 200ms |
| Tüp alımı | < 500ms |

### Optimizasyonlar

| Teknik | Açıklama |
|--------|----------|
| MongoDB Index | Barkod, seri no, durum alanlarında |
| Redis Cache | Sık sorgulanan veriler |
| Pagination | Tüm liste endpoint'lerinde |
| Connection Pool | Mongoose pool boyutu: 10-50 |

### Başarısız İstek Stratejisi

```javascript
// Mobil taraf yeniden deneme:
503, network errors → 3 deneme (exponential backoff)
401, 403, 404, 422 → Yeniden deneme yapma
```

---

## Özet

- **Base URL**: `/api/v1`
- **Format**: JSON
- **Auth**: JWT + MAC adres doğrulama
- **Cluster**: Node.js cluster (çok çekirdekli)
- **Cache**: Redis (session, rate limit, cache)
- **DB**: MongoDB + Mongoose
- **Rate Limit**: 100 istek/15dk/IP
- **Yanıt Süresi**: < 1sn (p95)
