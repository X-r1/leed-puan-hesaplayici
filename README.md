# LEED puan hesaplayıcı


**Canlı site:** https://x-r1.github.io/leed-puan-hesaplayici/

LEED v4.1 Yeni Yapı (BD+C) puanlamasını Türkçe, soru soru yapmaya yarayan tek sayfalık bir araç.

Her kredinin şartını okursun, projen için puanını seçersin, ön koşulları işaretlersin ve istersen gerekçeni not edersin. Toplam puan, sertifika seviyesi ve kategori özeti anında hesaplanır.

## Özellikler

- 9 kategori, 41 kredi, 12 ön koşul (toplam 110 puan)
- Her kredide Türkçe şart özeti ve özgün kredi adı
- Puan seçimi, ön koşul kontrolü, kredi başına not alanı
- Canlı toplam ve seviye: Sertifikalı 40, Gümüş 50, Altın 60, Platin 80
- Sağlanmayan ön koşul varsa uyarı
- Kategori özeti ve panoya kopyalanabilen metin özeti
- Cevaplar tarayıcıda (localStorage) saklanır; sunucu yok, veri hiçbir yere gönderilmez

## Kullanım

`index.html` dosyasını tarayıcıda açman yeterli. GitHub Pages açıksa depo adresinden de çalışır.

Klavye: sol ve sağ ok tuşlarıyla sorular arasında gezinebilirsin.

## Veri

Kredi listesi `veri/leed-v41-bdc.json` dosyasındadır. Her kategori için:

```json
{ "ad": "Su verimliliği", "ozgun": "Water Efficiency", "en": 11,
  "on": [ { "ad": "...", "ozgun": "...", "sart": "..." } ],
  "kr": [ { "ad": "...", "ozgun": "...", "en": 6, "sart": "..." } ] }
```

## Uyarı

Şart metinleri LEED v4.1 BD+C puan kartının Türkçe özetidir ve resmî değildir. Gerçek bir başvuruda USGBC'nin güncel kılavuzu ve puan kartı esas alınmalıdır. LEED, U.S. Green Building Council'ın tescilli markasıdır; bu proje USGBC ile ilişkili değildir.

## Lisans

MIT
