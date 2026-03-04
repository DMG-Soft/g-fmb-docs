# Başlangıç Kılavuzu

G-FMB Converter'ı kullanmaya başlamak için bu kılavuzu takip edin.

## G-FMB Nedir?

G-FMB Converter, Oracle Forms 6i binary `.fmb` dosyalarını modern JSON formatına dönüştüren bir araçtır. Bu sayede:

- Binary dosyaları okunabilir ve düzenlenebilir hale getirir
- PL/SQL trigger'larını modern bir editörde düzenlemenizi sağlar
- Değişiklikleri tekrar `.fmb` formatına geri dönüştürür (round-trip engineering)

## Kullanım Yöntemleri

### 1. Web Editör (g-fmb.com)

En hızlı başlangıç yöntemi. Kurulum gerektirmez.

1. [g-fmb.com](https://g-fmb.com) adresine gidin
2. "Kayıt Ol" butonuyla ücretsiz hesap oluşturun
3. Dashboard'dan "Düzenleyici" sekmesine geçin
4. `.fmb` veya `.fmb.json` dosyanızı sürükleyip bırakın
5. Sol panelde modül yapısını, sağ panelde PL/SQL kodunu düzenleyin
6. "JSON İndir" veya "FMB Oluştur" butonlarıyla dışa aktarın

### 2. VS Code / Cursor Extension

Yerel geliştirme ortamınızda çalışmak için:

1. VS Code veya Cursor'da Extensions panelini açın
2. "G-FMB Converter" arayın ve yükleyin
3. Bir `.fmb` dosyasına sağ tıklayıp "G-FMBConverter: Open FMB / JSON File" seçin
4. Sidebar'daki G-FMB panelinden modül yapısını inceleyin

### 3. Komut Satırı (FmbTool)

Windows üzerinde doğrudan dönüşüm için:

```bash
# FMB → JSON dönüşümü
FmbTool.exe input.fmb output/

# JSON → FMB geri oluşturma
FmbTool.exe import source.fmb module.json output.fmb
```

## Desteklenen Dosya Türleri

| Uzantı | Açıklama |
|--------|----------|
| `.fmb` | Oracle Forms 6i binary modül dosyası |
| `.fmb.json` | G-FMB JSON formatında modül dosyası |

## Sonraki Adımlar

- [Web Editör Kullanımı](web-editor.md) — Detaylı web editör rehberi
- [FMB JSON Formatı](fmb-json-format.md) — JSON dosya yapısı referansı
- [SSS](faq.md) — Sık sorulan sorular
