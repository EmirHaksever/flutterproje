# Alışveriş Listem

[Türkçe](README.md)

A shared shopping list built with Flutter and Supabase. Realtime updates keep collaborators in sync. PostgreSQL policies control access to the lists.

[Interactive demo](https://emirhaksever.com/projeler/alisveris-listem-flutter-supabase-mobil-uygulama) · [Sharing logic](lib/repositories/sharing_repository.dart) · [Database migrations](supabase/migrations) · [CI](https://github.com/EmirHaksever/flutterproje/actions)

<p align="center">
  <img src="docs/screens/alisveris-liste-detay.jpg" width="32%" alt="alisveris liste detay">
  <img src="docs/screens/alisveris-ai-asistan.jpg" width="32%" alt="alisveris ai asistan">
</p>

## Local development

Install Flutter and copy `.env.example` to `.env`. Before running against your own database, configure the Supabase client in `lib/main.dart` and review the required schema and migrations. Android notifications also need Firebase configuration.

```sh
flutter pub get
flutter analyze
flutter test
flutter run
```

[Tests](test/unit_test.dart) cover model parsing, category matching and UI behavior. One regression test checks that the Turkish word “Market” does not match the meat category just because it contains “et”.
