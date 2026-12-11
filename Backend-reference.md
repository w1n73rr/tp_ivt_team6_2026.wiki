# Backend reference

**Срез:** `v1.0.0-rc.1` (`307852ec`), исходный код тега (рабочий каталог не является названием ветки). Подготовлено по исходникам Product Owner; другой Backend-разработчик и потребитель API ещё не визировали. Это справка по реализации, не подтверждение принятия #151 или проверки на ВМ.

## Ответственность и структура

Приложение Spring Boot предоставляет REST API, сохраняет состояние в PostgreSQL, файлы держит во внешнем S3-совместимом хранилище, а генерацию выполняет через ML-клиенты. Контроллеры реализуют generated OpenAPI interfaces; точные схемы запросов и ответов находятся в [API-contract.md](API-contract), здесь контракт не дублируется.

| Пакет/слой | Роль |
|---|---|
| `controller` | HTTP адаптеры, берут пользователя из `CurrentUser`, делегируют сервисам |
| `security`, `service/auth`, `service/jwt`, `service/user` | JWT, вход, регистрация, профиль и хеширование паролей |
| `service/material`, `service/file`, `config/S3StorageConfig` | Проверка материалов, метаданные и хранение файлов |
| `service/generation`, `ml`, `config` | Параметры, фоновая очередь заданий, стадии, worker/watchdog, ML адаптеры |
| `service/quiz` | Чтение, переименование и удаление сохранённых генераций |
| `service/attempt` | Запуск попытки, сохранение ответов, оценивание, завершение и история |
| `repository` | SQL доступ к PostgreSQL; часть репозиториев использует JDBC |
| `backend/src/main/resources/db/migration` | Flyway схема и эволюция БД |

## Сквозной путь

1. **Auth/profile.** `AuthController` и `AuthService` обрабатывают регистрацию, вход и выход. JWT filter валидирует bearer token, security stateless; публичны register/login/google/password-reset routes, OpenAPI docs и health. Другие маршруты требуют аутентификации. Logout отзывает хеш токена; версия сессии пользователя позволяет инвалидировать ранее выданные сессии. Пароли кодируются password encoder (см. `PasswordHashing`), plaintext в таблицу не сохраняется.
2. **Material.** Загрузка файла и CRUD материалов проходят через `FileController`/`MaterialController` и сервисы материала/файла. Файловые ключи строятся с owner UUID и scope; операции чтения/удаления требуют текущего владельца. Удаление файла может ставить запись в `material_file_cleanup` для повторной очистки.
3. **Generation.** `GenerationController` принимает запрос с `Idempotency-Key`; `GenerationStore` ставит задание в очередь и хранит привязанные к нему данные материала/файла/предмета и параметры. Параметры фиксируются snapshot на принятом запуске. Worker извлекает текст документа, вызывает ML-клиент, проверяет и сохраняет результат; состояние задания доступно по HTTP и через WebSocket. Идемпотентный повтор использует исходное задание/snapshot.
4. **Attempt/result.** Сохранённая генерация (quiz) читается как owner-scoped ресурс. Начало попытки сохраняет снимки quiz/questions; ответы записываются отдельно, завершение сохраняет расчётный результат и время завершения.
5. **History/profile.** История попыток и dashboard ограничиваются UUID текущего пользователя. Профиль обслуживается `UserController`/`ProfileService`.

## Основные HTTP маршруты

Все модели, поля, статусы и полные ответы — в [контракте API](API-contract). Список сгруппирован по фактическим API interfaces и контроллерам.

| Сценарий | Маршруты |
|---|---|
| Auth/profile | `/api/auth/register`, `/api/auth/login`, `/api/auth/logout`; профиль и смена пароля — `/api/users/...` |
| Файлы/материалы | `GET /api/materials/{materialId}/file и /download`; CRUD и пакетное удаление `/api/materials...` |
| Генерация | `POST /api/quizzes`, `GET /api/generation-jobs/{jobId}`, `GET /api/generation/parameters и GET /api/quizzes/generation-options`; восстановление списка заданий `GET /api/generation-jobs`; WS `/api/ws/generation` |
| Сохранённые quiz | `/api/quizzes...` — создание генерацией, получение списка/деталей, rename/delete |
| Попытки и результаты | `/api/attempts...` — история; start по quiz; чтение попытки, сохранение ответа, завершение и результат |
| Аналитика | dashboard endpoint из `AnalyticsApi` |

## Доступ, ошибки и ограничения

Проверка владельца встроена в сервисные/репозиторные запросы (например, quiz и attempt выбираются с `user_id`/owner; job lookup проверяет владельца). Для чужого/несуществующего ресурса API не должен раскрывать наличие чужих записей: типично возвращается 404. Ошибки авторизации: 401 `AUTHENTICATION_REQUIRED`/`INVALID_CREDENTIALS`; 403 `ACCESS_DENIED`; валидация 400 `VALIDATION_ERROR`; конфликты 409; превышение размера файла 413 `FILE_TOO_LARGE`; неожиданные ошибки — 500 `INTERNAL_ERROR`. Generation failure возвращает allowlisted error code; внутренний текст зависимости не включается.

Подтверждённые конфигурацией значения ML: максимум output tokens 12000 для OpenRouter и Cloud.ru; Cloud.ru timeout 120 секунд; общий ML timeout 240 секунд. Это пределы конфигурации, не гарантия фактической длительности/ответа модели. Не секретные имена переменных и defaults перечислены в `.env.example`; значения секретов сюда не переносятся.

## Ссылки на реализацию

Ссылки закреплены за `v1.0.0-rc.1`:

- [backend source](https://github.com/w1n73rr/tp_ivt_team6_2026/tree/v1.0.0-rc.1/backend/src/main/java/tech/genna/TY3)
- [database migrations](https://github.com/w1n73rr/tp_ivt_team6_2026/tree/v1.0.0-rc.1/backend/src/main/resources/db/migration)
- [API contract](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.1/backend/backend-api.yaml)
- [example environment configuration](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.1/.env.example)

## Legacy API вне статической схемы

FileController также объявляет `POST /api/files` и `GET/DELETE /api/files/{fileId}`. Эти три маршрута существуют в коде, но не включены в54операции backend-api.yaml. Это конкретный пробел полноты машинного контракта, учтённый в215. Они не используются текущим frontend по поиску ссылок. Не удалять без проверки совместимости. Подробности и фактический smoke — в [контракте](API-contract).
