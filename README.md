# MinClipFR V1

Vraie base Flutter Android.

Fonctions V1 :
- importer une vidéo locale ;
- lire la vidéo ;
- choisir un début et une fin ;
- exporter un clip vertical 9:16 en MP4 via FFmpeg.

## Installation dev
1. Installer Flutter : https://docs.flutter.dev/get-started/install
2. Ouvrir le dossier dans Android Studio ou VS Code.
3. Lancer :

```bash
flutter pub get
flutter run
```

## Générer APK
```bash
flutter build apk --release
```

APK générée :
`build/app/outputs/flutter-apk/app-release.apk`

## Limite V1
Cette version ne télécharge pas encore YouTube/TikTok et ne génère pas encore les sous-titres IA. C'est volontaire : on commence par une base testable.
