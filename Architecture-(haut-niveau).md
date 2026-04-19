## 🏗️ Architecture Générale (Vue Rapide)

Le projet suit une architecture **model-view-viewmodel**, tel que défini dans la [documentation Flutter](https://docs.flutter.dev/app-architecture/guide#mvvm) avec séparation claire entre :

```
┌─────────────────────────────────────────────┐
│            Présentation (UI Layer)          │
│  Views, ViewModels, Widgets, Navigation     │
├─────────────────────────────────────────────┤
│          Métier (Domain Layer)              │
│      Entities, Models, Constants            │
├─────────────────────────────────────────────┤
│           Données (Data Layer)              │
│  Repositories, Services, Models API         │
├─────────────────────────────────────────────┤
│         Infrastructure External             │
│    APIs, Bases de données, Firebase         │
└─────────────────────────────────────────────┘
```

La 
