# Prof. Dr. Ertuğrul Çam — Akademik Portfolyo (6 tasarım alternatifi)

Samsun Üniversitesi · İleri CSS final projesi. Altı ayrı, tam çalışan ve mobil uyumlu web sitesi alternatifi. Hepsi aynı doğrulanmış veriyi ve Samsun Üniversitesi kurumsal renk paletini (`#044074` · `#BB001B` · `#1C7373`) kullanır.

## Açma

- **Hızlı:** `index.html` dosyasına çift tıklayın. Veri `.js` dosyası olduğu için `file://` ile de çalışır.
- **Önerilen (yerel sunucu):** proje klasöründe aşağıdaki komutu çalıştırın, ardından `http://localhost:8765` adresini açın.

```powershell
python -m http.server 8765
```

Her sitenin sol altındaki menüden şablonlar arasında geçiş yapılabilir.

## Klasör yapısı

```
ertugrul-cam-portfolyo/
├─ index.html                 # Sunum vitrini (6 şablonun canlı önizlemesi)
├─ README.md
├─ docs/
│  ├─ veri-dogrulama.md       # CV → veri: sayımlar, birleştirmeler, düzeltmeler, sorular
│  └─ arastirma.md            # Yurt içi/dışı akademik site araştırması
├─ shared/                    # 6 şablonun ortak altyapısı
│  ├─ data/cv.js              # TEK VERİ KAYNAĞI (YÖK Akademik Özgeçmiş)
│  ├─ css/tokens.css          # Kurumsal renkler, tip ölçeği, boşluk (CSS değişkenleri)
│  ├─ css/base.css            # @layer düzeni, reset, erişilebilirlik, ortak bileşenler, yazdırma
│  ├─ js/core.js              # Veri bağlama, bileşen üretimi, arşiv (arama/filtre), gezinme
│  └─ img/                    # portre.jpg / portre.webp (resmî portre) · logo.png (Samsun Üniversitesi logosu)
└─ sablonlar/
   ├─ sablon-1/       index.html · style.css
   ├─ sablon-2/       index.html · style.css
   ├─ sablon-3/       index.html · style.css
   ├─ sablon-4/       index.html · style.css
   ├─ sablon-5/       index.html · style.css
   └─ sablon-6/       index.html · style.css
```

## Mimari: nasıl çalışıyor?

1. **Veri** (`cv.js`) yalnız bir kez yazılır. Yeni bir yayın eklemek için tek bir satır eklemek yeterlidir.
2. **`data-bind`**: HTML'deki `<span data-bind="metrics.scopus.citations">` gibi alanlar veriden doldurulur. Sayılar elle yazılmaz.
3. **`data-render`**: `<div data-render="archive">` gibi yer tutucular, `core.js` içindeki bileşenlerle üretilir.
   - Bileşenler: `bio`, `profiles`, `education`, `ranks`, `admin`, `awards`, `international`, `projects`, `funders`, `theses`, `courses`, `editorships`, `selectedPubs`, `topics`, `yearChart`, `archive`.
   - Görünüm `data-variant` ile seçilir: `cards`, `gantt`, `table`, `list`.
4. **Şablonlar** aynı bileşenleri farklı HTML iskeleti ve kendi `style.css` dosyasıyla biçimlendirir. Stiller `@layer concept` içinde yazılır; bu yüzden ortak stilleri `!important` kullanmadan ezer.

## Kullanılan İleri CSS teknikleri

| Teknik | Nerede |
|---|---|
| Cascade Layers (`@layer`) | `tokens.css`, `base.css`, tüm şablonlar |
| CSS özel özellikleri + `color-mix()` | Kurumsal renklerden türetilen tonlar (`tokens.css`) |
| `clamp()` ile akışkan tipografi | Tip ölçeği, büyük başlıklar |
| CSS Grid | Tüm yerleşimler |
| `scroll-snap` yatay kaydırma, `position: sticky` yan kart | Şablon 3 (unvan kartları, "Bir bakışta") |
| Negatif kenar boşluğu ile üst üste binen kartlar, CSS Grid | Şablon 3 (hızlı erişim kartları) |
| Sticky konumlandırma | İçindekiler (Şablon 1), yan sütunlar (Şablon 2 ve 3), menüler |
| View Transitions API | Arşiv filtreleme, tema geçişi |
| Sabit (sticky) profil paneli + uzun okuma düzeni | Şablon 5 |
| `prefers-reduced-motion` | Tüm animasyonlar |
| `@media print` | Her sayfadan temiz PDF özgeçmiş |
| `scroll-snap` | Şablon 4 sekmelerinin mobilde yatay kaydırılması |
| `:focus-visible` | Erişilebilir odak göstergesi |

## Kalite ve ince detaylar

| Konu | Uygulama |
|---|---|
| Arama çubuğu | Temizle düğmesi, `/` kısayolu ile odaklanma, `Esc` ile temizleme, 140 ms gecikmeli arama, eşleşen metni vurgulama, boş durum ve “Filtreleri temizle”, odak halkası |
| Seçiciler ve süzgeçler | Özel ok simgeli seçiciler; mobilde tek satır yatay kaydırılan süzgeç düğmeleri; “Daha fazla” sonrası odak yeni kayda taşınır |
| Kaydırma | İnce kurumsal tonlu çubuklar (`scrollbar-color`), `scrollbar-gutter: stable`, `overscroll-behavior`, okuma ilerleme çubuğu (CSS scroll-driven animation), menü açıkken sayfa kilidi |
| Geçişler | Süzgeç değişiminde View Transitions (yalnızca liste adlandırılmış, sayfa titremez), sekme paneli geçişi, `prefers-reduced-motion` desteği, atlanan geçiş hataları yakalanır |
| Erişilebilirlik | Başlık düzeyleri atlamaz (`aria-level`), “yeni sekmede açılır” metni, `Esc` ile menü kapanınca odak düğmeye döner, “İçeriğe geç” gerçekten odağı taşır, dokunma hedefleri ≥ 40 px |
| SEO / paylaşım | `schema.org` Person (JSON-LD, veriden üretilir), Open Graph etiketleri, JavaScript kapalıyken uyarı |
| Performans | Duyarlı görseller (`<picture>`, WebP + JPEG, `srcset`); küçük logo 5 KB; dokunmatikte “yapışan hover” yok |

Not: Open Graph görsel adresi yayın alan adı belli olunca mutlak URL yapılmalıdır.

## Erişilebilirlik

- "İçeriğe geç" bağlantısı ve anlamsal landmark'lar
- Klavyeyle kullanılabilen menü (Esc ile kapanır)
- Şablon 4'te WAI-ARIA sekmeleri (ok tuşları, Home/End)
- Butonlarda `aria-pressed`, sonuç sayılarında `aria-live`
- Grafikler için ekran okuyucuya yönelik tablo karşılığı

## Test edilenler

- Altı sayfanın hepsi 1366 px ve 375 px genişlikte yatay taşma olmadan açılıyor.
- Konsol hatası yok.
- Tüm `data-bind` alanları doluyor.
- Arama Türkçe karakterlere duyarsız çalışıyor ("ruzgar" araması "Rüzgâr"ı bulur).
- URL filtreleri çalışıyor (Şablon 6).

## Yayına almadan önce

`docs/veri-dogrulama.md` dosyasının 4. bölümündeki soruları müşteriyle netleştirin. Ayrıca şunları tamamlayın:

- İngilizce sürüm
- Alan adı ve barındırma
