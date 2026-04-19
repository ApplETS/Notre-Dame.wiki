## 🏗️ Architecture Générale (Vue Rapide)

Le projet suit une architecture **model-view-viewmodel** avec séparation claire entre :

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
