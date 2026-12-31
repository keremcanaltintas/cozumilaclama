# SEO Aksiyon Planı — usakcozumilaclama.com

**Tarih:** 2026-12-31 | **Hedef:** 68/100 → 88+/100 (30–60 Gün)

---

## Faz 1: Hızlı Kazanımlar (1–7. Gün — Kritik & Yüksek Etki)

| Öncelik | Aksiyon | Yüzey (Surface) | Efor | Doğrulama (Verify) |
|---|---|---|---|---|
| **KRİTİK** | Vercel Domains ayarında `usakcozumilaclama.com` (www'suz) primary domain yap; `www` → **301/308 kalıcı yönlendirme** olsun | Hosting/DNS (Vercel) | Düşük | `curl -I https://usakcozumilaclama.com/` → `200 OK`; `www` → `308` |
| **KRİTİK** | Yandex Haritalar, Google İşletme Profili, Bulurum, Birmilyonnokta ve Instagram adreslerini tek güncel adrese (*Cumhuriyet Mh., Atatürk Blv. Yanyolu No:41*) eşitle | Off-Site Accounts | Düşük | `"Uşak Çözüm İlaçlama"` aramasında tek tutarlı adres çıkması |
| **YÜKSEK** | `vercel.json` içine güvenlik başlıklarını (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`) ekle | Codebase | Düşük | Canlı HTTP yanıt başlıklarında 4 header'ın görünmesi |
| **YÜKSEK** | `cozum-watermark.png` (697 KB) + ağır JPG/PNG görselleri WebP'ye sıkıştır, çift `ilaclama-hero.mp4` kopyasını temizle, `index.html` görsellerine `loading="lazy" decoding="async"` ekle | Codebase | Orta | `images/` toplam boyut < 3.5 MB, PageSpeed Mobil LCP < 2.5s |
| **ORTA** | Kök dizine temiz `/llms.txt` dosyası ekle | Codebase | Düşük | `https://usakcozumilaclama.com/llms.txt` → `200 OK` |

---

## Faz 2: Yüksek Etkili İyileştirmeler (2–3. Hafta)

| Öncelik | Aksiyon | Yüzey (Surface) | Efor | Doğrulama (Verify) |
|---|---|---|---|---|
| **YÜKSEK** | 4 alt sayfanın (`/hakkimizda`, `/hizmetlerimiz`, `/hasere-ve-bocekler`, `/referanslarimiz`) kelime sayısını 450+ özgün kelimeye çıkar; "Ek-1 Biyosidal Uygulama İşlem Formu" ve "Biyosidal Ürün Uygulama İzin Belgesi" detaylarını ekle | Codebase | Orta | Her alt sayfada 450+ kelime ve benzersiz yerel/teknik bilgi |
| **YÜKSEK** | Google Search Console'da `usakcozumilaclama.com` mülkünü doğrula, `sitemap.xml` gönder ve tüm 5 URL için indeksleme iste | Off-Site Accounts | Düşük | GSC'de 5/5 sayfanın "Dizine eklendi" görünmesi |
| **ORTA** | Ana sayfadaki hizmet/SSS bölümlerinden alt sayfalara bağlamsal iç linkler ekle; tek ikon kütüphanesi (yalnızca Bootstrap Icons) kullanarak gereksiz FontAwesome yükünü kaldır | Codebase | Orta | Network tab'de 1+ harici CSS isteği azalması |

---

## Faz 3: İçerik & Yerel Otorite Büyümesi (1–2. Ay)

| Öncelik | Aksiyon | Yüzey (Surface) | Efor | Doğrulama (Verify) |
|---|---|---|---|---|
| **YÜKSEK** | En yüksek arama hacimli 4 haşere sayfasını aç: `/usak-tahtakurusu-ilaclama`, `/usak-hamam-bocegi-ilaclama`, `/usak-pire-ilaclama`, `/usak-fare-ilaclama` (her biri %60+ özgün, 600+ kelime, `Service` + `BreadcrumbList` şemalı) | Codebase | Yüksek | 30 gün içinde ilgili sorgularda ilk 10 gösterim/tıklama |
| **YÜKSEK** | En aktif 3–4 ilçe sayfasını aç: `/banaz-ilaclama`, `/esme-ilaclama`, `/sivasli-ilaclama`, `/ulubey-ilaclama` (her ilçeye özel yerel içerik, kopya şablondan kaçınarak) | Codebase | Yüksek | İlçe aramalarında indeksleme ve tıklama artışı |
| **ORTA** | Google İşletme Profili'nde her hafta 1 gerçek uygulama fotoğrafı/gönderisi paylaş ve yeni müşteri yorumlarına doğal hizmet ifadeleriyle yanıt ver | Off-Site Accounts | Sürekli | Aylık GBP arama/yol tarifi/arama tıklamalarında artış |

---

## 30 Günlük Yeniden Kontrol Protokolü (Hedef Tarih: 2027-01-30)

1. `https://usakcozumilaclama.com/` doğrudan `200 OK` dönüyor mu ve `www` 308 ile yönleniyor mu?
2. PageSpeed Insights Mobil skoru ≥ 85, LCP < 2.5s, INP < 200ms, CLS < 0.1 mi?
3. GSC'de tüm sayfalar dizine eklenmiş mi, "uşak ilaçlama" ve alt sorgularda ortalama konum ve CTR nasıl değişti?
4. Yandex ve dizinlerde eski adresler temizlendi mi?
