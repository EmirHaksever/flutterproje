# Alışveriş Listem

[English](README.en.md)

Flutter ile geliştirdiğim bu uygulamada aynı alışveriş listesini birden fazla kişi düzenleyebilir. Supabase Realtime, bir kişinin yaptığı değişiklikleri diğer kullanıcılara iletir.

[İki kullanıcıyla çalışan örneği dene](https://emirhaksever.com/projeler/alisveris-listem-flutter-supabase-mobil-uygulama) · [Ekranlar](https://emirhaksever.com/projeler/alisveris-listem-flutter-supabase-mobil-uygulama#ekranlar) · [CI sonuçları](https://github.com/EmirHaksever/flutterproje/actions)

<p align="center">
  <img src="docs/screens/alisveris-liste-detay.jpg" width="32%" alt="alisveris liste detay">
  <img src="docs/screens/alisveris-ai-asistan.jpg" width="32%" alt="alisveris ai asistan">
</p>

## Kodda nereden başlamalı?

| Konu | Kod |
|---|---|
| Liste ve ürün işlemleri | [Liste deposu](lib/repositories/list_repository.dart) |
| Liste paylaşımı | [Paylaşım işlemleri](lib/repositories/sharing_repository.dart) |
| PostgreSQL erişim politikaları | [Supabase migration dosyaları](supabase/migrations) |
| Model dönüşümleri ve kategori eşleme | [Birim testleri](test/unit_test.dart) |

## Yerel geliştirme

Flutter SDK ve bir Supabase projesi gerekir. Bağımlılıkları `flutter pub get` ile yükleyin. `.env.example` dosyasını `.env` adıyla kopyalayıp kendi geliştirme ortamınız için doldurun. Kendi Supabase projeniz için `lib/main.dart` içindeki istemci ayarlarını da güncelleyin. Android bildirimleri için Firebase kurulumu gerekir. Veritabanı şeması ve erişim politikaları için [migration dosyalarını](supabase/migrations) inceleyin. Uygulamayı `flutter run` ile açın.

## Testler

Örneğin “Market” sözcüğündeki “et” harfleri, uygulamanın bu kategoriyi et ürünü olarak sınıflandırmasına yol açmamalı. Bu durum için bir regresyon testi bulunuyor.

```sh
flutter analyze
flutter test
```

[GitHub Actions iş akışı](.github/workflows/ci.yml) statik analiz ve testlerin ardından web derlemesini de kontrol eder.
