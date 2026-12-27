# YKS Odak — Android APK Oluşturma Rehberi

Bu paket, **YKS Odak** uygulamasını Capacitor ve Android Studio kullanarak doğrudan `.apk` dosyasına dönüştürmen için hazırlandı.

## Gereksinimler
- Node.js (LTS sürümü)
- Android Studio (Android SDK dahil)

## Adımlar (Terminalde)
1. Bu klasörde terminali aç ve bağımlılıkları yükle:
   ```bash
   npm install
   ```
2. Android projesini oluştur:
   ```bash
   npx cap add android
   npx cap sync android
   ```
3. Android Studio'yu aç:
   ```bash
   npx cap open android
   ```
4. Android Studio açıldıktan sonra üst menüden **Build > Build Bundle(s) / APK(s) > Build APK(s)** seçeneğine tıkla.
5. Oluşan `.apk` dosyası `android/app/build/outputs/apk/debug/app-debug.apk` yolunda hazır olur. Bu dosyayı telefonuna atıp kurabilirsin.

## Deneyap Sunumu İçin İpucu
- İlk açılışta uygulama örnek deneme ve konu verileriyle gelir; jüride grafikleri ve akıllı koç önerilerini anında gösterebilirsin.
- Tüm veriler cihazın yerel depolamasında (`localStorage`) saklandığı için internetsiz ortamda da çalışmaya devam eder.
