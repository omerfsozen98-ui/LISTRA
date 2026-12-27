# Listra

Kişisel medya ve koleksiyon takip uygulaması. Film, dizi, anime, oyun, kitap ve kendi oluşturduğun özel kategorileri tek bir arayüzde listeleyebilir, 1–100 arası puanlayabilir, tema rengini özelleştirebilir ve **telefonuna uygulama olarak yükleyebilirsin (PWA)**.

## Özellikler

- **Telefona indirilebilir (PWA):** GitHub Pages adresinden Android ve iPhone'a ana ekran uygulaması olarak kurulur; tam ekran açılır ve çevrimdışı da çalışır.
- **3 kademeli yapı:** `Kütüphanen` → Kategoriler (`MOVIES`, `SERIES`, `ANIMES`, `GAMES`, `NOVELS` + özel kategoriler) → Listeler (`All`, `Watched`, `Watchlist`, `Watching` vb.) → İçerikler & Türler.
- **Tam düzenleme:** Tüm kategorileri, listeleri, türleri (`All` hariç) ve koleksiyonları ekleyebilir, adını değiştirebilir veya silebilirsin.
- **Görsel yükleme:** Üst sol logo ikonuna, kategori kartlarına, liste ikonlarına ve içerik kartlarına cihazından resim yükleyebilir veya görsel URL'si yapıştırabilirsin.
- **1–100 puanlama & sıralama:** Puana, alfabetik sıraya veya son eklenene göre sıralama; anlık arama ve ızgara/liste görünümü.
- **Tema özelleştirme:** 6 arka plan teması (*Gece, Antrasit, Lacivert, Zümrüt, Mürdüm, Açık*), 6 hazır vurgu rengi ve özel renk seçici.
- **Yedek & dışa aktarma:** JSON tam yedek indirme, JSON yedekten geri yükleme, CSV (Excel/Sheets) dışa aktarma ve onaylı sıfırlama.

## Dosya Yapısı

```text
listra-github/
├── index.html           # Uygulamanın tamamı
├── manifest.json        # PWA kurulum ayarları
├── sw.js                # Çevrimdışı çalışma (Service Worker)
├── icon-192.png         # Android uygulama ikonu (192x192)
├── icon-512.png         # Android yüksek çözünürlük ikonu (512x512)
├── apple-touch-icon.png # iPhone / iPad ana ekran ikonu (180x180)
├── README.md
├── LICENSE
├── .gitignore
└── .nojekyll
```

## GitHub'a Yükleme ve Yayınlama

1. GitHub'da yeni bir **repository** oluştur (ör. `listra`).
2. Bu klasördeki **tüm dosyaları** repository'nin ana dizinine yükle.
3. **Settings → Pages** bölümüne gir.
4. **Source: Deploy from a branch**, **Branch: `main` / `(root)`** seçip **Save** de.
5. Uygulaman birkaç dakika içinde `https://<kullanici-adin>.github.io/<repo-adin>/` adresinde yayına girer.

## Telefona Uygulama Olarak İndirme

- **Android (Chrome):** GitHub Pages adresini Chrome'da aç. Üst bardaki **Yükle** butonuna (veya sağ üst `⋮` menü → **Uygulamayı yükle / Ana ekrana ekle**) dokun.
- **iPhone / iPad (Safari):** GitHub Pages adresini Safari'de aç. Alt bardaki **Paylaş** (`↑`) butonuna dokunup **Ana Ekrana Ekle** seçeneğini seç.

Artık telefonunun uygulama menüsünde/ana ekranında **Listra** ikonuyla tam ekran bir uygulama olarak açılır.
