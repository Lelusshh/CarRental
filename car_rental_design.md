# DESIGN DOC: Car Rental Service

### Разработать сервис для аренды автомобилей (автопрокат)

## 1) Поведение:

#### Поиск доступных автомобилей по классам, оформление аренды, просмотр каталога авто и управление бронированиями

## 2) Сущности:

1. Пользователь (User)

2. Категория / Класс авто (Category)

3. Автомобиль (Car)

4. Аренда / Бронь (Rental)

## 3) API

### `POST /users`

Создание пользователя

```
{
  "id": "Int",
  "name": "Str",
  "phone": "Str",
  "email": "Str"
}
```

### `GET /users/{id}`

Получение информации о пользователе

```
{
  "id": "Int",
  "name": "Str",
  "phone": "Str",
  "email": "Str"
}
```

### `PATCH /users/{id}`

Изменение данных пользователя

```
{
  "name": "Str",
  "phone": "Str",
  "email": "Str"
}
```

### `POST /categories`

Создание категории / класса авто (Эконом, Комфорт, Внедорожник)

```
{
  "id": "Int",
  "name": "Str"
}
```

### `GET /categories`

Получение списка всех категорий авто

```
[
  {
    "id": "Int",
    "name": "Str"
  }
]
```

### `PATCH /categories/{id}`

Изменение названия категории

```
{
  "name": "Str"
}
```

### `POST /cars`

Добавление автомобиля в парк

```
{
  "id": "Int",
  "category_id": "Int",
  "brand_model": "Str",
  "license_plate": "Str",
  "price_per_day": "Int"
}
```

### `GET /cars/{id}`

Получение информации о конкретном автомобиле

```
{
  "id": "Int",
  "category_id": "Int",
  "brand_model": "Str",
  "license_plate": "Str",
  "price_per_day": "Int"
}
```

### `GET /cars`

Получение списка автомобилей (с возможностью фильтрации по категории)

```
[
  {
    "id": "Int",
    "category_id": "Int",
    "brand_model": "Str",
    "license_plate": "Str",
    "price_per_day": "Int"
  }
]
```

### `PATCH /cars/{id}`

Изменение параметров автомобиля (суточный тариф, модель)

```
{
  "brand_model": "Str",
  "price_per_day": "Int"
}
```

### `POST /rentals`

Оформление аренды автомобиля

```
{
  "id": "Int",
  "car_id": "Int",
  "user_id": "Int",
  "days_count": "Int",
  "total_price": "Int"
}
```

### `GET /rentals/{id}`

Получение информации о конкретной аренде

```
{
  "id": "Int",
  "car_id": "Int",
  "user_id": "Int",
  "days_count": "Int",
  "total_price": "Int"
}
```

### `GET /users/{user_id}/rentals`

Получение всех аренд конкретного пользователя

```
[
  {
    "id": "Int",
    "car_id": "Int",
    "user_id": "Int",
    "days_count": "Int",
    "total_price": "Int"
  }
]
```

### `PATCH /rentals/{id}`

Изменение параметров брони (количество дней, пересчет цены)

```
{
  "days_count": "Int",
  "total_price": "Int"
}
```

## 4) Схема Базы Данных (Database Schema)

### Table: `users`

| id  | name | password | last_name | role | type |
| :-- | :--- | :------- | :-------- | ---- | ---- |

### Table: `cars`

| id  | category_id | brand | price | owner |
| :-- | :---------- | :---- | :---- | :---- |

### Table: `rentals`

| id  | car_id | user_id | total_days |     |     |     |
| :-- | :----- | :------ | :--------- | :-- | --- | --- |
|     |        |         |            |     |     |     |
