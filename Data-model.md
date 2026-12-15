# База данных и связи

[Архитектура](Architecture) · [Сервер приложения](Backend-reference) · [Все миграции Flyway](https://github.com/w1n73rr/tp_ivt_team6_2026/tree/v1.0.0-rc.2/backend/src/main/resources/db/migration)

PostgreSQL 16 хранит данные приложения. Оригиналы учебных файлов находятся в SeaweedFS. Схема сверена по 13 миграциям Flyway от V1 до V14 в `v1.0.0-rc.2` и `360bc75`. Файла V5 в репозитории нет.

## Схема связей

Линии обозначают внешние ключи в PostgreSQL. У одного задания генерации может быть максимум один сохранённый тест. У пользователя может быть много попыток.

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

В схеме показаны все 12 внешних ключей. Четыре таблицы без внешних ключей перечислены отдельно ниже.

## Почему история сохраняется

1. **Материал → тест.** В `generation_jobs` остаются идентификаторы и названия материала и предмета. У `material_id` нет внешнего ключа на `materials`. Удаление исходного файла и материала сохраняет уже созданный тест.
2. **Тест → попытка.** При старте в `attempts` копируются сведения о тесте и вопросы. Поле `quiz_id` хранит идентификатор без внешнего ключа на `quizzes`. После удаления теста завершённая попытка по-прежнему открывается, повтор по удалённому тесту недоступен.
3. **Попытка → история.** У пользователя может быть только одна активная попытка данного теста. После завершения сервер сохраняет `result_json` и время `completed_at`. Следующее прохождение создаёт отдельную запись.

## Таблицы

| Таблица | Назначение и ограничения |
|---|---|
| `users` | Учётная запись. Логин и почта уникальны. Хранит хеш пароля, имя, роль и версию сессий `session_version`. |
| `subjects`, `tags` | Название предмета уникально у владельца, название метки — внутри предмета. |
| `materials` | Владелец, предмет, название, формат, размер и уникальный `file_id`. Файл PDF, DOCX или TXT занимает от 1 байта до 10 МиБ. |
| `material_tags` | Пары материала и метки. При удалении материала его связи с метками удаляются. |
| `generation_jobs` | Владелец, запрос, параметры материала, ключ повторного запроса, статус, этап, версия и код ошибки. |
| `quizzes` | Ровно одно задание на тест, уникальный `job_id`. В `summary_json` хранится описание теста, в `result_json` — его содержимое. |
| `attempts` | Владелец, сведения о тесте, вопросы, ответы, состояние, время и итог. Поля с суффиксом `_json` хранят JSON как текст. |
| `attempt_start_requests` | Связывает пользователя и ключ повторного запроса с попыткой. Защищает от дублирования старта. |

### Таблицы без внешних ключей

| Таблица | Зачем она нужна |
|---|---|
| `revoked_sessions` | Хеш отозванного токена и срок его действия. |
| `material_file_cleanup` | Очередь очистки файлов в SeaweedFS. Запись об удалении переживает удаление материала. |
| `generation_options` | Доступные количества вопросов, уровни сложности, типы вопросов и значения по умолчанию. |
| `generation_settings_snapshots` | Параметры на момент запуска. Приложение связывает их с заданием через `job_id`, поэтому изменение каталога не меняет принятый запрос. |

## Где проверять правила

- [Создание задания и сохранение теста](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.2/backend/src/main/java/tech/genna/TY3/service/generation/GenerationStore.java).
- [Сохранение попытки](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.2/backend/src/main/resources/db/migration/V9__Attempts.sql), [фиксация результата](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.2/backend/src/main/resources/db/migration/V10__Attempt_Completion.sql), [ограничение на одну активную попытку](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.2/backend/src/main/resources/db/migration/V11__Unique_Active_Attempts.sql).
- [Три сценария проверки через интерфейс](User-journeys).
