# İletimerkezi API Dokümantasyonu - Son Güncelleme

## 🔄 Önemli Değişiklik: Telefon Numarası Formatı Düzeltildi

İletimerkezi resmi API dokümantasyonuna göre kod güncellendi.

---

## 📱 Telefon Numarası Formatı

### ❌ ESKİ FORMAT (YANLIŞ):
```
905551234567  # 90 ile başlıyor (YANLIŞ!)
```

### ✅ YENİ FORMAT (DOĞRU):
```
5551234567    # Sadece 10 haneli, 5 ile başlayan numara
```

---

## 🔧 Yapılan Düzeltmeler

### 1. Telefon Formatlaması Güncellendi

**Önceki Kod:**
```python
# Remove leading 0 if exists (Turkish format)
if clean_phone.startswith('0'):
    clean_phone = clean_phone[1:]

# Add country code if not present
if not clean_phone.startswith('90'):
    clean_phone = '90' + clean_phone  # ❌ YANLIŞ!
```

**Güncel Kod:**
```python
# Remove country code (90) if present
if clean_phone.startswith('90'):
    clean_phone = clean_phone[2:]  # ✅ 90'ı KALDIR

# Remove leading 0 if exists (Turkish mobile format: 0555...)
if clean_phone.startswith('0'):
    clean_phone = clean_phone[1:]

# Result: 5551234567 format (10 digits, starting with 5)
```

### 2. XML Yanıt Parslaması Eklendi

API'den gelen XML yanıtları artık doğru şekilde parse ediliyor:

```python
import xml.etree.ElementTree as ET

root = ET.fromstring(response.text)
status_code = root.find('.//status/code').text
status_message = root.find('.//status/message').text

if status_code == '200':
    order_id = root.find('.//order/id').text
    logging.info(f"SMS başarılı! Order ID: {order_id}")
```

### 3. Geliştirilmiş Hata Yönetimi

- ✅ API durum kodları kontrol ediliyor
- ✅ XML parse hataları yakalanıyor
- ✅ Detaylı log mesajları eklendi
- ✅ Telefon numarası validasyonu yapılıyor (10 hane, 5 ile başlamalı)

### 4. Telefon Numarası Validasyonu

```python
# Validate phone format (should be 10 digits starting with 5)
if not clean_phone.startswith('5') or len(clean_phone) != 10:
    logging.error(f"Invalid Turkish phone number format: {to_phone}")
    return False
```

---

## 📋 API Parametreleri (İletimerkezi Dokümantasyonu)

```
GET https://api.iletimerkezi.com/v1/send-sms/get/
```

| Parametre | Değer | Açıklama |
|-----------|-------|----------|
| `key` | API_KEY | İletimerkezi API anahtarı |
| `hash` | API_HASH | Güvenlik hash'i |
| `text` | Mesaj içeriği | URL encode (requests otomatik yapar) |
| `receipents` | **5551234567** | 📱 **10 haneli, 5 ile başlayan** |
| `sender` | FatihSenyuz | Gönderici adı |
| `iys` | 1 | IYS kontrolü aktif |
| `iysList` | BIREYSEL | IYS liste tipi |

---

## ✅ Örnek API İsteği

```
https://api.iletimerkezi.com/v1/send-sms/get/
  ?key=bcfd59782ed2f51f6929a16d77766f44
  &hash=a0b8e9033bbff5003a9676553c6c0f7bf17401a24443dacc7a96ade0157d5ec4
  &text=Royal%20Koltuk%20Y%C4%B1kama%20-%20Randevunuz%20olu%C5%9Fturuldu
  &receipents=5551234567
  &sender=FatihSenyuz
  &iys=1
  &iysList=BIREYSEL
```

---

## 📱 Telefon Formatı Dönüşüm Örnekleri

| Girdi | İşlem | Çıktı |
|-------|-------|-------|
| `05551234567` | 0 kaldır | `5551234567` ✅ |
| `905551234567` | 90 kaldır | `5551234567` ✅ |
| `+905551234567` | +90 kaldır | `5551234567` ✅ |
| `0 555 123 45 67` | Boşlukları temizle, 0 kaldır | `5551234567` ✅ |
| `5551234567` | Zaten doğru | `5551234567` ✅ |

---

## 📄 API Yanıt Örnekleri

### Başarılı Yanıt:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<response>
  <status>
    <code>200</code>
    <message>İşlem Başarılı</message>
  </status>
  <order>
    <id>323223</id>
  </order>
</response>
```

### Hatalı Yanıt:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<response>
  <status>
    <code>452</code>
    <message>Mesaj alıcıları hatalı</message>
  </status>
</response>
```

---

## 🎯 Hata Kodları (İletimerkezi)

| Kod | Mesaj | Açıklama |
|-----|-------|----------|
| 200 | İşlem Başarılı | ✅ SMS gönderildi |
| 401 | Üyelik bilgileri hatalı | API key veya hash yanlış |
| 402 | Bakiye yetersiz | SMS kredisi bitti |
| 450 | Gönderilen başlık kullanıma uygun değil | Sender ID onaylanmamış |
| 452 | Mesaj alıcıları hatalı | Telefon numarası formatı yanlış |
| 453 | Sipariş boyutu aşıldı | Mesaj çok uzun (7 SMS) |
| 468 | IYS ayarı eksik | iys parametresi gerekli |
| 469 | IYS listesi seçilmeli | iysList: BIREYSEL veya TACIR |

---

## 🧪 Test Sonuçları

Tüm telefon formatları başarıyla dönüştürülüyor:

```
✅ 05551234567       -> 5551234567
✅ 5551234567        -> 5551234567
✅ +905551234567     -> 5551234567
✅ 0 555 123 45 67   -> 5551234567
✅ 905551234567      -> 5551234567
```

---

## 🚀 Kullanıma Hazır

Backend servisi güncellenmiş kodla çalışıyor:
- ✅ Telefon formatı: **5xxxxxxxxx** (dokümantasyona uygun)
- ✅ XML yanıt parse ✓
- ✅ Detaylı hata loglama ✓
- ✅ Sender ID: **FatihSenyuz**

---

**Son Güncelleme**: 29 Ekim 2025 - İletimerkezi API dokümantasyonuna tam uyumlu
