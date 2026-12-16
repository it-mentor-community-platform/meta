# Profile Service

## Стек

- Spring Boot 3
- Spring Data JDBC
- Spring Kafka
- Liquibase

## Взаимодействия

Входящие:
- REST эндпоинты
- Kafka

## Схема БД

```mermaid
erDiagram
    Profiles {
        bigint id PK
        bigint telegram_user_id
    }

    Profiles_Details {
        bigint id PK
        bigint profile_id FK
        string detail_name
        string detail_value
    }

    Achievements {
        bigint id PK
        bigint profile_id FK
        string achievement_type "PROJECTS_SPRINTER, FIRST_PROJECT, ..."
        bigint earned_timestamp "Unix timestamp в секундах получения ачивки"
        bool publicly_visible "Видна ли ачивка в публичном профиле"
    }

    Projects {
        bigint id PK
        bigint author_telegram_user_id
        string github_repository_url
        string programming_language "Java, Python, ..."
        string roadmap_project "HANGMAN, SIMULATION, ..., OTHER"
        bigint added_timestamp "Unix timestamp в секундах момента добавления проекта"
    }

    Reviews {
        bigint id PK
        bigint project_id FK
        bigint reviewer_telegram_user_id
        string url
        bigint added_timestamp "Unix timestamp момента добавления отзыва"
    }

    Profiles ||--o{ Profiles_Details : has
    Profiles ||--o{ Achievements : has
    Projects ||--o{ Reviews : has
```

Индексы:
- Unique композитный индекс на колонки `profile_id`, `detail_name` таблицы `Profiles_Details`
- Индекс по `Projects.author_telegram_user_id` для поиска проектов по автору
- Unique индекс на `Projects.github_repository_url` для проверки уникальности проекта
- Unique составной индекс на колонки `profile_id`, `achievement_type` таблицы `Achievements`
- Индекс по `Reviews.reviewer_telegram_user_id` для поиска ревью по ментору

## Схема REST API

Для всех методов (кроме `/internal`) передаются [кастомные заголовки запроса](https://github.com/it-mentor-community-platform/meta/blob/main/system-analytics/services/gateway/index.md#%D0%BF%D1%80%D0%B0%D0%B2%D0%B8%D0%BB%D0%B0-security) с Telegram Id и ролями пользователя (но принимаются только необходимые в рамках конкретного запроса).

### Ответ в случае ошибки

Актуально для всех методов.

Код должен соответствовать ситуации (перечислено ниже), тело:
```
{
  "message": "Текст ошибки"
}
```

### Получение публичного профиля текущего пользователя

`GET /api/profile/profile`

Ответ в случае успеха: `200 OK`. Тело:

```
{
  "profile_id": 1,
  "telegram_user_id": 1,
  "details": {
    "github_profile_url": "https://github.com/zhukovsd",
    "telegram_url": "https://t.me/zhukovsd",
    "first_name": "Sergey",
    "photo_url": "https://t.me/i/userpic/320/zhukovsd.jpg"
  },
  "achievements": [
    {
      "type": "FIRST_PROJECT",
      "earned_timestamp": 1766342407
    }
  ]
}
```

Любое поле `details` может отсутствовать: у импортированного профиля может не быть `first_name` / `last_name` / `photo_url`, у пользователя без username в Telegram - `telegram_url`, у пользователя без фото (или со скрытым настройками приватности Telegram) - `photo_url`.

`photo_url` - ссылка на аватар из Telegram init data. Ссылка может устареть (Telegram меняет её при смене фото) - фронтенд показывает инициалы, если картинка не загружается.

`achievements` - публично доступные ачивки текущего пользователя.

Коды ошибок:

- 500 - неизвестная ошибка
- 404 - отсутствие профиля для текущего пользователя

### Получение публичного профиля другого пользователя

`GET /api/profile/profile/${:id}`

`id` - идентификатор профиля (`Profiles.id`), не Telegram user id. Используется в ссылках на профиль: на сайте (`/profiles/<id>`) и в диплинке Mini App (`startapp=profile_<id>`).

Ответ в случае успеха: `200 OK`. Тело аналогично профилю текущего пользователя.

Коды ошибок:

- 500 - неизвестная ошибка
- 404 - отсутствие профиля для данного пользователя

### Обновление публичного профиля текущего пользователя

Метод поддерживает передачу одного или нескольких полей профиля. Ачивки управляются отдельно.

`PATCH /api/profile/profile`

Тело запроса (`Content-Type: application/json`) - плоский объект с изменяемыми полями (`first_name`, `last_name`, `github_profile_url`), без вложенного `details`:
```
{
  "first_name": "Sergey",
  "last_name": "Zhukov",
  "github_profile_url": "https://github.com/zhukovsd"
}
```

Валидация:
- Ссылка на GitHub профиль должна иметь вид `https://github.com/${:username}`, где username - валидный GitHub username (латинские буквы, цифры, дефис). Ссылка на репозиторий не принимается
- `first_name` - непустая строка после обрезки пробелов, не длиннее 64 символов
- `last_name` - не длиннее 64 символов, пустая строка очищает фамилию

Ответ в случае успеха: `200 OK`. Тело - текущее состояние профиля пользователя (со всеми полями, а не только теми, что были переданы в PATCH запросе).

Коды ошибок:

- 400 - ошибки валидации (невалидные поля или значения)
- 403 - попытка изменить "telegram_url" или "photo_url"
- 404 - профиль текущего пользователя не существует
- 409 - GitHub аккаунт уже привязан к другому профилю
- 500 - неизвестная ошибка

### Получение списка всевозможных ачивок

Метод возвращает список всех поддерживаемых системой ачивок, с информацией о том получена ли каждая из них текущим пользователем.

`GET /api/profile/achievements`

Ответ в случае успеха: `200 OK`. Тело:

```
[
  {
    "type": "FIRST_PROJECT",
    "earned_timestamp": 1766342407, // timestamp >0 означает, что ачивка получена
    "description": "Сдан первый проект!",
    "publicly_visible": true
  },
  {
    "type": "PROJECTS_SPRINTER",
    "earned_timestamp": 0, // timestamp 0 означает, что ачивка не получена
    "description": "Все проекты быстрее чем за полгода",
    "publicly_visible": true
  },
  {
    "type": "BILINGUAL",
    "earned_timestamp": 1766342407, // timestamp >0 означает, что ачивка получена
    "description": "Сданы проекты на 2 разных языках",
    "publicly_visible": false // пример полученной ачивки, которая не будет отображаться в публичном профиле
  }
]
```

### Управление видимостью ачивки в публичном профиле текущего пользователя

`PATCH /api/profile/achievement/?type=${:type}`

Тело запроса (`Content-Type: application/json`):

```
{
  "publicly_visible": true
}
```

Проверки:
- Существующий тип ачивки
- У юзера есть ачивка, которую он пытается редактировать

Ответ в случае успеха: `200 OK`. Тело - DTO одной отредактированной ачивки (элемент массива из респонса `GET /api/achievements`).

Коды ошибок:

- 400 - ошибки валидации (невалидный тип)
- 404 - профиль текущего пользователя не существует
- 403 - у юзера нет ачивки, которую он пытается редактировать
- 500 - неизвестная ошибка

### Внутренний эндпоинт для импорта профиля

Используется при импорте пользователей из Google Spreadsheet. Поддерживает создание профиля и добавление деталей. Уже сохраненные детали не обновляются  

`PUT /api/profile/internal/profile`

Тело запроса (`Content-Type: application-json`)
```
{
  "telegram_user_id": 1,
  "details": {
    "github_profile_url": "https://github.com/zhukovsd",
    "telegram_url": "https://t.me/zhukovsd"
  }
}
```

Ответ в случае успеха: `201 Created` если профиль был создан, `200 OK` если профиль был обновлён.

Коды ошибок:

- 400 - ошибки валидации (невалидные поля)
- 500 - неизвестная ошибка

### Внутренний эндпоинт создания профиля

Используется при создании профиля для участников сообщества не попавших на таблицу студентов, например, менторы не сдававшие проекты. Поддерживает создание профиля с деталями.

`POST /api/profile/internal/profile`

Тело запроса (`Content-Type: application-json`)
```
{
  "telegram_user_id": 1,
  "details": {
    "github_profile_url": "https://github.com/zhukovsd",
    "telegram_url": "https://t.me/zhukovsd"
  }
}
```

Ответ в случае успеха: `201 Created` при успешном создании профиля.

Коды ошибок:

- 400 - ошибки валидации (невалидные поля)
- 409 - профиль с переданным `telegram_user_id` уже существует
- 500 - неизвестная ошибка

### Внутренний эндпоинт поиска профиля по ссылке на GitHub аккаунт

`GET /api/profile/internal/profile/by-github-profile-url?url=${:url}`

Ответ в случае успеха: `200 OK`, тело:

```
{
  "telegram_user_id": 1,
  "details": {
    "github_profile_url": "https://github.com/zhukovsd",
    "telegram_url": "https://t.me/zhukovsd",
    ...
  }
}
```

Коды ошибок:

- 400 - ошибки валидации запроса (например, переданная ссылка не является ссылкой на GitHub профиль)
- 500 - неизвестная ошибка
- 404 - профиль не найден

### Внутренний эндпоинт поиска профиля по ссылке на Telegram

Формат ссылки, пример - https://t.me/zhukovsd.

`GET /api/profile/internal/profile/by-telegram-url?url=${:url}`

Ответ в случае успеха: `200 OK`, тело:

```
{
  "telegram_user_id": 1,
  "details": {
    "github_profile_url": "https://github.com/zhukovsd",
    "telegram_url": "https://t.me/zhukovsd",
    ...
  }
}
```

Коды ошибок:

- 400 - ошибки валидации запроса (например, переданная ссылка не является ссылкой на Telegram профиль)
- 500 - неизвестная ошибка
- 404 - профиль не найден

### Админский эндпоинт для получения списка профилей с ролями

`GET /api/profile/admin/profiles`

GET параметры:
- Пагинация
  - `page_number` - индекс страницы, начиная с `1`
  - `page_size` - размер страницы. Положительное число
- Фильтрация (для упрощения, фильтруем только по доступным в `details` полям)
  - Имя GET параметра - название `details` поля профиля. Пример - `?first_name=Sergey&last_name=Zhukov` будет искать юзера по значениям first и last name  

Ответ в случае успеха: `200 OK`, тело:

```
{
  "total_item_count": 10,
  "total_page_count": 2,
  "page_size": 6,
  "page_number": 1,
  "items": [
    {
      "telegram_user_id": 1,
      "details": {
        ...
      },
      "roles": ["ADMIN", "STUDENT", "MENTOR"]
    }
  ]
}
```

Коды ошибок:

- 400 - ошибки валидации запроса (например, неправильно заданы параметры фильтрации и пагинации)
- 403 - у юзера нет роли `ADMIN`

## Kafka

### Consumer для топика `auth.user.created`

Используется для инициализации профиля пользователя в таблице `Profiles` и заполнения начальных значений для деталей `telegram_url`, `github_profile_url`, `first_name`, `last_name`, `photo_url`.

Payload сообщения - https://github.com/it-mentor-community-platform/meta/blob/main/system-analytics/services/auth-service/index.md#kafka

### Consumer для топика `auth.user.authenticated`

Consumer group - `profile-service-cg`.

Используется для актуализации профиля пользователя в таблице `Profiles`.

- `telegram_url` актуализируется всегда.
- `photo_url` актуализируется всегда: значение из сообщения перезаписывает сохранённое, `null` удаляет деталь (фото убрано или скрыто в Telegram).
- `first_name` / `last_name` перезаписываются, только если пользователь ранее не редактировал имя в профиле и этих значений нет в БД.

Payload сообщения - https://github.com/it-mentor-community-platform/meta/blob/main/system-analytics/services/auth-service/index.md#producer-%D0%B4%D0%BB%D1%8F-%D1%82%D0%BE%D0%BF%D0%B8%D0%BA%D0%B0-authuserauthenticated.

### Consumer для топика `projects.project.created`

Consumer group - `profile-service-cg`.

[Описание формата](https://github.com/it-mentor-community-platform/meta/blob/main/system-analytics/services/project-service/index.md#producer-%D0%B4%D0%BB%D1%8F-%D1%82%D0%BE%D0%BF%D0%B8%D0%BA%D0%B0-projectsprojectcreated) сообщения.

Используется для добавления записи в таблицу `Projects` и для заполнения `github_profile_url` автора (по ссылке на репозиторий), если она ещё не установлена.

### Consumer для топика `projects.project.updated`

Consumer group - `profile-service-cg`.

[Описание формата](https://github.com/it-mentor-community-platform/meta/blob/main/system-analytics/services/project-service/index.md#producer-%D0%B4%D0%BB%D1%8F-%D1%82%D0%BE%D0%BF%D0%B8%D0%BA%D0%B0-projectsprojectupdated) сообщения.

Используется, чтобы после смены ссылки на репозиторий пользователем, значения не отличались в БД project-service и profile-service.

### Consumer для топика `reviews.review.created`

Consumer group - `profile-service-cg`.

Payload сообщения - https://github.com/it-mentor-community-platform/meta/blob/main/system-analytics/services/project-service/index.md#producer-%D0%B4%D0%BB%D1%8F-%D1%82%D0%BE%D0%BF%D0%B8%D0%BA%D0%B0-reviewsreviewcreated.
