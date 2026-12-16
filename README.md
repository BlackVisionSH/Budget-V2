# Bütçem — GitHub'dan telefona uygulama olarak yükleme

Bu klasör, internetsiz çalışan **Bütçem** uygulamasının yüklenebilir (PWA) paketidir.

## 1) GitHub'da yayınlama (bir kez)
1. GitHub'da yeni bir repo aç (örn. `butcem`). Public olmalı (ücretsiz Pages için).
2. Bu klasördeki **tüm dosyaları** repoya yükle (`index.html`, `manifest.webmanifest`, `sw.js`, `icon-*.png`, `apple-touch-icon.png`, `.nojekyll`).
   Yükle ekranında "uploading an existing file" ile sürükle-bırak yapabilirsin.
3. Repo → **Settings → Pages** → *Source: Deploy from a branch* → Branch: `main` / `(root)` → **Save**.
4. 1-2 dakika sonra adresin hazır olur: `https://KULLANICI-ADIN.github.io/butcem/`

## 2) Telefona yükleme
- **Android (Chrome):** adresi aç → ⋮ menü → **Uygulamayı yükle** (ya da Ayarlar sekmesindeki "Ana ekrana uygulama olarak ekle" düğmesi). Ana ekranda kendi ikonuyla, tam ekran açılır.
- **iPhone (Safari):** adresi Safari'de aç → Paylaş → **Ana Ekrana Ekle**.

İlk açılıştan sonra internet olmadan da çalışır.

## 3) Verilerin
- Veriler telefonda, uygulamanın kendi depolamasında durur. Sunucuya hiçbir şey gönderilmez.
- **Ayarlar → Yedek al (JSON)** ile ayda bir yedek al. Telefon değiştirirsen ya da tarayıcı verisini silersen **Yedekten geri yükle** ile devam edersin.
- iPhone'da Safari'deki veri ile ana ekrana eklenen uygulamanın verisi ayrıdır. Önce Safari'de yedek alıp uygulamada geri yükle.
- Eski sürümün (Butce2.html) yedek dosyaları da geri yüklenebilir.

## 4) Güncelleme yayınlarken
`index.html` değiştirdiysen `sw.js` içindeki `V = 'butce-v3-1'` değerini bir artır (`butce-v3-2` gibi), sonra dosyaları repoya yükle. Telefondaki uygulama bir sonraki açılış/kapanıştan sonra yeni sürüme geçer. Veriler silinmez.
