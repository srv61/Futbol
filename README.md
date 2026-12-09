# Futbol

Reklamsız, ücretsiz futbol skor ve fikstür uygulaması (PWA). Telefona uygulama gibi kurulur.

> Not: Şu an veriler **örnek (demo)** veridir. Gerçek skorlar için bir futbol veri API'sine bağlanması gerekir.

## GitHub Pages ile yayınlama

1. github.com'da **New repository** ile yeni bir depo aç (örn. `futbol`), **Public** seç.
2. Bu klasördeki **tüm dosyaları** (index.html, manifest.webmanifest, sw.js ve icons klasörü) depoya yükle (**Add file → Upload files**), **Commit changes** de.
3. **Settings → Pages** bölümüne gir. **Source: Deploy from a branch**, **Branch: main**, **/ (root)** seç, **Save**.
4. 1-2 dakika sonra adresin hazır: `https://KULLANICIADIN.github.io/futbol/`

## Telefona kurma

- **iPhone (Safari):** Paylaş simgesi → **Ana Ekrana Ekle**
- **Android (Chrome):** Menü (⋮) → **Uygulamayı yükle** / **Ana ekrana ekle**

Adresi sevdiklerinle paylaşman yeterli, aynı adımlarla onlar da kurabilir.

## Güncelleme

Dosyayı GitHub'da değiştirip commit etmen yeterli. Uygulamada yeni sürümü görmek için `sw.js` içindeki `futbol-v1` sürüm adını `futbol-v2` gibi artır.
