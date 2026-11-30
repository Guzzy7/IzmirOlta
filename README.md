# Körfez Olta

İzmir Körfezi ve çevresi için kıyı balıkçılığı haritası. Kıyıda olta atılabilecek noktaları gösterir; bir noktaya dokununca orada tutulan balıklar, her balık için kullanılan yem ve takım, en iyi saatler ve anlık hava/deniz durumu açılır.

## Özellikler

- 12 kıyı noktası: Urla, Güzelbahçe, İnciraltı, Üçkuyular, Göztepe, Konak, Pasaport, Alsancak, Karşıyaka, Bostanlı, Mavişehir ve Yeni Foça
- Her nokta için zemin bilgisi, atış yönü ve haritada 10 / 30 / 60 m atış mesafesi işaretleri
- Balık bazında yem ve takım bilgisi
- Anlık rüzgâr, dalga yüksekliği, su ve hava sıcaklığı
- Denizde herhangi bir noktaya dokununca derinlik
- Derinlik renkleri ve kontur çizgileri katmanı

## Veri kaynakları

- Harita: [OpenStreetMap](https://www.openstreetmap.org)
- Derinlik: [EMODnet Bathymetry](https://emodnet.ec.europa.eu/en/bathymetry)
- Hava ve deniz durumu: [Open-Meteo](https://open-meteo.com)
- Balık ve yem bilgileri: balıkçı forumları, yerel haberler ve kıyı balıkçılığı rehberlerinden derlendi

Uygulama internet bağlantısı gerektirir.

## Klasör yapısı

```
www/index.html                 Uygulamanın kendisi
assets/                        Uygulama ikonu
.github/workflows/android.yml  APK derleme tarifi (GitHub Actions)
package.json                   Capacitor bağımlılıkları
capacitor.config.json          Uygulama adı ve kimliği
serve.ps1                      Bilgisayarda önizleme için yerel sunucu
```

## APK'yı indirme

1. Deponun **Actions** sekmesine gir.
2. En son başarılı (yeşil tikli) **Android APK** çalışmasını aç.
3. Sayfanın altındaki **Artifacts** bölümünden `korfez-olta-apk` dosyasını indir ve zip'ten `app-debug.apk` dosyasını çıkar.
4. Telefona gönderip aç; "bilinmeyen kaynaklardan yükleme" iznini ver.

`main` dalına her yükleme yeni bir APK derler. Derlemeyi elle başlatmak için Actions sekmesinde **Android APK → Run workflow** kullanılabilir.

> Bu bir test (debug) APK'sıdır. Her derleme farklı anahtarla imzalandığı için yeni sürümü kurmadan önce eskisini kaldırmak gerekir.

## Bilgisayarda önizleme

```powershell
powershell -ExecutionPolicy Bypass -File serve.ps1
```

Sonra tarayıcıda `http://localhost:8765` adresini aç.

## Uyarı

Amatör balıkçılıkta 6/2 Numaralı Amatör Amaçlı Su Ürünleri Avcılığı Tebliği geçerlidir (olta ve iğne sayısı, günlük av miktarı, asgari boylar, yasak bölgeler). Avlanmadan önce güncel kuralları kontrol et.
