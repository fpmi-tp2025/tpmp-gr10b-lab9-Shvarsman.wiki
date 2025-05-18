## Схема базы данных

### Модель данных CoreData

![ER-диаграммы](https://github.com/user-attachments/assets/e9624825-f597-434d-9674-f0f78ec5b639)


### Описание сущностей
- **User**: id, email, passwordHash, name
- **MenuItem**: id, title, description, price, imageUrl
- **Order**: id, date, status, userId
- **OrderItem**: id, menuItemId, quantity, orderId

Связи:
- Один пользователь может иметь много заказов.
- Один заказ может содержать несколько блюд.