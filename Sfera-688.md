# Техническая документация



## С чего начать · код, API и запуск

В репозитории есть локальный запуск и сценарий проверки API. Для ручных прогонов используйте общую ВМ с проверенным SHA. При запуске на уже настроенной машине переиспользуйте Compose проекта tp_ivt_team6_2026. Значения секретов передаются отдельно.

[README проверенной ревизии](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/605c6228e71b8a7b8eaa09bf576afe9be4e42dd9/README.md)

[Backend · OpenAPI проверенной ревизии](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/605c6228e71b8a7b8eaa09bf576afe9be4e42dd9/backend/backend-api.yaml)

[CI проверенной ревизии master](https://github.com/w1n73rr/tp_ivt_team6_2026/actions/runs/45375708933)

[Стенд, сценарий и текущая ревизия для QA](https://github.com/w1n73rr/tp_ivt_team6_2026/wiki/Sfera-1197)

Ратмир прикладывает к карточке Backend-документации прямые ссылки на статьи Backend и БД, путь к миграциям, краткую схему сервисов и проверку README другим участником. Обзорный раздел служит точкой входа.

[Задача обновления Backend и БД](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/151)

## Выпуск и технические доказательства · 30 ноября

На срезе 30 ноября master 605c622. Публичный вход по HTTP через Nginx. Nginx передаёт запросы API и события генерации Backend на 8080. Backend использует PostgreSQL 16 на 5432 и SeaweedFS S3 на 8333. LLM выбирается через конфигурацию Backend. Название модели на стенде подтверждается DevOps по релизному окружению.

[Операции OpenAPI на проверенной ревизии](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/605c6228e71b8a7b8eaa09bf576afe9be4e42dd9/backend/backend-api.yaml)

[README на проверенной ревизии](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/605c6228e71b8a7b8eaa09bf576afe9be4e42dd9/README.md)

[Приёмочная документация и схема](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/168)

[Защитные проверки на релизном SHA](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/169)

[Release notes и единая точка входа](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/170)

Перед приёмкой сверить фактические Swagger, SHA стенда, опубликованные порты, провайдера и результаты запуска другим участником. Схема и ограничения должны относиться к одному тегу.


---

Перенесено из Сфера.Знаний, страница 688. Исходная версия 4.


## Контракт и архитектура · tpivt6_26-168

Актуальная схема и команды: [README dev](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/dev/README.md#архитектура-и-проверка-контракта--tpivt6_26-168). nginx проксирует /backend-api.yaml, /swagger-ui/ и /v3/api-docs в backend. Это устраняет попадание в HTML Angular. Потоки: браузер HTTP/WS → nginx → Spring Boot HTTP 8080 → PostgreSQL JDBC 5432 / SeaweedFS S3 HTTP 8333 / выбранный ML_PROVIDER HTTPS(SSE). OpenRouter и Cloud.ru — альтернативные провайдеры, ключи только серверные. CI smoke сверяет тип содержимого контракта.

Задача: https://github.com/w1n73rr/tp_ivt_team6_2026/issues/168 . Проверка на релизном SHA/теге и повторение README другим участником отложены по указанию пользователя; независимую приёмку и время чужого прогона не выдумываем. Изменения dev не являются подтверждением обновления ВМ.
