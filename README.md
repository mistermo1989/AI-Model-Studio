# AI Model Studio — Editorial Lookbook UI

Flutter Android starter for a reusable character library, garment wardrobe and multi-look fashion lookbook.

## Design
Warm editorial palette (ivory paper, charcoal typography, muted olive and sand accents), spacious typography, garment breakdown and FRONT / SIDE / BACK image slots with model height and styling notes.

## Current milestone
- Character master library with local reference-photo import and height.
- Garment wardrobe with category, color, fabric and reference-photo import.
- Lookbook editor with reusable garments and FRONT / SIDE / BACK image imports.
- Editorial lookbook board preview with garment notes and height label.
- Local persistence through SharedPreferences; imported photos are copied to app-private storage.
- GitHub Actions workflow to analyze and build a release APK.

## AI status
This is a lookbook editor and local asset organizer. **It does not generate images yet.** No Stable Diffusion weights, MNN/ONNX runtime binaries, identity adapter, pose-control model or garment-transfer pipeline are bundled. Automated identity consistency and multi-view generation are future milestones and must be validated on the target vivo handset.

## Build
The workflow `.github/workflows/android-apk.yml` runs on pushes to `main` and can also be started manually from Actions. It creates the Android project, runs `flutter analyze`, builds a release APK and uploads `app-release.apk` as an Actions artifact.

Local build:
```bash
flutter create --platforms=android --org com.mistermo1989 .
flutter pub get
flutter analyze
flutter build apk --release
```

Target: vivo X200 Pro · Android 17 / OriginOS 7 · 16 GB RAM (device-reported target). Runtime compatibility and performance require testing on the actual phone.
