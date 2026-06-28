# Générer l'APK MinClipFR V1 sans PC puissant

## Méthode la plus simple : GitHub Actions

1. Crée un compte GitHub si besoin.
2. Crée un nouveau dépôt nommé `minclipfr`.
3. Envoie tous les fichiers de ce dossier dans le dépôt.
4. Va dans l'onglet **Actions**.
5. Clique sur **Build Android APK**.
6. Clique sur **Run workflow**.
7. Quand le build est fini, ouvre le résultat et télécharge l'artifact `minclipfr-v1-apk`.
8. Dans le zip téléchargé, récupère `app-release.apk`.
9. Envoie l'APK sur ton Android et installe-la.

## Méthode PC

```bash
flutter create --platforms=android .
flutter pub get
flutter build apk --release
```

APK générée :

```text
build/app/outputs/flutter-apk/app-release.apk
```

## Important

Android peut afficher un avertissement car l'APK n'est pas publiée sur le Play Store. Il faut autoriser l'installation depuis la source utilisée pour ouvrir le fichier.
