# API Referansı

G-FMB Converter REST API dokümantasyonu.

## Base URL

```
https://g-fmb.com/api
```

## Kimlik Doğrulama

API istekleri için NextAuth session cookie'si gereklidir. Oturum açtıktan sonra tarayıcı otomatik olarak cookie'yi gönderir.

## Endpoints

### FMB Dönüşümü

#### POST `/fmb/convert`

FMB binary dosyasını JSON formatına dönüştürür.

**İstek:** `multipart/form-data`

| Alan | Tür | Açıklama |
|------|-----|----------|
| `file` | File | `.fmb` dosyası |

**Yanıt:** `200 OK`

```json
{
  "module": {
    "Module": {
      "Name": "...",
      "Blocks": [...]
    }
  }
}
```

---

#### POST `/fmb/export`

JSON modülünden FMB binary dosyası oluşturur.

**İstek:** `application/json`

```json
{
  "module": { "Module": { ... } },
  "sourceFmb": "<base64-encoded-original-fmb>",
  "fileName": "output.fmb"
}
```

**Yanıt:** `application/octet-stream` (binary FMB dosyası)

---

#### POST `/fmb/validate`

JSON modülünü doğrular.

**İstek:** `application/json`

```json
{
  "module": { "Module": { ... } }
}
```

**Yanıt:**

```json
{
  "valid": true,
  "errors": [],
  "warnings": []
}
```

## Hata Kodları

| Kod | Açıklama |
|-----|----------|
| `400` | Geçersiz istek (eksik veya hatalı parametreler) |
| `401` | Kimlik doğrulama gerekli |
| `403` | Yetkisiz erişim |
| `413` | Dosya çok büyük |
| `429` | İstek limiti aşıldı |
| `500` | Sunucu hatası |
