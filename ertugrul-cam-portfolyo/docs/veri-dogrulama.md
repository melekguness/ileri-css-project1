# Veri işleme ve doğrulama raporu

**Kaynak:** `ERTUĞRUL ÇAM (1).pdf`, YÖK Akademik Özgeçmiş (13 sayfa). Tüm site içeriği bu belgeden alındı.
**Ek kaynak:** İlk AVESİS özgeçmişi. Buradan yalnızca kurumsal e-posta (`ertugrul.cam@samsun.edu.tr`) ve AVESİS profil adresi kullanıldı.
**Veri dosyası:** `shared/data/cv.js` (tek kaynak). Sayfalardaki bütün sayılar bu dosyadan `core.js` ile otomatik hesaplanır; HTML'e elle sayı yazılmadı.

## 1. Sayım tablosu (CV'deki ham kayıtlar → sitede gösterilen tekil kayıtlar)

| Bölüm | CV'deki satır | Sitede (tekil) | Fark |
|---|---:|---:|---|
| Uluslararası hakemli makale | 63 | 56 | 7 mükerrer birleştirildi |
| Ulusal hakemli makale | 23 | 18 | 5 kayıt uluslararası listedekiyle aynı (aynı DOI) |
| Konferans bildirisi | 47 | 44 | 3 mükerrer |
| Kitap / kitap bölümü | 1 | 1 | — |
| **Toplam yayın** | **134** | **119** | |
| Proje | 31 | 29 | 2 mükerrer |
| Tez danışmanlığı | 23 | 23 | 7 doktora + 16 yüksek lisans |
| Editörlük | 15 | 13 | 2 mükerrer |
| İdari görev | 10 | 10 | — |
| Akademik unvan | 6 | 6 | — |
| Ders | 10 | 10 | 8 lisans + 2 doktora |
| Ödül | 2 | 2 | Top %2 listesi, 2024 ve 2025 |

Hesaplanan değerlerin (ör. 8 projede "Yürütücü", 15 tamamlanan / 8 devam eden tez) hepsi tarayıcıda `Portfolio.count` nesnesinden kontrol edildi.

**Metrikler CV'den birebir alındı:**
- Scopus: 38 yayın · 1.921 atıf · h-indeks 21 (12.11.2026)
- WoS: 30 yayın · 1.431 atıf · h-indeks 20 (22.11.2026)

## 2. Birleştirilen mükerrer kayıtlar

| Kayıt | CV'de kaç kez | Gerekçe |
|---|---:|---|
| Energy Efficiency in Rail Systems with Coasting Control… (2021) | 3 | Aynı DOI 10.17559/TV-20200511115919 |
| Elektrikle Çalışan Araçların… / Investigation on The Electrical Vehicles Effects… (2021) | 3 | Aynı DOI 10.31202/ecjse.753493 (TR + EN başlık) |
| Optimal operational scheduling of a virtual power plant… (2020) | 2 | Aynı DOI |
| Raylı Araçlarda Enerji Verimliliği Çalışması / A Study of Energy Efficiency in Rail Vehicles (2020) | 2 | Aynı dergi ve yıl; AVESİS'te tek yayın |
| Gün Öncesi Piyasasında Sanal Güç Santralinin… / Optimal Operation of a VPP… (2020) | 2 | AVESİS'te iki dilli tek kayıt |
| A new chaos and global competitive ranking-based SOS algorithm… | 2 | Aynı DOI. 2019 ve 2020 olarak geçiyor; cilt bilgisi olan 2020 kaydı esas alındı |
| New Optimization Algorithms for… Environmental Economic Load Dispatch (2018) | 2 | Aynı DOI |
| Assessment of Factors of Energy Consumption in Railways… (2018) | 2 | Biri 8(1), biri 9(1). **9(1) esas alındı, teyit edilmeli** |
| Application of AHP Method for Solving the Unit Commitment Problem… (2018) | 2 | Aynı cilt/sayfa, NWSA seri adı |
| Load Dispatch… by Using VIKOR Method (2017) | 2 | Aynı DOI |
| Selection of a Solar Power Plant Location by Using AHP Method (bildiri, 2017) | 3 | Aynı konferans |
| Selection of a Suitable Wind Power Plant… Amasra (bildiri, 2017) | 2 | Aynı konferans |
| TÜBİTAK/TEYDEB 1507 IoT tabanlı izleme (proje) | 2 | Aynı başlık ve yıl |
| Türkiye'nin Uzun Dönemli Elektrik Tüketiminin… (proje) | 2 | Aynı başlık ve yıl |
| International Journal of Engineering Research and Development (editörlük, 2021) | 2 | Aynı yıl |
| International Scientific and Vocational Studies Journal (editörlük, 2018) | 2 | Aynı dergi, iki platform |

## 3. Yazım ve karakter düzeltmeleri

Yalnızca açık PDF/sistem hataları düzeltildi. Anlam değiştirilmedi. Her düzeltme `cv.js` içinde ilgili kayda `note` olarak yazıldı.

- `&amp;amp;`, `&#39;` gibi HTML karakter hataları
- "The mportance" → "The Importance"; "50160I" → "50160"
- "Dıstribution", "ın", "Sıngle", "Artıfıcıal" gibi yanlış noktasız ı kullanımları
- "Jornal", "Techology", "Develpment", "Otomayon", "Appplication", "Internetional", "Acology"
- "vesezgisel" → "ve sezgisel"; "Yönetimin" → "Yönetiminin"
- Tez başlığındaki birleşik nokta (combining dot) karakterleri

## 4. Müşteriye sorulması gerekenler ⚑

1. **Researcher ID:** CV'de "F-1416-2018F" yazıyor, AVESİS'te "ABB-2611-2020". Hangisi doğru?
2. **Amasra ve AHP makaleleri** (IJEAT 2017) aynı cilt/sayfayı (4(3), 122–128) taşıyor. Doğru künyeler nedir?
3. **2004 bildirisinin başlığı eksik.** CV'de başlık yerine konferans adı yazılmış.
4. **Editörlük:** CV'de "Editörlük" başlığı altında 6 makale adı geçiyor (SCI-Expanded, TÜBİTAK). Sitede bunlar "Makale bazlı editörlük kayıtları" olarak ayrı gösterildi. Bunlar hakemlik mi, editörlük mü?
5. **AVESİS'te olup YÖK CV'de olmayan yeni projeler** var (ör. TÜBİTAK 3501, Yeni Nesil RTU, AG SCADA, infüzyon pompası, IEEE 2030.5). Talimat gereği yalnız YÖK CV'si kullanıldı. Bu projeler eklensin mi?
6. **Doktora alanı:** CV'de "Makine Mühendisliği (Dr)" yazıyor. CV'deki gibi bırakıldı; teyit edilmeli.
7. **Fotoğraf:** ✔ Resmî portre (1312×1199 px) ve Samsun Üniversitesi logosu sağlandı; tüm şablonlarda kullanılıyor.
8. **Biyografi:** `cv.js → bio` metni yalnızca CV'deki bilgilerden derlenmiş bir taslaktır (`bioIsDraft: true`). Onaya sunulmalı.
9. **Konu etiketleri:** "Konu" filtreleri, yayın başlıklarındaki anahtar kelimelerden otomatik üretilir (`core.js → TOPICS`). Resmî sınıflandırma değildir.
