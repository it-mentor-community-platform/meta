# Auth Service

## Необходимый контекст

- Telegram Mini App init data https://docs.telegram-mini-apps.com/platform/init-data, https://docs.telegram-mini-apps.com/platform/launch-parameters
- JWT (структура, подпись, claims) - https://auth0.com/docs/secure/tokens/json-web-tokens
- [Бизнес аналитика](../../../business-analytics/functionality/authentication-and-authorization.md) аутентификации и авторизации

## Стек

- Spring Boot 3
- Spring Data JDBC
- Liquibase
- JJWT для генерации JWT

## Взаимодействия

Входящие:
- REST эндпоинты

Исходящие:
- Kafka
- REST вызовы в Profile Service (поиск профиля для Dummy аутентификации)

## Схема БД

```mermaid
erDiagram
    Users {
        bigint id PK
        bigint telegram_user_id UK
    }

    Roles {
        bigint id PK
        string name UK
    }

    Users_Roles {
        bigint user_id FK
        bigint role_id FK
    }

    Users ||--o{ Users_Roles : "id = user_id"
    Roles ||--o{ Users_Roles : "id = role_id"
```

Индексы:
- `Users` - уникальный индекс на значение `telegram_user_id` для проверки уникальности пользователя
- `Roles` - уникальный индекс на значение `name`
- `User_Roles` - уникальный композитный индекс на комбинацию значений `user_id` и `role_id`

Список ролей перечислен в [бизнес аналитике](../../../business-analytics/functionality/authentication-and-authorization.md) аутентификации и авторизации.

## Схема REST API

Для всех методов передаются [кастомные заголовки запроса](https://github.com/it-mentor-community-platform/meta/blob/main/system-analytics/services/gateway/index.md#%D0%BF%D1%80%D0%B0%D0%B2%D0%B8%D0%BB%D0%B0-security) с Telegram Id и ролями пользователя (но принимаются только необходимые в рамках конкретного запроса).

### Ответ в случае ошибки

Актуально для всех методов.

Код должен соответствовать ситуации (перечислено ниже), тело:
```
{
  "message": "Текст ошибки"
}
```

### Авторизация через Telegram

`POST /api/auth/by-telegram`

Тело запроса (`Content-Type: application-json`)
```
{
  "initDataRaw": "..."
}
```

Ответ в случае успеха: `200 OK` с JWT токеном, установленном в кастомный заголовок `X-Access-Token`.

Данные пользователя из init data (`username`, `first_name`, `last_name`, `photo_url`) передаются в событие [`auth.user.created`](#producer-для-топика-authusercreated) при регистрации или [`auth.user.authenticated`](#producer-для-топика-authuserauthenticated) при повторном входе.

Коды ошибок:

- 400 - ошибки валидации (initDataRaw отсутствует или некорректна)
- 500 - неизвестная ошибка

### Авторизация через Dummy метод

`POST /api/auth/by-dummy`

Тело запроса (`Content-Type: application-json`)
```
{
  // ровно одно из трёх полей:
  "telegram_user_id": 123456789,
  "telegram_url": "https://t.me/zhukovsd",
  "github_profile_url": "https://github.com/zhukovsd",

  "roles": ["ROLE_1", "ROLE_2"]
}
```

Поиск пользователя:
- `telegram_user_id` - ищем в `Users` по `telegram_user_id`
- `telegram_url` - находим профиль через [поиск профиля по ссылке на Telegram](../profile-service/index.md#внутренний-эндпоинт-поиска-профиля-по-ссылке-на-telegram) в Profile Service
- `github_profile_url` - находим профиль через [поиск профиля по ссылке на GitHub аккаунт](../profile-service/index.md#внутренний-эндпоинт-поиска-профиля-по-ссылке-на-github-аккаунт) в Profile Service

Формат ссылок проверяет Profile Service, его `400` возвращаем как свой `400`.

Ответ в случае успеха: `200 OK` с JWT токеном, установленном в кастомный заголовок `X-Access-Token`.

Коды ошибок:

- 400 - ошибки валидации (примеры - не передано ни одного или передано больше одного поля для поиска пользователя, некорректная ссылка, неизвестные системе роли)
- 404 - пользователь не найден
- 500 - неизвестная ошибка (в том числе недоступность Profile Service)

### Внутренний эндпоинт для создания пользователей

Используется при импорте пользователей из Google Spreadsheet. Поддерживает создание и обновление пользователей и их ролей.

`POST /api/auth/internal/user`

Тело запроса (`Content-Type: application-json`)
```
{
  "telegram_user_id": 1,
  "roles": ["ROLE_1", "ROLE_2"]
}
```

Ответ в случае успеха: `201 Created` если пользователь был создан, `200 OK` если профиль был обновлён.

Коды ошибок:

- 400 - ошибки валидации (пример - неизвестные системе роли)
- 500 - неизвестная ошибка

### Внутренний эндпоинт для получения списка пользователей по их telegram user id

`GET /api/auth/internal/users`

GET параметры:
- `telegram_user_ids` - список telegram user id пользователей через запятую

```
[
  {
    "telegram_user_id": 1,
    "roles": ["ROLE_1", "ROLE_2"]
  }
]
```

Если один или несколько пользователей для переданных `telegram_user_ids` не найден, мы не включаем его в ответ.

Коды ошибок:

- 400 - ошибки валидации (пример - некорректно сформированный список `telegram_user_ids`)

### Админский эндпоинт для управления ролями пользователей

`PATCH /api/auth/admin/user?telegram_user_id=${:id}`

Тело запроса (`Content-Type: application-json`)
```
{
  "roles": ["ROLE_1", "ROLE_2"]
}
```

[Бизнес-аналитика](https://github.com/it-mentor-community-platform/meta/blob/main/business-analytics/functionality/admin-functionality.md#%D1%83%D0%BF%D1%80%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D1%80%D0%BE%D0%BB%D1%8F%D0%BC%D0%B8) управления ролями.

Коды ошибок:

- 400 - ошибки валидации (примеры - невалидная роль, невалидный или отсутствующий `telegram_user_id`)
- 403 - у юзера, делающего запрос, нет роли ADMIN; попытка добавить/убрать роль `ADMIN` у себя или другого пользователя
- 404 - юзер не найден

## Kafka

### Producer для топика `auth.user.created`

Сообщение отправляется в топик при создании нового пользователя - при авторизации через Telegram или импорте.

`telegram_username`, `first_name`, `last_name`, `photo_url` - из Telegram init data (`user.username`, `user.first_name`, ...). При импорте и если поля нет в init data - `null`.

Payload сообщения:
```
{
  "telegram_user_id": bigint,
  "telegram_username": string, // может быть null
  "first_name": string, // может быть null
  "last_name": string, // может быть null
  "photo_url": string // может быть null
}
```

### Producer для топика `auth.user.authenticated`

Сообщение отправляется в топик при авторизации (не регистрации!) пользователя.

`photo_url` - из Telegram init data, `null`, если фото не загружено или скрыто настройками приватности Telegram.

Payload сообщения:
```
{
  "telegram_user_id": bigint,
  "telegram_username": string, // может быть null
  "first_name": string, // может быть null
  "last_name": string, // может быть null
  "photo_url": string, // может быть null
  "roles": ["ROLE_1", "ROLE_2"]
}
```
