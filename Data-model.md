# Data model

**Срез:** `v1.0.0-rc.1` (`307852ec`). Описание составлено по Flyway SQL и используемым repository/service; SQL не исполнялся. Это прямой справочник по исходникам, ещё не завизированный другим Backend-разработчиком или потребителем API. Не является подтверждением принятия #151 или проверки на ВМ.

## Таблицы и назначение

| Таблица | Роль и важные поля/связи |
|---|---|
| `users` | Учётная запись: UUID, username/email unique, password hash, role; позднее `session_version`, `display_name` |
| `revoked_sessions` | Хеш отозванного токена и срок действия (`token_hash`, `expires_at`); прямой FK к user нет |
| `subjects` | Предмет принадлежит пользователю; уникально имя в пределах владельца |
| `tags` | Метка предмета; уникально имя в пределах предмета |
| `materials` | Метаданные материала: owner, subject, unique file_id, имя/тип/размер/status/raw_text |
| `material_tags` | Связь материала с тегом (PK пара); удаление материала каскадно удаляет связи |
| `material_file_cleanup` | Отложенная очистка внешнего файла; намеренно без FK, чтобы запись переживала удаление владельца/сущности |
| `generation_options` | Каталог доступных значений и defaults для количества, сложности, типа вопроса |
| `generation_settings_snapshots` | Неизменяемые значения параметров, выбранных для job; `job_id` PK, без FK в этом SQL |
| `generation_jobs` | Запрос/состояние фоновой генерации, owner, idempotency key, данные материала/предмета, статус/stage, claim/lease и ошибки |
| `quizzes` | Сохранённый результат генерации: owner, `job_id` unique FK, `summary_json`, `result_json` |
| `attempts` | Прохождение: owner, quiz UUID без FK, quiz/questions/answers snapshots, status, result snapshot и timestamps |
| `attempt_start_requests` | Идемпотентный ключ старта → attempt; FK owner и attempt, при удалении attempt ключ удаляется каскадно |

Структура `summary_json`, `result_json`, `quiz_json`, `questions_json`, `answers_json` хранится как JSON-текст. Поля вопросов и вариантов не вынесены в отдельные реляционные таблицы в этих миграциях.

## Связи и удаление

```mermaid
erDiagram
  users ||--o{ subjects : owns
  subjects ||--o{ tags : groups
  users ||--o{ materials : owns
  subjects ||--o{ materials : classifies
  materials ||--o{ material_tags : links
  tags ||--o{ material_tags : links
  users ||--o{ generation_jobs : owns
  generation_jobs ||--o| quizzes : produces
  users ||--o{ quizzes : owns
  users ||--o{ attempts : owns
  users ||--o{ attempt_start_requests : keys
  attempts ||--o{ attempt_start_requests : replays
```

Схема показывает FK, где они созданы; `attempts.quiz_id` намеренно без FK. На удаление quiz это важно: удаление строки quiz не удаляет попытки. `attempts` хранит независимые quiz/questions snapshots, а `result_json` записывается при завершении, поэтому история/результат переживают удаление исходного quiz и материала. Материал не является FK в `generation_jobs`: job сохраняет идентификаторы и текстовые сведения для фонового выполнения/аудита; миграция явно отмечает, что quiz snapshot переживает удаление материала. `generation_jobs` ссылается FK на пользователя; `quizzes` — на job и пользователя. Для этих связей в SQL не задано `ON DELETE CASCADE`, поэтому не следует предполагать каскадную очистку.

`subjects.user_id` и `tags.subject_id` имеют каскадное удаление. `material_tags.material_id` каскадируется при удалении материала; `tag_id` не каскадируется. `attempt_start_requests.attempt_id` каскадируется при удалении попытки. Отложенная очистка файла намеренно не зависит FK от живых записей.

## Эволюция схемы — фактические migration files

Нумерация отражает только реально существующие файлы; в последовательности нет `V5`.

| Файл | Изменение |
|---|---|
| [`V1__Initial_Schema.sql`](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.1/backend/src/main/resources/db/migration/V1__Initial_Schema.sql) | `users` |
| [`V2__Create_Subjects_And_Tags.sql`](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.1/backend/src/main/resources/db/migration/V2__Create_Subjects_And_Tags.sql) | `subjects`, `tags`, ownership/уникальность |
| [`V3__Create_Materials.sql`](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.1/backend/src/main/resources/db/migration/V3__Create_Materials.sql) | `materials`, `material_tags`, `material_file_cleanup` |
| [`V4__Generation_Parameters.sql`](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.1/backend/src/main/resources/db/migration/V4__Generation_Parameters.sql) | `generation_options`, `generation_settings_snapshots` |
| [`V6__Generation_Jobs_And_Quizzes.sql`](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.1/backend/src/main/resources/db/migration/V6__Generation_Jobs_And_Quizzes.sql) | `generation_jobs`, `quizzes` |
| [`V7__Generation_Stages.sql`](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.1/backend/src/main/resources/db/migration/V7__Generation_Stages.sql) | job stage/detail/version/ML sequence и индексы очереди/lease |
| [`V8__Quiz_Name_Lookup.sql`](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.1/backend/src/main/resources/db/migration/V8__Quiz_Name_Lookup.sql) | owner-scoped индекс имени quiz из JSON summary |
| [`V9__Attempts.sql`](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.1/backend/src/main/resources/db/migration/V9__Attempts.sql) | `attempts` и индекс owner/history; quiz snapshots независимы от FK |
| [`V10__Attempt_Completion.sql`](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.1/backend/src/main/resources/db/migration/V10__Attempt_Completion.sql) | `result_json`, `completed_at` и проверка согласованности статуса |
| [`V11__Unique_Active_Attempts.sql`](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.1/backend/src/main/resources/db/migration/V11__Unique_Active_Attempts.sql) | Один активный attempt на пользователя/quiz; `attempt_start_requests` и перенос ключей для replay |
| [`V12__User_Session_Version.sql`](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.1/backend/src/main/resources/db/migration/V12__User_Session_Version.sql) | Версия сессии пользователя |
| [`V13__User_Display_Name.sql`](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.1/backend/src/main/resources/db/migration/V13__User_Display_Name.sql) | `display_name` |
| [`V14__Revoked_Sessions.sql`](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.1/backend/src/main/resources/db/migration/V14__Revoked_Sessions.sql) | `revoked_sessions` |

[Полный каталог миграций по tag](https://github.com/w1n73rr/tp_ivt_team6_2026/tree/v1.0.0-rc.1/backend/src/main/resources/db/migration) · [Репозитории backend](https://github.com/w1n73rr/tp_ivt_team6_2026/tree/v1.0.0-rc.1/backend/src/main/java/tech/genna/TY3/repository)
