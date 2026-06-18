# TGS — Web ve API Servis Mimarisi

## İçindekiler

1. [Proje Yapısı](#1-proje-yapısı)
2. [Teknoloji Stack](#2-teknoloji-stack)
3. [Servisler ve Portlar](#3-servisler-ve-portlar)
4. [Cluster (Çok Çekirdekli) Yapı](#4-cluster-çok-çekirdekli-yapı)
5. [Redis Entegrasyonu](#5-redis-entegrasyonu)
6. [Veritabanı](#6-veritabanı)
7. [Güvenlik](#7-güvenlik)
8. [Logging](#8-logging)
9. [Başlatma](#9-başlatma)
10. [Ortam Değişkenleri](#10-ortam-değişkenleri)

---

## 1. Proje Yapısı

```
/website
├── src/
│   ├── system/
│   │   ├── app.js              # Ana başlatma dosyası
│   │   ├── config/
│   │   │   ├── index.js        # Genel yapılandırma
│   │   │   └── db.js           # MongoDB bağlantısı
│   │   └── server/
│   │       ├── main.js         # Ana web sunucusu (Port 3000)
│   │       ├── api.js          # API sunucusu (Port 3001)
│   │       └── dashboard.js    # Dashboard sunucusu (Port 3002)
│   ├── utils/
│   │   ├── cluster.js          # Cluster yönetimi
│   │   ├── logger.js           # Winston logger
│   │   ├── responseHelper.js   # API yanıt formatları
│   │   └── auth/               # Google OAuth yardımcıları
│   ├── routes/
│   │   ├── main/               # Ana site rotaları
│   │   ├── api/                # API rotaları
│   │   └── dashboard/          # Dashboard rotaları
│   ├── controllers/
│   │   ├── main/               # Ana site kontrolleri
│   │   ├── api/                # API kontrolleri
│   │   └── dashboard/          # Dashboard kontrolleri
│   ├── models/                 # Mongoose modelleri
│   ├── middleware/
│   │   ├── auth.js             # JWT kimlik doğrulama
│   │   ├── apiAuth.js          # API auth middleware
│   │   ├── adminAuth.js        # Admin yetkilendirme
│   │   ├── permission.js       # Rol tabanlı yetki
│   │   ├── errorHandler.js     # Hata yakalama
│   │   └── encryption.js       # Veri şifreleme
│   ├── views/                  # EJS şablonları
│   └── public/                 # Statik dosyalar
├── package.json
└── web.md                      # Bu döküman
```

---

## 2. Teknoloji Stack

| Katman | Teknoloji | Amaç |
|--------|-----------|------|
| Runtime | Node.js 18+ | JavaScript çalışma ortamı |
| Framework | Express.js 5.x | Web framework |
| Database | MongoDB + Mongoose 9.x | NoSQL veritabanı |
| Cache | Redis | Session & veri önbellekleme |
| Template | EJS 4.x | HTML şablon motoru |
| Auth | JWT + Passport.js | Kimlik doğrulama |
| Security | Helmet.js + express-rate-limit | Güvenlik middleware |
| Logging | Winston 3.x | Log yönetimi |
| I18n | i18n | Çoklu dil desteği |
| Email | Nodemailer | E-posta gönderimi |

---

## 3. Servisler ve Portlar

| Port | Servis | Açıklama | Cluster |
|------|--------|----------|---------|
| 3000 | Ana Web Sitesi | TGS Kurumsal sitesi (EJS) | ✅ Evet |
| 3001 | API Servisi | REST API endpoints | ✅ Evet |
| 3002 | Dashboard | Admin kontrol paneli | ✅ Evet |

### Servis Özellikleri

**Ana Web Sitesi (3000)**
- EJS template engine
- Çoklu tema desteği (test1, test2, test3)
- i18n çoklu dil desteği (TR/EN)
- Statik dosya sunumu
- SEO optimizasyonu

**API Servisi (3001)**
- RESTful API
- JWT kimlik doğrulama
- Rate limiting (15dk'da 100 istek/IP)
- CORS desteği
- API versiyonlama (/api/v1)

**Dashboard (3002)**
- Admin yönetim paneli
- Kullanıcı yönetimi
- Rol ve yetki yönetimi
- Real-time bildirimler

---

## 4. Cluster (Çok Çekirdekli) Yapı

Sistem Node.js `cluster` modülü ile çok çekirdekli çalışır.

### Cluster Mimari

```
┌─────────────────────────────────────────┐
│         Master Process                  │
│         (PID: 1000)                     │
│  - Veritabanı bağlantısı (tek)          │
│  - Worker yönetimi                      │
└────────────┬────────────────────────────┘
             │
    ┌────────┼────────────────────────┐
    │        │                        │
┌───▼───┐ ┌──▼───┐ ┌──▼───┐       ┌───▼───┐
│Work-1 │ │Work-2│ │Work-3│  ...  │Work-N │
│Port   │ │Port  │ │Port  │       │Port   │
│3000   │ │3001  │ │3002  │       │Tümü   │
└───────┘ └──────┘ └──────┘       └───────┘

N = CPU çekirdek sayısı
```

### Cluster Özellikleri

- **Worker Sayısı**: CPU çekirdek sayısı kadar (`os.cpus().length`)
- **Otomatik Restart**: Çöken worker otomatik yeniden başlatılır
- **Graceful Shutdown**: SIGTERM/SIGINT ile düzgün kapanma
- **Master İşlemler**: Veritabanı bağlantısı master'da tek sefer yapılır

### Cluster Modül (`src/utils/cluster.js`)

```javascript
// Özellikler:
- Master: Worker fork yönetimi
- Worker: Express sunucu başlatma
- Message passing: Worker hazır bildirimi
- Graceful shutdown: 10sn timeout
- Otomatik recovery: Worker ölünce yeniden fork
```

---

## 5. Redis Entegrasyonu

Redis, session yönetimi ve önbellekleme için kullanılır.

### Redis Kullanım Alanları

| Alan | Amaç | TTL |
|------|------|-----|
| Session Store | Kullanıcı oturumları | 1 saat |
| JWT Blacklist | İptal edilmiş token'lar | Token süresi |
| API Rate Limit | İstek sayacı | 15 dk |
| Cache | Sık erişilen veriler | 5 dk |
| Real-time Data | Anlık durum bilgileri | 1 dk |

### Redis Konfigürasyon

```javascript
// config/index.js
REDIS: {
    HOST: process.env.REDIS_HOST || 'localhost',
    PORT: process.env.REDIS_PORT || 6379,
    PASSWORD: process.env.REDIS_PASSWORD,
    DB: 0
}
```

### Cluster + Redis Senkronizasyon

```
┌─────────────────────────────────────────┐
│            Redis Server                 │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐   │
│  │ Session │ │  Cache  │ │  Lock   │   │
│  │  Store  │ │  Data   │ │Service  │   │
│  └────┬────┘ └────┬────┘ └────┬────┘   │
└───────┼──────────┼──────────┼──────────┘
        │          │          │
   ┌────┴──────────┴──────────┴────┐
   │                               │
┌──▼───┐ ┌──▼───┐ ┌──▼───┐    ┌───▼───┐
│Work-1│ │Work-2│ │Work-3│    │Work-N │
└──────┘ └──────┘ └──────┘    └───────┘

Tüm worker'lar aynı Redis'e bağlanır
```

---

## 6. Veritabanı

### MongoDB Bağlantısı

```javascript
// config/db.js
URI: mongodb://localhost:27017/myapp
```

### Database Modelleri

| Model | Açıklama |
|-------|----------|
| User | Kullanıcı hesapları ve yetkiler |
| Notification | Sistem bildirimleri |

### Bağlantı Yönetimi

- **Master**: Bağlantı havuzu yönetimi
- **Worker**: Mongoose disconnect graceful shutdown'da
- **Backup**: İsteğe bağlı replica set desteği

---

## 7. Güvenlik

### Kimlik Doğrulama Katmanları

1. **JWT Token**
   - Erişim token'ı: 1 saat
   - Refresh token: Opsiyonel
   - Secret: 32+ karakter

2. **MAC Adres Doğrulama** (El terminali için)
   - Her cihaz benzersiz MAC ile kayıtlı
   - Token içinde MAC bilgisi
   - Çift oturum engelleme

3. **Rol Tabanlı Yetkilendirme (RBAC)**
   - Admin, User, Driver rolleri
   - Modül bazlı izinler
   - Permission middleware

### Güvenlik Önlemleri

| Önlem | Açıklama |
|-------|----------|
| Helmet.js | HTTP header güvenliği |
| Rate Limiting | 100 istek/15dk/IP |
| CORS | Belirli origin'lere izin |
| Input Validation | Express-validator |
| Encryption | AES-256 veri şifreleme |
| HTTPS | Production zorunlu |

---

## 8. Logging

### Log Seviyeleri

| Seviye | Kullanım |
|--------|----------|
| ERROR | Hatalar, exceptions |
| WARN | Uyarılar |
| INFO | Başarılı işlemler |
| SUCCESS | Başarı durumları (özel) |
| DEBUG | Geliştirme bilgileri |

### Log Formatı (Winston)

```json
{
  "timestamp": "2026-06-07T10:30:00Z",
  "level": "INFO",
  "message": "Worker 1234 ready",
  "service": "api|dashboard|main",
  "pid": 1234
}
```

---

## 9. Başlatma

### Geliştirme Ortamı

```bash
cd /website
npm run dev          # Node --watch modu
```

### Production Ortamı

```bash
cd /website
npm start            # Cluster modda başlat
```

### Başlatma Akışı

```
1. Master process başlatılır
2. MongoDB bağlantısı kurulur (master'da tek)
3. Worker'lar fork edilir (CPU sayısı kadar)
4. Her worker:
   - Express app oluşturur
   - Port dinlemeye başlar
   - Master'a 'ready' bildirimi gönderir
5. Tüm worker'lar hazır olduğunda sistem aktif
```

---

## 10. Ortam Değişkenleri

### Gerekli Değişkenler

| Değişken | Varsayılan | Açıklama |
|----------|------------|----------|
| `NODE_ENV` | development | development / production |
| `PORT_MAIN` | 3000 | Ana site portu |
| `PORT_API` | 3001 | API portu |
| `PORT_DASHBOARD` | 3002 | Dashboard portu |
| `DB_URI` | - | MongoDB bağlantı URI |
| `REDIS_HOST` | localhost | Redis sunucu |
| `REDIS_PORT` | 6379 | Redis port |
| `REDIS_PASSWORD` | - | Redis şifre |
| `JWT_SECRET` | - | JWT anahtarı |
| `GOOGLE_CLIENT_ID` | - | Google OAuth ID |
| `GOOGLE_CLIENT_SECRET` | - | Google OAuth Secret |
| `SMTP_HOST` | - | E-posta sunucu |
| `SMTP_USER` | - | E-posta kullanıcı |
| `SMTP_PASS` | - | E-posta şifre |

### .env Örneği

```env
# Ortam
NODE_ENV=production

# Portlar
PORT_MAIN=3000
PORT_API=3001
PORT_DASHBOARD=3002

# Veritabanı
DB_URI=mongodb://localhost:27017/tgs_production

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=your_secure_password

# Güvenlik
JWT_SECRET=your_32_char_jwt_secret_key

# OAuth
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

# Email
SMTP_HOST=smtp.gmail.com
SMTP_USER=your@email.com
SMTP_PASS=your_app_password
```

---

## Özet

- **Proje**: `/website` klasöründe Node.js + Express
- **Servisler**: 3000 (Web), 3001 (API), 3002 (Dashboard)
- **Cluster**: Node.js cluster modülü ile çok çekirdekli
- **Cache**: Redis ile session ve veri önbellekleme
- **DB**: MongoDB + Mongoose ODM
- **Template**: EJS motoru ile dinamik sayfalar
- **Auth**: JWT + Passport.js + RBAC
