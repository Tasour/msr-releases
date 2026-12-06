# mon-suivi-running — canal de distribution

Ce dépôt public ne contient **que** l’application Android et son manifeste de mise à jour.
Aucun code source, aucune donnée personnelle, aucun jeton.

- `latest.json` : version publiée (code, nom, URL de l’APK, SHA-256).
- `app-debug.apk` : application signée, installable manuellement.

L’application vérifie `releases/latest/download/latest.json` au démarrage.
