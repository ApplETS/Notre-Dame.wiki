## 🏗️ Architecture Générale (Vue Rapide)

Le projet suit une architecture **model-view-viewmodel**, tel que défini dans la [documentation Flutter](https://docs.flutter.dev/app-architecture/guide#mvvm) avec séparation claire entre :

```
┌─────────────────────────────────────────────┐
│            Views (UI Layer)                 │
│          Affichage des pages                │
├─────────────────────────────────────────────┤
│              View Models                    │
│          Logique d'affichage                │
├─────────────────────────────────────────────┤
│               Repository                    │
│          Logique sur les données            │
├─────────────────────────────────────────────┤
│                Services                     │
│            Accès aux données                │
└─────────────────────────────────────────────┘
```

Les couches sont séparées en fonction de leur responsabilité:
- **Views:** responsable pour présenter les données aux utilisateurs et effectuer les interractions. Celle-ci est séparée en deux parties:
- **View Models:** Expose les propriétés affichées et les commandes de l’interface Utilisateur (UI)
- **Repositories:** gère la mutation des données, la gestion du cache et la logique de rééssaie
- **Services:** abstraction des APIs externes, cette couche ne contient pas d'état
