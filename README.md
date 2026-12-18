# Bütçem (v4.3)

Telefonda çevrimdışı çalışan aylık gelir-gider uygulaması.

## GitHub Pages'e yükleme / güncelleme
1. Bu klasördeki **tüm dosyaları** (`index.html`, `sw.js`, `manifest.webmanifest`, ikonlar, `.nojekyll`) repoya yükle (eskilerin üstüne yaz).
2. Settings → Pages → Branch: `main` / root.
3. Telefonda siteyi aç → menüden **Ana ekrana ekle / Uygulamayı yükle**. Güncellemeden sonra uygulamayı bir kez kapatıp aç.

## Nasıl çalışır
- **Ay**: Gelir ve nakit giderlerini gir (maaş, kira → "Her ay"). "Bu ay kartla harcadım" tek rakam.
- Kart ekstresi **ertesi ay** otomatik düşer (maaşla ödediğin gibi). Taksitler kartta sayılır.
- **Kartla harcayabileceğin** = ekstreyi ödeyebilmen için kartla harcayabileceğin tutar.
- Maaş o ay farklı gelirse: maaşa dokun → "Sadece bu ay".
- **Gider eklerken 💵 Nakit / 💳 Kart seçilir** (son seçimin hatırlanır). Kart harcamaları ertesi ayın ekstresine eklenir. İstersen "Bu ay kartla harcadım" ile toplu rakam da yazabilirsin; ikisi birlikte çalışır.
- **Kategori ve not** isteğe bağlı (gider/gelir eklerken). Harcama dağılımı Detay (ay) ve Yıl sekmesinin altında. Kartla tek rakam girdiklerin ayrı satır olarak görünür.
- **Aylık limit** Ayarlar'dan açılır; Ay ekranında çubuk olarak görünür (nakit + kart + taksit).
- **Detay** sekmesi rakamın nasıl çıktığını gösterir.

## Eski verin
Eski sürümün verisi ilk açılışta otomatik taşınır. Eski yedek JSON dosyaları da Ayarlar'dan yüklenebilir.
