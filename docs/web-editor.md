# Web Editör Kullanımı

G-FMB Web Editör, tarayıcınızdan doğrudan Oracle Forms FMB dosyalarını düzenlemenizi sağlar.

## Arayüz

Web editör, VS Code benzeri bir arayüze sahiptir:

- **Sol Panel** — Modül ağaç yapısı (Blocks, Items, Triggers, vb.)
- **Merkez Panel** — JSON editörü veya PL/SQL editörü
- **Alt Bar** — Durum çubuğu (dosya adı, satır/sütun, mod)
- **Üst Toolbar** — Dosya işlemleri (içe aktarma, dışa aktarma, doğrulama)

## Dosya Yükleme

1. Toolbar'daki "FMB İçe Aktar" veya "JSON İçe Aktar" butonunu tıklayın
2. `.fmb` veya `.fmb.json` dosyanızı seçin
3. Dosya otomatik olarak JSON formatına dönüştürülür ve editörde açılır

## Düzenleme

### JSON Düzenleme
- Sol paneldeki ağaç yapısından bir öğe seçin
- Sağ panelde JSON içeriğini düzenleyin
- Değişiklikler otomatik kaydedilir

### PL/SQL Düzenleme
- Trigger'lara tıkladığınızda PL/SQL editörü açılır
- Syntax highlighting ve otomatik girintileme desteklenir

## Dışa Aktarma

| Buton | İşlev |
|-------|-------|
| **JSON İndir** | Düzenlenmiş JSON dosyasını indirir |
| **FMB Oluştur** | JSON'dan binary FMB dosyası oluşturur ve indirir |

## Doğrulama

"Doğrula" butonuyla JSON yapısının geçerliliğini kontrol edebilirsiniz. Doğrulama şunları kontrol eder:

- JSON sözdizimi doğruluğu
- PL/SQL trigger'larındaki BEGIN/END blok eşleşmeleri
- Gerekli alanların varlığı
