# Tam SEO Denetim Raporu — usakcozumilaclama.com

**Denetim Tarihi:** 2026-12-31  
**Genel SEO Sağlık Skoru:** **68 / 100**  
**İşletme Tipi:** Yerel Hizmet İşletmesi (Local Service — Uşak ve Çevre İller İlaçlama / Haşere Kontrolü)  
**Taranan Canlı Sayfalar:** 5 HTML sayfa + `robots.txt`, `sitemap.xml`, `llms.txt`, 2 yönlendirme kontrolü (`/index1`, `/index_yedek`)

---

## Yönetici Özeti (Executive Verdict)

`usakcozumilaclama.com` temiz bir yerel işletme temeline, geçerli JSON-LD yapısal verisine ve halihazırda Google/AI aramalarında marka görünürlüğüne sahiptir. Ancak **sıralama potansiyelini doğrudan frenleyen 2 kritik ve 3 yüksek öncelikli sorun** tespit edilmiştir:

1. **[KRİTİK] Host / Canonical Çatışması (307 Geçici Yönlendirme):** `https://usakcozumilaclama.com/` adresi **307 Temporary Redirect** ile `https://www.usakcozumilaclama.com/` adresine yönleniyor; buna karşın tüm sayfalardaki `<link rel="canonical">`, `sitemap.xml` ve JSON-LD URL'leri **`www`'suz** (`https://usakcozumilaclama.com/...`) gösteriyor. Bu çelişki Google'da otorite ve indeksleme sinyallerini böler.
2. **[KRİTİK] Off-Site NAP (Adres) Çelişkisi:** Web sitesinde adres *Cumhuriyet Mh., Atatürk Blv. Yanyolu No:41* iken, Yandex Haritalar ve harici dizinlerde *Cumhuriyet Mh., 2. Sağlık Sokak No:42/A* ve *Sarayaltı Mahallesi* kayıtları görünüyor. Yerel Harita Paketi (Map Pack) için tutarsız adres ciddi güven kaybıdır.
3. **[YÜKSEK] Görsel ve Medya Ağırlığı (Core Web Vitals / LCP):** `images/` klasörü **11.93 MB**. Her sayfada üst menüde yüklenen `cozum-watermark.png` tek başına **696.7 KB**; `depo_ilaclama.jpg` (763.5 KB), `otel_ilaclama.jpg` (677.8 KB) ve çift kopya `ilaclama-hero.mp4` (2 x 1.23 MB) mobil açılış hızını düşürüyor. Ana sayfadaki 22 görselde `loading="lazy"` yok.
4. **[YÜKSEK] İnce İçerik (Thin Content) ve Eksik Hedef Sayfalar:** 4 alt sayfanın tamamı 300 kelimenin altında (`/referanslarimiz`: 89, `/hasere-ve-bocekler`: 160, `/hakkimizda`: 222, `/hizmetlerimiz`: 240 kelime). Rakiplerin (`usakilaclama.com.tr`) trafik aldığı ilçe bazlı (`/banaz-ilaclama`, `/esme-ilaclama`) ve haşere bazlı (`/usak-tahtakurusu-ilaclama`, `/usak-hamam-bocegi-ilaclama`) sayfalar mevcut değil.
5. **[YÜKSEK] Eksik HTTP Güvenlik Başlıkları:** `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy` ve `CSP` yanıt başlıkları tanımlı değil.

---

## Kapsam ve Veri Sınırlamaları

| Veri Kaynağı | Durum | Not |
|---|---|---|
| Canlı HTTP / Redirect / Header Taraması | Toplandı | `usakcozumilaclama.com` (apex + `www`) tüm sayfalar |
| Yerel Proje & Medya Boyut Analizi | Toplandı | Tüm HTML, `vercel.json`, `robots.txt`, `sitemap.xml`, `images/` |
| WebSearch SERP & Entity Grounding | Toplandı | Uşak yerel rakipler, haşere/ilçe sorguları, off-site NAP |
| Playwright / Chromium Ekran Görüntüsü | Mevcut Değil | `/seo setup` henüz çalıştırılmadı (görsel/WCAG touch target lab ölçümü yapılmadı) |
| Google Search Console / PageSpeed API / CrUX | Mevcut Değil | API kimlik bilgileri bağlı değil; CWV değerlendirmesi varlık/TTFB tabanlıdır |
| DataForSEO / Ahrefs Backlink Verisi | Mevcut Değil | Ücretli uzantı kurulu değil; sayısal hacim/backlink tahmini yapılmadı |

---

## Ağırlıklı Skor Dağılımı

| Kategori | Ağırlık | Skor | Ağırlıklı Katkı |
|---|---:|---:|---:|
| Technical SEO | 22% | 62 / 100 | 13.64 |
| Content Quality (E-E-A-T) | 23% | 64 / 100 | 14.72 |
| On-Page SEO | 20% | 84 / 100 | 16.80 |
| Schema / Structured Data | 10% | 86 / 100 | 8.60 |
| Performance (CWV) | 10% | 55 / 100 | 5.50 |
| AI Search Readiness (GEO) | 10% | 58 / 100 | 5.80 |
| Images | 5% | 62 / 100 | 3.10 |
| **TOPLAM** | **100%** | **68 / 100** | **68.16** |

---

## Kategori Bazlı Bulgular

### 1. Technical SEO (62 / 100)
- **[KRİTİK] 307 Redirect + Canonical Çatışması:** `https://usakcozumilaclama.com/` → `307` → `https://www.usakcozumilaclama.com/`, fakat canonical/sitemap `https://usakcozumilaclama.com/` gösteriyor. Ayrıca `http://usakcozumilaclama.com/` iki hop'ta (`308` → `307`) çözülüyor.  
  *Çözüm:* Vercel Dashboard → Domains ayarında `usakcozumilaclama.com` ana (primary) domain yapılmalı, `www.usakcozumilaclama.com` → **301/308 kalıcı yönlendirme** ile `usakcozumilaclama.com`'a bağlanmalıdır.
- **[YÜKSEK] Güvenlik Başlıkları Eksik:** HSTS var ancak `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy` yok. `vercel.json` içine `headers` eklenerek çözülebilir.
- **[İYİ] Kopya İçerik Koruması Çalışıyor:** `/index1` ve `/index_yedek` canlıda `308` ile `/` adresine yönleniyor; `robots.txt` ve `sitemap.xml` geçerli (200 OK).

### 2. Content Quality & E-E-A-T (64 / 100)
- **[YÜKSEK] Alt Sayfalarda İnce İçerik (Thin Content):** `/referanslarimiz` (89 kelime), `/hasere-ve-bocekler` (160 kelime), `/hakkimizda` (222 kelime), `/hizmetlerimiz` (240 kelime). Her alt sayfaya uygulama süreci, kullanılan yöntem, yerel kapsam ve sık sorulan detaylarla en az 400–600 kelimelik özgün içerik eklenmeli.
- **[YÜKSEK] Eksik Haşere & İlçe Hedef Sayfaları:** Rakip `usakilaclama.com.tr` Banaz, Eşme ve haşere türü bazlı sayfalarla SERP'te yer alıyor. Öncelikli 6–8 hedef sayfa açılmalı (`/usak-tahtakurusu-ilaclama`, `/usak-hamam-bocegi-ilaclama`, `/usak-fare-ilaclama`, `/banaz-ilaclama`, `/esme-ilaclama`, `/sivasli-ilaclama`).
- **[ORTA] E-E-A-T Güven Sinyalleri:** "T.C. Sağlık Bakanlığı Biyosidal Ürün Uygulama İzin Belgesi", "Ek-1 Biyosidal Uygulama İşlem Formu" ve mesul müdür / sertifikalı uygulayıcı vurguları sayfalara eklenmeli (rakiplerde ve kullanıcı aramalarında güçlü güven sinyali).

### 3. On-Page SEO (84 / 100)
- **[İYİ]** 5/5 sayfada tek `<h1>`, kesilmeyen `<title>` (37–60 karakter), ideal `<meta description>` (137–153 karakter), tam OG + Twitter Card etiketleri mevcut.
- **[ORTA]** Ana sayfadaki hizmet kartları ve SSS yanıtlarından ilgili alt sayfalara (`/hizmetlerimiz`, `/hasere-ve-bocekler`, `/hakkimizda`) bağlamsal iç linkler (internal linking) eklenmeli.

### 4. Schema / Structured Data (86 / 100)
- **[İYİ]** 5/5 sayfada geçerli JSON-LD (`LocalBusiness`, `WebSite`, `FAQPage`, `AboutPage`, `WebPage`, `BreadcrumbList`), tam NAP, GPS koordinatları, `hasMap` ve 7/24 çalışma saatleri mevcut.
- **[ORTA]** Host çatışması düzeltildikten sonra `LocalBusiness` yanında `Service` şemaları `/hizmetlerimiz` sayfasına da eklenmeli.
- **[BİLGİ]** Google Mayıs 2026'da tüm siteler için FAQ zengin sonuçlarını kaldırdı; mevcut `FAQPage` zarar vermez ancak tek başına SERP zengin sonucu üretmez.

### 5. Performance / Core Web Vitals (55 / 100)
- **[YÜKSEK] Devasa Logo/Rozet Dosyası:** `images/bgImages/cozum-watermark.png` **696.7 KB** ve her sayfada header'da yükleniyor. WebP formatında yeniden boyutlandırılırsa ~15–20 KB'a düşer (%97 tasarruf).
- **[YÜKSEK] Sıkıştırılmamış Fotoğraflar ve Çift Video:** `depo_ilaclama.jpg` (763.5 KB), `otel_ilaclama.jpg` (677.8 KB), `cozumilaclama.jpeg` (558.9 KB), `ilaclama-hero.mp4` (2 farklı yolda 1.23 MB kopya). Tüm görseller WebP'ye çevrilmeli, ana sayfadaki 22 görselde (header hariç) `loading="lazy" decoding="async"` eklenmeli.
- **[ORTA] Ana Sayfa TTFB (695 ms) ve HTML Boyutu (118.6 KB):** Inline büyük CSS/JS veya tekrar eden bloklar sadeleştirilmeli, harici CDN font/ikon yükleri (`FontAwesome` + `Bootstrap Icons` ikisi birden yükleniyor) tek ikon setine indirgenmeli.

### 6. AI Search Readiness / GEO (58 / 100)
- **[İYİ]** WebSearch grounding testinde `"uşak ilaçlama"`, `"uşak böcek ilaçlama"`, `"banaz ilaçlama"` ve `"eşme ilaçlama"` sorgularında `usakcozumilaclama.com` halihazırda kaynak olarak alıntılanıyor.
- **[KRİTİK] Off-Site Entity / NAP Tutarsızlığı:** Yandex ve dizinlerdeki eski adresler (*2. Sağlık Sokak No:42/A*, *Sarayaltı Mah.*) güncel adres (*Cumhuriyet Mh., Atatürk Blv. Yanyolu No:41*) ile senkronize edilmeli.
- **[ORTA] `/llms.txt` Yok (404):** AI asistanların firmanızı, hizmet bölgelerinizi, belgelerinizi ve iletişim bilgilerinizi hatasız okuması için kök dizine `/llms.txt` eklenebilir.

### 7. Images (62 / 100)
- **[İYİ]** 0 eksik `alt` metni (tüm sayfalarda %100 alt kapsama).
- **[YÜKSEK]** Ana sayfadaki 22 görselin tamamı `loading="lazy"` olmadan yükleniyor; `width`/`height` boyutları eksik (CLS riski).
- **[DÜŞÜK]** `hamamböcüğü.png` ve `WhatsApp Image 2023-06-13...jpeg` gibi Türkçe karakter/boşluklu dosya adları SEO dostu isimlerle (`hamam-bocegi.webp`) değiştirilmeli.

---

## Rakip ve İçerik Boşluğu Özeti (WebSearch)

| Rakip / Platform | Öne Çıktığı Alan | Sizin Fırsatınız |
|---|---|---|
| `usakilaclama.com.tr` | Banaz, Eşme ilçe sayfaları + dezenfeksiyon / su deposu | İlçe bazlı özgün sayfalar + TSE/Sağlık Bakanlığı kanıtlı içerik |
| `ilaclama.net.tr` | Haşere bazlı rehberler (Ek-1 formu, ULV vs Jel farkı) | Haşere rehber sayfaları (`/usak-tahtakurusu-ilaclama` vb.) |
| `usakilaclama.net` / `bulurum.com` / `gigbi.com` | Yerel dizin ve fiyat karşılaştırma aramaları | Şeffaf fiyatlandırma faktörleri + güçlü Google İşletme Profili yorumları |
