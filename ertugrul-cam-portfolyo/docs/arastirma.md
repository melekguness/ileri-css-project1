# Yurt içi ve yurt dışı akademik web sitesi araştırması

**Tarih:** 1 Aralık 2026. Bağlantılar web aramasında bulundu. "Doğrulandı" sütunu, sayfanın bu oturumda arama sonucunda veya tarayıcıda görülüp görülmediğini belirtir.

## Kurumsal kimlik

- **samsun.edu.tr:** "Kurumsal Renk Kodları" `#044074`, `#BB001B`, `#1C7373`. Sitenin CSS'inde de `--color-corporate-blue/red/green` olarak tanımlı.
- Ek değişkenler: `--color-theme-dark: #002d55`, `--color-bg: #e9eef5`, `--color-hover: #f1f6fb`, `--color-black: #131722`. Font: Open Sans.
- **Uygulama:** 6 şablonun tamamı bu üç rengi ve türevlerini kullanır (`shared/css/tokens.css`). Kurum dışı renk kullanılmadı; yalnız nötr griler eklendi.

## Yurt içi örnekler

| Kaynak | Doğrulandı | Gözlem | Projeye aktarılan |
|---|---|---|---|
| [AVESİS — Samsun Ü. profili](https://avesis.samsun.edu.tr/ertugrul.cam) | ✔ tarayıcıda | Kurumsal künye + sekmeli veri | **Şablon 4**'te künye kartı ve sekmeler |
| [YÖK Akademik](https://akademik.yok.gov.tr) | ✔ CV kaynağı | Standart, eksiksiz ama sunum zayıf | Veri modeli (bölüm başlıkları) |
| [İTÜ Akademik Personel Profili](https://akademi.itu.edu.tr/en/) | ✔ arama | Üniversite çapında tek tip profil sistemi | Kurumsal tutarlılık fikri |
| [Boğaziçi CMPE — kişisel sayfa örneği](https://www.cmpe.boun.edu.tr/~caglayan) | ✔ arama | Görev geçmişi ve idari görevler sade listede | **Şablon 1**'de kronolojik idari görev listesi |

**Yurt içi gözlem:** Türk üniversitelerinde akademisyen sayfalarının büyük çoğunluğu AVESİS/YÖK gibi kurumsal sistemlerde tutuluyor. Tasarımlı kişisel siteler nadir. Bu durum projeye güçlü bir ayrışma fırsatı sağlıyor.

## Yurt dışı örnekler ve şablonlar

| Kaynak | Teknoloji | Lisans | Projeye aktarılan |
|---|---|---|---|
| [al-folio](https://github.com/alshedivat/al-folio) | Jekyll | MIT | Yıla göre gruplu yayın listesi (**Şablon 1**) |
| [Academic Pages](https://github.com/academicpages/academicpages.github.io) | Jekyll | MIT | İçerik türlerinin ayrı koleksiyonlar olması |
| [Hugo Blox · Academic CV](https://hugoblox.com/templates/academic-cv) | Hugo | Ücretsiz/Premium | Tür filtresi + arama (**Şablon 6** arşivi) |
| [AcadPro](https://github.com/riponcm/acadpro) | Saf HTML/JS | lisansı kontrol edin | Tek veri dosyası mimarisi (`cv.js`) |
| [Framer · Scholar](https://www.framer.com/marketplace/templates/scholar/) | Framer | Ücretli | CV indirme akışı → "Yazdır / PDF" |
| [Framer · Tenure](https://www.framer.com/marketplace/templates/tenure/) | Framer | Ücretli | Öğretime araştırma kadar yer verme (Tezler/Dersler) |
| [Webflow · Laboratory X](https://webflow.com/templates/html/laboratoryx-technology-website-template) | Webflow | Ücretli | Araştırma grubu düzeni (artık kullanılmıyor) |
| [Awwwards · NASA GeneLab](https://www.awwwards.com/sites/nasa-genelab-1) | — | — | Veri yoğun bilim sunumu (**Şablon 6**) |
| [Berkeley Townsend Center rehberi](https://townsendcenter.berkeley.edu/blog/personal-academic-webpages-how-tos-and-tips-better-site) | rehber | — | Sadelik, güncel CV, iletişim görünürlüğü |
| [Founderjar — 2025 akademik site örnekleri](https://www.founderjar.com/?p=140424) | derleme | — | Hero'da kısa metin + kişisel fotoğraf deseni |

## Uygulanan ilkeler (araştırmadan çıkan)

1. **Kimlik, ilk 5 saniyede anlaşılmalı.** Bu bilgi her şablonte ilk ekranda: ad, makam, kurum, fotoğraf.
2. **Yoğun veri liste olarak değil, taranabilir arşiv olarak sunulmalı.** Arşivde arama, tür, konu ve yıl filtresi var.
3. **Metrikler kaynak ve tarihle verilmeli.** Scopus ve WoS tarihleri her şablonte yazılı.
4. **Kurumsal profil sistemlerine bağlantı verilmeli, kopyalanmamalı.** ORCID, Scholar, Scopus, YÖK ve AVESİS bağlantıları her şablonte var.
5. **Yazdırılabilir özgeçmiş olmalı.** `@media print` ile her sayfa temiz bir PDF verir.

## Doğrulanamayanlar

- Behance/Dribbble'da doğrudan bu projeye uyan, doğrulanabilir bir profesör sitesi bulunamadı. Bu yüzden listeye eklenmedi.
- MIT, Stanford ve ODTÜ'den tekil profesör sitesi örnekleri arama sonuçlarında çıkmadı.
- Sunumdan önce, müşterinin beğendiği 2–3 siteyi kendisine sormak önerilir.

## Şablon 3 için ek inceleme: rektörlük ve yönetici profil sayfaları

| Kaynak | Gözlem | Şablon 3'e aktarılan |
|---|---|---|
| [Anadolu Üniversitesi – Yönetim sayfası](https://anadolu.edu.tr/universitemiz/anadolu-hakkinda/yonetim/prof-dr-erkan-erdemir) | Başlık bandı, ekmek kırıntısı, fotoğraf + kısa özgeçmiş. Rektör yardımcıları için ayrı profil sayfası. | Kurumsal başlık bandı, fotoğraf + unvan, kısa özgeçmiş |
| [Durham University – Senior Leadership Team](https://dur.ac.uk/about-us/governance/senior-leadership-team/) | Büyük başlık, her üyenin sorumluluk alanı bir cümleyle, kişi profiline bağlantı | Rolün başlıkta açıkça belirtilmesi, kişi başına tek profil sayfası |
| [UTS – University Leadership Team](https://www.uts.edu.au/about/university/university-leadership-team) | Sade, metin ağırlıklı, bol boşluklu yönetim kadrosu sayfası | Bol beyaz alan, sakin tipografi |
| samsun.edu.tr | Sol hızlı erişim paneli ve ikonlu hızlı erişim şeridi (renk değişkenleri ve Open Sans bu siteden alındı) | Kapak altında üst üste binen **hızlı erişim kartları** (sayılarla) |
| Akademik özgeçmiş sayfaları (genel) | "Key facts / Bir bakışta" yan kutusu | **Bir bakışta** yan kartı (bilim alanı, alanlar, atıf göstergeleri) |

Not: samsun.edu.tr sitesi bu incelemenin son bölümünde zaman aşımına uğradığı için kurum sitesi yalnızca daha önce alınan ekran görüntüsü ve CSS değişkenleri üzerinden değerlendirildi. Oxford, Cambridge ve Edinburgh yönetim sayfalarına doğrudan erişilemedi; yurt dışı karşılaştırma Durham ve UTS ile yapıldı.
