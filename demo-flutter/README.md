# demo-flutter

The trading demo in Flutter: the native demos screen for screen, over the released
`funnelbase_flutter` from pub.dev. `pubspec_overrides.local-sdk.yaml` points it at `../packages`
instead, for an unreleased change. How to configure and run it is in
[docs/sdk-flutter.md](../docs/sdk-flutter.md#the-demo-app); the taxonomy it sends is
[docs/demo-app.md](../docs/demo-app.md)'s.

```bash
flutter pub get                      # here: the demo is not in the root workspace
cp config.example.json config.json   # fill in the ingest keys
flutter run --dart-define-from-file=config.json
flutter test
```
