# Mekanik Fiyat Data

Mekanik Teklif Platformu'nun merkezi fiyat veritabani yayinlari.

- `merkez-veri` release'indeki `central.sqlite3.gz`: guncel fiyat kalemleri,
  kalite skorlari, adam-saat normlari, marka kurallari ve doviz kurlari.
- `version.json`: surum numarasi ve icerik sayilari.

Uygulama acilista bu release'i kontrol eder ve yeni surum varsa indirir.
Veriler her gece otomatik guncellenir (kurlar vb.). Kisisel veri icermez.
