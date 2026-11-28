# TRXAE Madeni — Katalog Yayını

Bu klasör, oyunun görsel kataloğunu GitHub Pages'te yayınlamak için hazırlanmıştır. Yalnız `index.html` ve sayfanın kullandığı WebP görselleri içerir; bot kodu, yerel ayarlar ve oyuncu kayıtları pakete dahil değildir.

## Yayınlama

1. [Trxae/kaz deposunu](https://github.com/Trxae/kaz) aç.
2. Bu klasörün **içindeki dosya ve `veri/` klasörünü** deponun köküne yükle.
3. Depoda **Settings → Pages → Build and deployment** altında **Deploy from a branch** seç.
4. Dal olarak `main`, klasör olarak `/(root)` seçip kaydet.
5. Sayfanı `https://trxae.github.io/kaz/` adresinde kontrol et.
6. Yayınlandıktan sonra bu adresi oyunun `ayarlar.local.js` dosyasındaki `katalogLink` alanına ekle.

Katalog statik HTML'dir ve görselleri aynı depodan alır. Harici API, analitik, sunucu veya ev interneti IP adresi kullanmaz.
