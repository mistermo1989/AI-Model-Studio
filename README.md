# AI Model Studio

Flutter Android starter project for an offline-first AI fashion lookbook workflow.

## Target device
- vivo X200 Pro
- Android 17 / OriginOS 7
- User-reported 16 GB RAM and 512 GB storage

## Project contents (v0.5)
- Flutter dark UI with character, wardrobe, studio and settings areas
- Character and outfit local data models
- Native Flutter-to-Kotlin MethodChannel bridge template
- Kotlin inference backend interface with a fail-closed MNN placeholder
- Stable Diffusion 1.5 / MNN test model manifest (model weights are not included)
- Lookbook data models for multiple LOOKs, garment breakdowns and FRONT/SIDE/BACK views
- Device, offline model and lookbook workflow documentation

## Important implementation status
This repository is a source starter, **not a compiled APK**.
The MNN backend is only a placeholder. No model weights, MNN native libraries, ONNX Runtime package, identity adapter, pose-control pipeline, garment transfer pipeline, or catalog export implementation is included. Image generation is not functional yet.

## Build
Install Flutter and the Android SDK, then run:

```bash
flutter pub get
flutter analyze
flutter build apk --release
```

Expected APK output (after a successful build):
`build/app/outputs/flutter-apk/app-release.apk`

## Next milestones
1. Implement the Lookbook Editor UI.
2. Add a generation queue and multi-view review workflow.
3. Integrate and validate a real on-device inference runtime.
4. Add lookbook board export (PNG/PDF).
5. Test identity and outfit consistency on the target handset.

See the `docs/` directory for technical notes.
