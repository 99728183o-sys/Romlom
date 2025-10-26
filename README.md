# ROMLAN - Flutter Starter (Offline Upscaler)

This is a starter Flutter project for ROMLAN — an offline photo & video upscaler app (HD → 4K/8K).  
It includes a UI, an example offline pipeline using FFmpeg, and a placeholder frame processor that upscales images using the `image` package.

## What is included
- `lib/main.dart` — app UI (splash, home, video upscaler UI, photo enhancer, editor stub)
- `lib/services/model_inference.dart` — end-to-end pipeline that:
  - extracts frames with FFmpeg,
  - processes each frame in an isolate (placeholder upscale),
  - reassembles video and attaches original audio.
- `pubspec.yaml` — dependencies (including tflite packages for when you add a model).
- `.github/workflows/flutter_build.yml` — GitHub Actions workflow to build Android APK and upload artifact.

## How to build locally (Android APK - debug)
1. Install Flutter SDK and Android toolchain.
2. Clone or extract this project.
3. Run:
```bash
flutter pub get
flutter build apk --debug
```
The debug APK will be in `build/app/outputs/flutter-apk/app-debug.apk`.

## How to produce a release-signed APK (recommended for distribution)
Follow Flutter docs: https://flutter.dev/docs/deployment/android

## GitHub Actions (automatic APK build)
This repo contains a GitHub Actions workflow that builds the debug APK on pushes to `main` and uploads it as an artifact.

## Replacing the placeholder model with TFLite
- Place your `sr_model.tflite` in `assets/models/` and keep `pubspec.yaml` asset entry.
- Modify `_isolateEntry` in `lib/services/model_inference.dart` to load the TFLite interpreter and run inference on the decoded frame/tiles.

## Notes
- 8K processing is heavy. Implement tiling and GPU delegates for production.
- This starter uses a placeholder processor so you can test the full pipeline end-to-end.

