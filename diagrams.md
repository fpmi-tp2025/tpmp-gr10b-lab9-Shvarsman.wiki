### Архитектура проекта

```
FoodOrderApp/
├── AppDelegate.swift
├── SceneDelegate.swift
├── Views/
│   ├── LoginView.swift
│   ├── MenuView.swift
│   ├── CartView.swift
│   └── OrderHistoryView.swift
├── Models/
│   ├── User.swift
│   ├── MenuItem.swift
│   └── Order.swift
├── Persistence/
│   ├── CoreDataManager.swift
│   └── DataSeeder.swift
└── Utilities/
    └── Extensions.swift
```

### Описание
- **Views**: содержит представления интерфейса.
- **Models**: определяет структуры данных.
- **Persistence**: управляет сохранением и загрузкой данных.
- **Utilities**: вспомогательные классы и методы.

### Диаграмма

![FileStructureDiagram](https://github.com/user-attachments/assets/fa4d4aa0-9230-44f3-a0ca-9b6a3fd9214a)
