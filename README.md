# Bağcılar Beko Servisi — HTML geçiş projesi

## Amaç
Mevcut WordPress sitesini, URL ve SEO değerlerini koruyarak hafif statik HTML/CSS/JS yapısına geçirmek.

## Kaynaklar
- WordPress XML: 47 yayınlanmış sayfa ve 7 `beko_faq` kaydı.
- Medya ZIP'i: 95 dosya.
- Mevcut `.htaccess`: alındı; WordPress'e özel kurallar doğrudan taşınmayacak.
- SEO eklentisi: Yoast SEO (kullanıcı tarafından doğrulandı).

## Klasör düzeni
- `index.html`: ana sayfa
- `style.css`: ortak tasarım
- `script.js`: yalnız gerekli etkileşimler
- `sayfalar/`: mevcut URL slug'larıyla sayfalar
- `sss/`: SSS içerikleri; eski URL yolları ayrıca korunacak
- `gorseller/`: optimize edilmiş medya

## Zorunlu kalite kontrolleri
- URL envanteri ve 301 haritası
- Yoast title/description ve canonical aktarımı
- Tek H1; mantıklı H2/H3 sırası
- robots, sitemap, Schema ve breadcrumb doğrulaması
- İç bağlantılar, kırık linkler, mobil görünüm
- Core Web Vitals ve görsel optimizasyonu

Bu depo hazırlık alanıdır. Tüm URL'ler ve SEO kontrolleri tamamlanmadan canlı siteye bağlanmayacak.
