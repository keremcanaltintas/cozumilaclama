# Semantik Konu Kümesi & İçerik Mimarisi Planı — "Uşak İlaçlama"

**Tarih:** 2026-12-31  
**Tohum Anahtar Kelime (Seed):** `uşak ilaçlama`  
**Hedef Domain:** `https://usakcozumilaclama.com`  
**Veri Kaynağı:** WebSearch SERP analizi + site taraması (`search_volume`, `difficulty_score` ve `current_position` ücretli araç bağlı olmadığı için `null` bırakılmıştır; zorluk ve fırsat nitel SERP rekabetine göre belirlenmiştir).

---

## 1. Hub-and-Spoke (Merkez-Kol) Mimarisi

```mermaid
flowchart TD
    P["PILLAR: / (Uşak İlaçlama)"]
    C1["KÜME 1: Haşere Bazlı (/hasere-ve-bocekler)"]
    C2["KÜME 2: İlçe Bazlı (/hakkimizda#bolgeler)"]
    C3["KÜME 3: Mekan & Kurumsal (/hizmetlerimiz)"]
    C4["KÜME 4: Güven, Fiyat & Yöntem Rehberleri"]

    P --> C1
    P --> C2
    P --> C3
    P --> C4

    C1 --> S1["/usak-tahtakurusu-ilaclama (HAZIR)"]
    C1 --> S2["/usak-hamam-bocegi-ilaclama (HAZIR)"]
    C1 --> S3["/usak-pire-ilaclama (HAZIR)"]
    C1 --> S4["/usak-fare-ilaclama (HAZIR)"]
    C1 --> S5["/usak-kene-akrep-ilaclama (YENİ)"]

    C2 --> D1["/banaz-ilaclama (YENİ)"]
    C2 --> D2["/esme-ilaclama (YENİ)"]
    C2 --> D3["/sivasli-ilaclama (YENİ)"]
    C2 --> D4["/ulubey-ilaclama (YENİ)"]

    C3 --> M1["/usak-ev-apartman-ilaclama (YENİ)"]
    C3 --> M2["/usak-dezenfeksiyon (YENİ)"]
    C3 --> M3["/referanslarimiz (HAZIR)"]

    C4 --> G1["/usak-ilaclama-fiyatlari (YENİ)"]
```

---

## 2. Anahtar Kelime Fırsat Tablosu (20 Hedef Sorgu)

| # | Anahtar Kelime | Küme | Niyet (Intent) | Tahmini Zorluk | Fırsat | Mevcut Durum | Hedef URL | Önerilen Aksiyon |
|---|---|---|---|---|---|---|---|---|
| 1 | `uşak ilaçlama` | Pillar | Transactional | Orta | Yüksek | Görünür | `/` | Ana sayfa + GBP + hız optimizasyonuyla ilk 3 hedefi |
| 2 | `uşak böcek ilaçlama` | Pillar | Transactional | Orta | Yüksek | Görünür | `/` | Ana sayfa + iç link desteğiyle güçlendir |
| 3 | `uşak ilaçlama firmaları` | Pillar | Commercial | Orta | Yüksek | Kısmi | `/hakkimizda` | TSE, Ek-1 ve GBP yorumlarıyla otorite artır |
| 4 | `uşak ilaçlama fiyatları` | Fiyat & Rehber | Transactional | Düşük-Orta | **Çok Yüksek** | Yok (SSS'te kısmi) | `/usak-ilaclama-fiyatlari` | Daire tipi/haşere bazlı şeffaf rehber sayfası aç |
| 5 | `uşak tahtakurusu ilaçlama` | Haşere | Transactional | Düşük-Orta | **Çok Yüksek** | Yeni açıldı | `/usak-tahtakurusu-ilaclama` | Yayına al + GSC indeksleme iste |
| 6 | `uşak hamam böceği ilaçlama` | Haşere | Transactional | Düşük-Orta | **Çok Yüksek** | Yeni açıldı | `/usak-hamam-bocegi-ilaclama` | Yayına al + GSC indeksleme iste |
| 7 | `uşak kalorifer böceği ilaçlama` | Haşere | Transactional | Düşük | Yüksek | Yeni sayfada | `/usak-hamam-bocegi-ilaclama` | Aynı sayfada hedeflendi (SERP örtüşmesi yüksek) |
| 8 | `uşak pire ilaçlama` | Haşere | Transactional | Düşük | Yüksek | Yeni açıldı | `/usak-pire-ilaclama` | Yayına al + apartman bodrumu vurgusu koru |
| 9 | `uşak fare ilaçlama` | Haşere | Transactional | Düşük | Yüksek | Yeni açıldı | `/usak-fare-ilaclama` | Yayına al + OSB depo/fabrika vurgusu koru |
| 10 | `uşak kene ilaçlama` | Haşere | Transactional | Düşük | Yüksek | Yok | `/usak-kene-akrep-ilaclama` | Bahar/yaz sezonu öncesi özel sayfa aç |
| 11 | `uşak akrep ilaçlama` | Haşere | Transactional | Düşük | Yüksek | Yok | `/usak-kene-akrep-ilaclama` | Kene/akrep kırsal-bahçe bariyer sayfasında birleştir |
| 12 | `banaz ilaçlama` | İlçe | Transactional | Düşük | **Çok Yüksek** | Yok | `/banaz-ilaclama` | %60+ özgün Banaz yerel sayfası aç (rakip burada) |
| 13 | `eşme ilaçlama` | İlçe | Transactional | Düşük | **Çok Yüksek** | Yok | `/esme-ilaclama` | %60+ özgün Eşme yerel sayfası aç (rakip burada) |
| 14 | `sivaslı ilaçlama` | İlçe | Transactional | Çok Düşük | Yüksek | Yok | `/sivasli-ilaclama` | %60+ özgün Sivaslı yerel sayfası aç |
| 15 | `ulubey ilaçlama` | İlçe | Transactional | Çok Düşük | Yüksek | Yok | `/ulubey-ilaclama` | %60+ özgün Ulubey yerel sayfası aç |
| 16 | `karahallı ilaçlama` | İlçe | Transactional | Çok Düşük | Orta | Yok | `/karahalli-ilaclama` | Faz 2 ilçe sayfası olarak ekle |
| 17 | `uşak ev ilaçlama` | Mekan | Transactional | Orta | Yüksek | `/hizmetlerimiz` | `/usak-ev-apartman-ilaclama` | Ev & apartman ortak alan odaklı sayfa aç |
| 18 | `uşak apartman ilaçlama` | Mekan | Transactional | Düşük | Yüksek | Kısmi | `/usak-ev-apartman-ilaclama` | Yönetici/toplu fiyat avantajı bölümü ekle |
| 19 | `uşak dezenfeksiyon` | Mekan | Transactional | Düşük-Orta | Orta-Yüksek | Yok | `/usak-dezenfeksiyon` | Okul, ofis, ev, araç ULV dezenfeksiyon sayfası aç |
| 20 | `kokusuz jel ilaçlama uşak` | Yöntem | Commercial | Düşük | Yüksek | Ana sayfa + Hamam böceği | `/usak-hamam-bocegi-ilaclama` | Mevcut sayfada hedeflendi |

---

## 3. Kullanıcı Soruları (PAA & Soru Madenciliği — WebSearch Fallback)

| Soru | Kaynak Tipi | Sitede Yanıtlı mı? | Hedef URL |
|---|---|---|---|
| Uşak ilaçlama fiyatları ne kadar? | `inferred_question` (SERP fiyat aramaları) | Kısmi (SSS) | `/usak-ilaclama-fiyatlari` |
| Kokusuz jel ilaçlamada evden çıkmak gerekir mi? | `inferred_question` | Evet | `/`, `/usak-hamam-bocegi-ilaclama` |
| ULV soğuk sisleme sonrası eve ne zaman girilir? | `inferred_question` | Evet | `/usak-tahtakurusu-ilaclama` |
| Ek-1 Biyosidal Uygulama İşlem Formu nedir, zorunlu mu? | `inferred_question` (Rakip SERP sinyali) | Kısmi | `/hakkimizda`, `/hizmetlerimiz` |
| Apartman bodrumu pire ilaçlaması nasıl yapılır? | `inferred_question` | Evet | `/usak-pire-ilaclama` |
| Tahtakurusu tek ilaçlamada biter mi? | `inferred_question` | Evet | `/usak-tahtakurusu-ilaclama` |
| İlaçlama evcil hayvanlara ve bebeklere zarar verir mi? | `inferred_question` | Evet | `/` |

---

## 4. Rakip Karşılaştırması & İçerik Boşluğu Matrisi

| Boyut | `usakcozumilaclama.com` (Sizin Site) | `usakilaclama.com.tr` | `ilaclama.net.tr` | `gigbi.com` / `armut.com` |
|---|---|---|---|---|
| **Haşere Özel Sayfaları** | 4 yeni sayfa hazır (Tahtakurusu, Hamam Böceği, Pire, Fare) | Var | Kapsamlı rehberler | Kategori sayfaları |
| **İlçe Özel Sayfaları** | **Henüz yok** (En büyük fırsat!) | Banaz, Eşme, Sivaslı, Ulubey, Karahallı var | Yok | Şehir geneli |
| **Fiyat Rehberi Sayfası** | Sadece SSS'te 1 paragraf | Yok | Var | Ortalama fiyat tabloları |
| **Dezenfeksiyon / Su Deposu** | Ana sayfada kısa | Ayrı sayfa var | Var | Var |
| **TSE / Kurumsal Referans** | **Çok Güçlü** (Uşak Belediyesi, Sheraton, Anemon) | Orta | Genel | Yok |
| **Hız & Teknik SEO** | **Çok Güçlü** (WebP, JSON-LD, Vercel CDN, temiz URL) | Geleneksel CMS | Ulusal site | Pazar yeri |

---

## 5. Öncelikli Yayın Takvimi (Sıradaki 6 Sayfa)

1. **Hafta 1 (Öncelik 1 — Rakip Kapatma):** `/banaz-ilaclama` ve `/esme-ilaclama` (her biri ≥%60 özgün, o ilçenin konut/tarım/işletme yapısına özel içerik)
2. **Hafta 2 (Öncelik 2 — Ticari Dönüşüm):** `/usak-ilaclama-fiyatlari` (daire tipi + apartman + iş yeri şeffaf fiyat faktörleri + WhatsApp teklif CTA)
3. **Hafta 3 (Öncelik 3 — İlçe Tamamlama):** `/sivasli-ilaclama` ve `/ulubey-ilaclama`
4. **Hafta 4 (Öncelik 4 — Mevsimsel & Kurumsal):** `/usak-kene-akrep-ilaclama` ve `/usak-dezenfeksiyon`
