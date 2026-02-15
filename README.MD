# ERP AERO — File Storage Service

Простой REST API для работы с файлами. JWT-авторизация, загрузка/скачивание, пагинация. Всё крутится в Docker.

---

## Быстрый старт

Нужен только Docker Desktop (20.10+). Больше ничего.

```bash
git clone <repo>
cd ERP_AERO
docker-compose up --build
```

Первый запуск — минуты 2–5, пока Docker скачает образы. Потом сервер будет на `http://localhost:3000`.

---

## Тестирование

Открываете Postman, импортируете `ERP_AERO_API.json` (`File → Import`).

Переменная `base_url` — `http://localhost:3000`.

После логина берёте `access_token` из ответа и вставляете в одноимённую переменную окружения.

> **Важно про загрузку файлов.** Поле в форме должно называться `file`, тип — `File` (не `Text`). Назовёте `photo` или как-то иначе — получите `Unexpected field`.

---

## Эндпоинты

| Метод | Путь | Что делает |
|---|---|---|
| `POST` | `/api/signup` | регистрация |
| `POST` | `/api/signin` | вход |
| `POST` | `/api/signin/new_token` | обновить access token через refresh |
| `GET` | `/api/info` | id текущего пользователя |
| `POST` | `/api/file/upload` | загрузить файл |
| `GET` | `/api/file/list` | список файлов (с пагинацией) |
| `GET` | `/api/file/info/{id}` | метаданные файла |
| `GET` | `/api/file/download/{id}` | скачать файл |
| `PUT` | `/api/file/update/{id}` | переименовать файл |
| `DELETE` | `/api/file/delete/{id}` | удалить файл |
| `GET` | `/api/logout` | выход (отзывает refresh token) |

---

## Структура

```
ERP_AERO/
├── src/                  # код приложения
├── uploads/              # сюда падают загруженные файлы
├── Dockerfile
├── docker-compose.yml    # три сервиса: app, db, adminer
├── package.json
├── ERP_AERO_API.json     # коллекция Postman
└── README.md
```

Файлы хранятся в `uploads/` на хосте. База MySQL — в volume `mysql_data`, переживает перезапуски контейнеров.