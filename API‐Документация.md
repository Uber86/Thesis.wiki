## 🔗 Базовый URL
```
http://localhost:8080
```

## 🔐 Авторизация и аутентификация

### Регистрация пользователя
`POST /register`

**Тело запроса:**
```json
{
  "username": "string",
  "password": "string",
  "firstName": "string",
  "lastName": "string",
  "phone": "+7 (999) 999-99-99",
  "role": "USER"
}
```

### Авторизация пользователя
`POST /login`

**Тело запроса:**
```json
{
  "username": "string",
  "password": "string"
}
```

### Смена пароля
`POST /users/set_password`

**Требуется аутентификация**

**Тело запроса:**
```json
{
  "currentPassword": "string",
  "newPassword": "string"
}
```

## 👤 Профиль пользователя

### Получение информации о пользователе
`GET /users/me`

### Обновление информации
`PATCH /users/me`

**Тело запроса:**
```json
{
  "firstName": "string",
  "lastName": "string",
  "phone": "+7 (999) 999-99-99"
}
```

### Обновление аватара
`PATCH /users/me/image`

**Формат:** multipart/form-data  
**Параметр:** image (файл)

## 📢 Объявления

### Получение всех объявлений
`GET /ads`

**Ответ:**
```json
{
  "count": 0,
  "results": [
    {
      "author": 0,
      "image": "string",
      "pk": 0,
      "price": 0,
      "title": "string"
    }
  ]
}
```

### Создание объявления
`POST /ads`

**Формат:** multipart/form-data  
**Параметры:**
- properties (JSON)
- image (файл)

**Пример properties:**
```json
{
  "title": "string",
  "price": 0,
  "description": "string"
}
```

### Получение информации об объявлении
`GET /ads/{id}`

### Обновление объявления
`PATCH /ads/{id}`

**Тело запроса:**
```json
{
  "title": "string",
  "price": 0,
  "description": "string"
}
```

### Удаление объявления
`DELETE /ads/{id}`

### Обновление изображения объявления
`PATCH /ads/{id}/image`

**Формат:** multipart/form-data  
**Параметр:** image (файл)

### Получение моих объявлений
`GET /ads/me`

## 💬 Комментарии

### Получение комментариев к объявлению
`GET /ads/{id}/comments`

**Ответ:**
```json
{
  "count": 0,
  "results": [
    {
      "author": 0,
      "authorImage": "string",
      "authorFirstName": "string",
      "createdAt": 0,
      "pk": 0,
      "text": "string"
    }
  ]
}
```

### Добавление комментария
`POST /ads/{id}/comments`

**Тело запроса:**
```json
{
  "text": "string"
}
```

### Обновление комментария
`PATCH /ads/{adId}/comments/{commentId}`

**Тело запроса:**
```json
{
  "text": "string"
}
```

### Удаление комментария
`DELETE /ads/{adId}/comments/{commentId}`

## 🔗 Полезные ссылки
- [Swagger UI](http://localhost:8080/swagger-ui.html)
- [OpenAPI спецификация](http://localhost:8080/v3/api-docs)

## ⚠️ Коды ошибок
- 400 - Неверный запрос
- 401 - Не авторизован
- 403 - Доступ запрещен
- 404 - Не найдено
```