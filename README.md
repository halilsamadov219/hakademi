# Hakademi · hakademi.org

TYT-AYT Biyoloji ve Matematik özel ders sitesi. Tek sayfalık statik bir site; derleme (build) adımı, sunucu ya da veritabanı yok.

## Dosyalar

Yayınlanan dosyalar `public/` klasöründe. `wrangler.jsonc`, Cloudflare'e bu klasörü yayınlamasını söyler.

| Dosya | Ne işe yarar |
|---|---|
| `public/index.html` | Sitenin tamamı (tasarım, sayfalar, testler, plan sihirbazı) |
| `favicon.svg` | Tarayıcı sekmesindeki simge |
| `apple-touch-icon.png` | iPhone ana ekran simgesi |
| `og.png` | WhatsApp, Instagram, sahibinden vb. paylaşımlarda görünen önizleme görseli (1200×630) |
| `robots.txt`, `sitemap.xml` | Google için |

## Yayın

Repo Cloudflare'e (Workers, statik dosyalar) bağlı. `main` dalına gelen her değişiklik siteyi otomatik günceller.
Cloudflare ayarları: Build command boş, Deploy command `npx wrangler deploy`.

## Güncellemesi kolay yerler (`public/index.html` içinde)

- **Telefon ve e-posta:** `const PHONE = ...` ve `const MAIL = ...` satırları. WhatsApp bağlantısı: `const WA = ...`
- **Ders konuları:** `const COURSES = {` bloğu
- **Biyoloji ve matematik test soruları:** `const QUIZZES = {` bloğu
- **Kavram kartları:** `const CARDS = [` bloğu
- **Motivasyon cümleleri:** `const MOTTO = [` satırı
- **YKS tarihi (geri sayım ve plan):** `const YKS = [` satırı ve `new Date(2027,5,19)` (ay 0'dan başlar: 5 = Haziran)
- **Gizlilik ve KVKK metni:** `function vPrivacy()`

Sayfalar `#egitimler`, `#deneme`, `#hakkinda`, `#iletisim`, `#gizlilik` adresleriyle doğrudan açılabilir (örn. `https://hakademi.org/#deneme`).
