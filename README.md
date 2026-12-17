# hava_durumu

[OpenWeatherMap](https://openweathermap.org/) API'sini kullanarak seçilen Türkiye şehirleri için hava durumunu gösteren PHP uygulaması.

## Özellikler

- Çoklu şehir seçimi (81 il, açılır liste)
- Anlık hava durumu ve tahmin verisi (Türkçe, Celsius)
- Gündüz/gece durumuna göre değişen arka plan rengi
- [Semantic UI](https://semantic-ui.com/) ile hazırlanmış arayüz, hava durumu ikonları `img/` altında

## Yapı

| Dosya | Açıklama |
| --- | --- |
| `index.php` | Şehir seçim formu ve ana sayfa |
| `functions.php` | API istekleri ve yardımcı fonksiyonlar |
| `sehir.html.php` | Şehir başına hava durumu şablonu |
| `css/`, `js/`, `img/` | Stiller, betikler ve ikonlar |

## Kurulum

1. PHP 7+ kurulu olmalı ve `allow_url_fopen` açık olmalıdır.
2. [OpenWeatherMap](https://openweathermap.org/api)'ten ücretsiz bir API anahtarı alın.
3. `functions.php` içindeki `$api_key` değerini kendi anahtarınızla değiştirin.
4. Proje klasöründe PHP'nin yerleşik sunucusunu başlatın:

   ```sh
   php -S localhost:8000
   ```

5. Tarayıcıda `http://localhost:8000` adresini açın.

## Lisans

[MIT](LICENSE)
