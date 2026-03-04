# G-FMB Converter

**Oracle Forms FMB Modernization Tool by [DMGSoft](https://g-fmb.com)**

G-FMB Converter, Oracle Forms 6i `.fmb` dosyalarını JSON formatına dönüştürmenizi, düzenlemenizi ve geri oluşturmanızı sağlayan modern bir araçtır.

---

## Özellikler

- **FMB → JSON dönüşümü** — Binary FMB dosyalarını okunabilir JSON'a çevirir
- **JSON → FMB geri oluşturma** — Düzenlenmiş JSON'dan tekrar FMB binary üretir
- **PL/SQL Editör** — Syntax highlighting ve otomatik tamamlama ile PL/SQL düzenleme
- **Web Editör** — Tarayıcıdan doğrudan FMB/JSON dosyalarını düzenleme
- **VS Code / Cursor Extension** — IDE içinden FMB dosyalarıyla çalışma
- **Çoklu dil desteği** — Türkçe, İngilizce, Almanca

## Hızlı Başlangıç

### Web Editör

1. [g-fmb.com](https://g-fmb.com) adresine gidin
2. Ücretsiz hesap oluşturun
3. FMB veya JSON dosyanızı yükleyin
4. Düzenleyin ve dışa aktarın

### VS Code / Cursor Extension

1. [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=g-fmb-converter.g-fmb-converter)'ten extension'ı yükleyin
2. Bir `.fmb` veya `.fmb.json` dosyası açın
3. Sidebar'daki G-FMB panelinden modül yapısını inceleyin

## Dokümantasyon

| Doküman | Açıklama |
|---------|----------|
| [Başlangıç Kılavuzu](docs/getting-started.md) | İlk adımlar ve kurulum |
| [Web Editör Kullanımı](docs/web-editor.md) | Web editörün detaylı kullanımı |
| [Extension Kullanımı](docs/extension.md) | VS Code / Cursor extension rehberi |
| [FMB JSON Formatı](docs/fmb-json-format.md) | JSON dosya yapısı referansı |
| [API Referansı](docs/api-reference.md) | REST API dokümantasyonu |
| [SSS](docs/faq.md) | Sık sorulan sorular |

## Örnek Dosyalar

`examples/` dizininde örnek FMB JSON dosyaları bulabilirsiniz:

- [`sample-module.fmb.json`](examples/sample-module.fmb.json) — Basit bir form modülü örneği
- [`order-form.fmb.json`](examples/order-form.fmb.json) — Sipariş formu (data block, items, triggers)

## Katkıda Bulunma

Hata bildirimleri ve öneriler için [Issues](https://github.com/maligkmn/g-fmb-docs/issues) bölümünü kullanabilirsiniz.

## Lisans

Copyright © 2026 DMGSoft. Tüm hakları saklıdır.

## İletişim

- **Web:** [g-fmb.com](https://g-fmb.com)
- **E-posta:** info@g-fmb.com
- **Konum:** İstanbul, Türkiye
