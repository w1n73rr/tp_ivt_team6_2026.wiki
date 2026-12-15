# База данных

> Архивная страница. Для текущей приёмки откройте [схему базы данных](Data-model).

## Ответственные

Гридяев Егор — Backend Lead

Седойкин Ратмир — Backend

## Назначение

База данных предназначена для хранения учётных записей пользователей, предметов и тегов, метаданных учебных материалов, задач генерации, сгенерированных тестов, попыток прохождения и результатов.

Также БД обеспечивает очередь фоновой генерации, защиту от повторного выполнения запросов и хранение заданий на удаление файлов из S3-совместимого хранилища.

Используется **PostgreSQL 16**. Структура создаётся и обновляется через **Flyway**. Backend обращается к данным через Spring Data JPA / Hibernate и JdbcTemplate.

## Сущности

| Таблица | Назначение |
| --- | --- |
| users | Учётные записи: логин, email, хеш пароля и роль |
| subjects | Личные учебные предметы пользователя |
| tags | Теги, принадлежащие предметам |
| materials | Метаданные загруженных материалов: название, описание, владелец, предмет, формат, размер и идентификатор файла |
| material_tags | Связь материалов и тегов |
| material_file_cleanup | Очередь удаления файлов из хранилища после удаления материала или неудачной загрузки |
| generation_options | Серверный справочник параметров генерации, их доступности и значений по умолчанию |
| generation_settings_snapshots | Снимки выбранных настроек для принятых задач генерации |
| generation_jobs | Очередь задач генерации: параметры, исходные данные, статус, этап, версия состояния и ошибка |
| quizzes | Сохранённые тесты: описание, вопросы, варианты, правильные ответы и объяснения |
| attempts | Попытки прохождения: снимок теста, вопросы, ответы пользователя, статус и результат |
| attempt_start_requests | Связь ключей идемпотентности с попытками для безопасного повторения запросов начала теста |

## Структура

![ty3-database-schema.png](https://raw.githubusercontent.com/wiki/w1n73rr/tp_ivt_team6_2026/assets/9c997983-3bbb-49ea-8125-b0d153e35cfd.png)

### Внешние ключи

| Связь | Тип | Назначение |
| --- | --- | --- |
| subjects.user_id → users.id | M:1 | Предмет принадлежит пользователю |
| tags.subject_id → subjects.id | M:1 | Тег принадлежит предмету |
| materials.user_id → users.id | M:1 | Материал принадлежит пользователю |
| materials.subject_id → subjects.id | M:1 | Материал относится к предмету |
| material_tags.material_id → materials.id | M:1 | Привязка к материалу |
| material_tags.tag_id → tags.id | M:1 | Привязка к тегу |
| generation_jobs.user_id → users.id | M:1 | Задача принадлежит пользователю |
| quizzes.user_id → users.id | M:1 | Тест принадлежит пользователю |
| quizzes.job_id → generation_jobs.id | 0..1:1 | Одна задача может создать один сохранённый тест |
| attempts.user_id → users.id | M:1 | Попытка принадлежит пользователю |
| attempt_start_requests.user_id → users.id | M:1 | Ключ запроса принадлежит пользователю |
| attempt_start_requests.attempt_id → attempts.id | M:1 | Несколько запросов могут ссылаться на одну попытку |

Материалы и теги связаны отношением M:N через material_tags.

### Логические связи без внешнего ключа

| Поля | Назначение |
| --- | --- |
| generation_jobs.material_id, subject_id, file_id | Идентификаторы исходных данных; задача дополнительно сохраняет снимки названий и формата |
| generation_settings_snapshots.job_id | Связь снимка настроек с задачей генерации |
| attempts.quiz_id | Идентификатор исходного теста; попытка сохраняет собственный снимок |
| material_file_cleanup.user_id, file_id | Данные для удаления объекта из хранилища |

Такие записи могут сохраняться после удаления исходного материала или теста. Для очереди очистки внешние ключи намеренно отсутствуют, чтобы удаление исходных записей не уничтожало задания очистки.

## Ограничения

### Первичные ключи и уникальность

Основные сущности используют UUID в качестве первичного ключа.

| Таблица | Ограничение |
| --- | --- |
| users | Уникальные username и email |
| subjects | Уникальная пара (user_id, name) |
| tags | Уникальная пара (subject_id, name) |
| materials | Уникальные file_id и пара (user_id, title) |
| material_tags | Составной PK (material_id, tag_id) |
| material_file_cleanup | PK по file_id |
| generation_options | Составной PK (category, option_value); уникальная пара (category, default_slot) |
| generation_settings_snapshots | PK по job_id |
| generation_jobs | Уникальная пара (user_id, idempotency_key) |
| quizzes | Уникальный job_id |
| attempts | Уникальная пара (user_id, idempotency_key) |
| attempt_start_requests | Составной PK (user_id, idempotency_key) |

Частичный уникальный индекс attempts_one_active_per_quiz разрешает только одну попытку со статусом IN_PROGRESS для пары (user_id, quiz_id).

### Обязательные поля

Помимо первичных ключей, NOT NULL установлен для следующих полей:

| Таблица | Поля |
| --- | --- |
| users | username, email, password, role |
| subjects | user_id, name |
| tags | subject_id, name |
| materials | user_id, subject_id, title, file_id, original_filename, file_type, size_bytes, status, created_at |
| material_tags | material_id, tag_id |
| material_file_cleanup | user_id, available_at |
| generation_options | category, option_value, available, sort_order |
| generation_settings_snapshots | question_count, difficulty, question_type, created_at |
| generation_jobs | user_id, request_json, material_id, file_id, format, material_name, subject_id, subject_name, status, created_at, updated_at, stage, state_version, ml_sequence |
| quizzes | job_id, user_id, summary_json, result_json, created_at |
| attempts | user_id, quiz_id, idempotency_key, quiz_json, questions_json, answers_json, status, started_at |
| attempt_start_requests | user_id, idempotency_key, attempt_id |

### Проверки значений

materials.title не может быть пустым после удаления пробелов по краям.

materials.file_type: PDF, DOCX, TXT.

materials.size_bytes: от 1 до 10 485 760 байт.

generation_settings_snapshots.question_count: 5 или 10.

Сложность в снимке настроек: EASY, MEDIUM, HARD.

Тип вопросов в снимке: SINGLE_CHOICE, MULTIPLE_CHOICE, TRUE_FALSE.

Статус задачи: QUEUED, RUNNING, COMPLETED, FAILED.

Статус попытки: IN_PROGRESS, COMPLETED, ABANDONED.

Для завершённой попытки обязательны result_json и completed_at; для остальных статусов оба поля должны быть NULL.

В generation_options значение default_slot может быть NULL либо 1; значение по умолчанию должно быть доступно.

Уникальность (category, default_slot) ограничивает число defaults одним на категорию. Наличие ровно одного default в каждой категории дополнительно проверяет backend.

### Значения по умолчанию

| Поле | SQL DEFAULT |
| --- | --- |
| materials.status | 'STORED' |
| material_file_cleanup.available_at | CURRENT_TIMESTAMP |
| generation_settings_snapshots.created_at | CURRENT_TIMESTAMP |
| generation_jobs.created_at, updated_at | CURRENT_TIMESTAMP |
| generation_jobs.stage | 'PREPARING' |
| generation_jobs.state_version, ml_sequence | 0 |
| quizzes.created_at | CURRENT_TIMESTAMP |
| attempts.answers_json | '{}' |
| attempts.status | 'IN_PROGRESS' |

Роль USER при регистрации и статус QUEUED при создании задачи устанавливает приложение — SQL DEFAULT для них отсутствует.

Начальные настройки генерации записываются миграцией: **10 вопросов, MEDIUM, SINGLE_CHOICE**.

### Перечисления

Собственные PostgreSQL ENUM-типы в миграциях не создаются. Значения хранятся в VARCHAR, а допустимые наборы задаются Java-перечислениями и, для части столбцов, SQL CHECK.

| Область | Значения |
| --- | --- |
| Роли пользователей в Java | USER, ADMIN |
| Форматы материалов | PDF, DOCX, TXT |
| Сложность | EASY, MEDIUM, HARD |
| Тип вопросов | SINGLE_CHOICE, MULTIPLE_CHOICE, TRUE_FALSE |
| Статусы задач | QUEUED, RUNNING, COMPLETED, FAILED |
| Статусы попыток | IN_PROGRESS, COMPLETED, ABANDONED |

Наличие статуса ABANDONED в схеме не означает, что операция отказа от попытки уже реализована.

## Особенности хранения

Пароль находится в users.password в виде BCrypt-хеша.

Файлы хранятся в S3-совместимом хранилище; PostgreSQL содержит их метаданные.

В quizzes.summary_json хранится описание теста, в result_json — вопросы, варианты, правильные ответы и объяснения.

В attempts отдельно сохраняются снимок описания теста, вопросы, ответы пользователя и итог.

JSON-документы хранятся в столбцах **TEXT**. Отдельные запросы приводят их к jsonb для поиска и изменения полей.

Правильные ответы хранятся приватно и выдаются API результата после завершения попытки.

Сохранение теста и перевод задачи в COMPLETED выполняются одной транзакцией.

Данные попыток сохраняются после удаления исходного теста.

Таблиц courses, material_chunks, prompt_templates, questions, question_options, user_answers, user_topic_mastery и llm_logs сейчас нет. Попытки хранятся в attempts, а вопросы и ответы — внутри JSON-документов.

RAG, векторные эмбеддинги, интервальное повторение и учёт стоимости и токенов каждого LLM-вызова в текущей схеме не реализованы. Промпты находятся в ресурсах backend.

## Миграции

SQL-файлы находятся в:

backend/src/main/resources/db/migration/

| Миграция | Изменения |
| --- | --- |
| V1__Initial_Schema.sql | Пользователи |
| V2__Create_Subjects_And_Tags.sql | Предметы и теги |
| V3__Create_Materials.sql | Материалы, связи с тегами и очередь очистки файлов |
| V4__Generation_Parameters.sql | Справочник генерации и снимки настроек |
| V6__Generation_Jobs_And_Quizzes.sql | Очередь генерации и сохранённые тесты |
| V7__Generation_Stages.sql | Этапы, версии состояния и индекс истёкших задач |
| V8__Quiz_Name_Lookup.sql | Индекс поиска названия теста в пределах пользователя |
| V9__Attempts.sql | Попытки прохождения |
| V10__Attempt_Completion.sql | Результат и время завершения попытки |
| V11__Unique_Active_Attempts.sql | Одна активная попытка на тест и привязка ключей запросов |



При запуске backend Flyway применяет отсутствующие миграции в порядке версий и записывает историю в служебную таблицу flyway_schema_history. Затем Hibernate проверяет соответствие сущностей схеме:

spring.flyway.enabled=true
spring.flyway.locations=classpath:db/migration
spring.jpa.hibernate.ddl-auto=validate

Новые изменения оформляются отдельным файлом V<номер>__<описание>.sql. Уже применённые миграции сохраняются без изменений.

Если перед V11 существуют несколько активных попыток одного теста у одного пользователя, создание уникального индекса остановится: миграция не удаляет и не закрывает такие попытки автоматически.

## Запуск

Команды выполняются из корня репозитория с основным docker-compose.yml.

При первом запуске создайте .env из .env.example и заполните POSTGRES_PASSWORD, JWT_SECRET, S3_ACCESS_KEY, S3_SECRET_KEY.

Для запуска только PostgreSQL:

docker compose up -d --wait exam-ai-db

При стандартных настройках:

| Параметр | Значение |
| --- | --- |
| Host | localhost |
| Port | 5432, изменяется через POSTGRES_PORT |
| Database | study_assistant_db, изменяется через POSTGRES_DB |
| User | postgres, изменяется через POSTGRES_USER |
| Password | POSTGRES_PASSWORD из .env |

Запуск только PostgreSQL создаёт базу, но таблицы приложения появляются после запуска backend и применения Flyway:

docker compose up -d --build --wait exam-ai-backend

Compose также поднимет необходимые зависимости. Для запуска всего приложения:

docker compose up -d --build --wait

Подключение через psql при стандартных имени БД и пользователе:

docker compose exec exam-ai-db psql -U postgres -d study_assistant_db

Внутри psql:

\dt
SELECT installed_rank, version, description, success
FROM flyway_schema_history
ORDER BY installed_rank;

Данные PostgreSQL сохраняются в Docker volume pgdata. Команда docker compose down сохраняет volume; добавление -v удаляет данные.


---

Перенесено из Сфера.Знаний, страница 702. Исходная версия 5.
