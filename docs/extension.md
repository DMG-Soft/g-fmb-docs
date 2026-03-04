# VS Code / Cursor Extension Kullanımı

G-FMB Converter extension'ı ile VS Code veya Cursor IDE içinden Oracle Forms FMB dosyalarıyla çalışabilirsiniz.

## Kurulum

1. VS Code veya Cursor'da Extensions panelini açın (`Ctrl+Shift+X`)
2. "G-FMB Converter" arayın
3. "Install" butonuna tıklayın

Alternatif olarak [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=g-fmb-converter.g-fmb-converter) sayfasından yükleyebilirsiniz.

## Temel Kullanım

### FMB / JSON Dosyası Açma

- Komut paletini açın (`Ctrl+Shift+P`)
- "G-FMBConverter: Open FMB / JSON File" yazın
- Dosyanızı seçin

Veya sidebar'daki G-FMB panelinde "Browse" butonunu kullanın.

### Modül Yapısı

Sol sidebar'daki G-FMB panelinde modülün ağaç yapısını görebilirsiniz:

- **Module** — Genel modül bilgileri
- **Blocks** — Data block'lar
- **Items** — Form öğeleri (text, button, vb.)
- **Triggers** — PL/SQL trigger'ları
- **Alerts** — Uyarı pencereleri
- **Program Units** — PL/SQL program birimleri

### FMB Dışa Aktarma

1. Komut paletinden "G-FMBConverter: Export FMB" seçin
2. Düzenlenmiş JSON, FMB binary'ye dönüştürülür
3. Çıktı dosyası aynı dizine kaydedilir

## Ayarlar

| Ayar | Açıklama | Varsayılan |
|------|----------|------------|
| `gFmbConverter.apiUrl` | API sunucu adresi | `https://g-fmb.com/api` |
| `gFmbConverter.language` | Arayüz dili (tr, en, de) | `en` |
| `gFmbConverter.fmbToolPath` | Yerel FmbTool.exe yolu | (boş) |

## Dönüşüm Önceliği

Extension, FMB dönüşümü için şu sırayı izler:

1. **Yerel FmbTool** — `fmbToolPath` ayarlanmışsa önce yerel araç denenir
2. **Cloud FmbTool API** — Fly.io üzerindeki dönüşüm servisi
3. **Web API** — g-fmb.com üzerindeki ana API (giriş gerektirir)
