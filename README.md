# Hakademi · hakademi.org

TYT-AYT Biyoloji ve Matematik özel ders sitesi. Tek sayfalık statik bir site; derleme (build) adımı, sunucu ya da veritabanı yok.

## Dosyalar

| Dosya | Ne işe yarar |
|---|---|
| `index.html` | Sitenin tamamı (tasarım, sayfalar, testler, plan sihirbazı) |
| `favicon.svg` | Tarayıcı sekmesindeki simge |
| `apple-touch-icon.png` | iPhone ana ekran simgesi |
| `og.png` | WhatsApp, Instagram, sahibinden vb. paylaşımlarda görünen önizleme görseli (1200×630) |
| `robots.txt`, `sitemap.xml` | Google için |

## Yayına alma (GitHub + Vercel)

1. **GitHub:** Yeni bir repo aç (örn. `hakademi`). Bu klasördeki dosyaların hepsini reponun **kök dizinine** yükle (`index.html` en üstte olmalı).
2. **Vercel:** vercel.com → **Add New… → Project** → GitHub reposunu seç → **Import**.
   - Framework Preset: **Other**
   - Build Command: boş bırak
   - Output Directory: boş bırak (kök dizin)
   - **Deploy**'a bas. Birkaç saniye içinde `hakademi-xxx.vercel.app` adresinde açılır.
3. **Domain:** Projede **Settings → Domains** → `hakademi.org` ekle. Vercel `www.hakademi.org`'u da eklemeyi önerir, onu da ekle.
4. **DNS (domaini aldığın firmanın panelinde):** Vercel'in domain kartında gösterdiği değerleri gir. Genelde şunlardır:
   - `A` kaydı · Ad: `@` · Değer: `76.76.21.21`
   - `CNAME` kaydı · Ad: `www` · Değer: Vercel'in gösterdiği adres (örn. `cname.vercel-dns-0.com`)
   - Eski, başka bir yeri gösteren `A` veya `AAAA` kayıtları varsa sil.
5. DNS yayılınca (birkaç dakika ile birkaç saat arası) Vercel SSL sertifikasını kendisi kurar, site `https://hakademi.org` adresinde açılır.

Sonrasında GitHub'a her yeni `index.html` yüklediğinde Vercel siteyi otomatik günceller.

## Güncellemesi kolay yerler (`index.html` içinde)

- **Telefon ve e-posta:** `const PHONE = ...` ve `const MAIL = ...` satırları. WhatsApp bağlantısı: `const WA = ...`
- **Ders konuları:** `const COURSES = {` bloğu
- **Biyoloji ve matematik test soruları:** `const QUIZZES = {` bloğu
- **Kavram kartları:** `const CARDS = [` bloğu
- **Motivasyon cümleleri:** `const MOTTO = [` satırı
- **YKS tarihi (geri sayım ve plan):** `const YKS = [` satırı ve `new Date(2027,5,19)` (ay 0'dan başlar: 5 = Haziran)
- **Gizlilik ve KVKK metni:** `function vPrivacy()`

Sayfalar `#egitimler`, `#deneme`, `#hakkinda`, `#iletisim`, `#gizlilik` adresleriyle doğrudan açılabilir (örn. `https://hakademi.org/#deneme`).
