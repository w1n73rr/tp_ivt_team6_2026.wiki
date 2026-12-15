> Прямые справочники RC1: [Backend](Backend-reference), [БД и миграции](Data-model). Документы подготовлены PO по исходникам, peer review151 ещё не завершено.

> Архивная страница. Для текущей приёмки откройте [архитектуру](Architecture).

> Актуальный вход для приёмки от 10 декабря: [Architecture](Architecture). Ниже сохранены исходные подробности и исторические решения.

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


## Аудит выпуска · tpivt6_26-174

CI закрепляет Trivy 0.77.0 и SHA-256 официального дистрибутива; проверяет FE lockfile с devDependencies, BE JAR и четыре runtime-образа одной ревизии. Отчёт security-report-<SHA> хранится 30 дней, ссылка публикуется в [приёмке #169](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/169). summary.json содержит SHA, хеш JAR, ID/digests образов и triage-строки: компонент, пакет/версия, исправление, присутствие в поставке, ответственный и решение. HIGH/CRITICAL блокируют публикацию, ошибки инструмента — отдельный tool_error. Неизвестная поставка не считается отсутствующей. Master публикует сохранённые проверенные образы, без повторной сборки.

Автоматического принятия рисков нет: согласованные исключения требуют причины, владельца, срока и подтверждённого решения PO. Gradle build plugins и локальная среда разработки не покрываются runtime-аудитом. Реальные находки, исправления и исключения нельзя объявлять завершёнными до сканирования/triage. Общий прогон отложен пользователем до завершения реализации всех BE-issues; этот текст фиксирует реализацию pipeline, а не go-релиз. [Задача #174](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/174). [Поддержка Java-артефактов в Trivy](https://trivy.dev/docs/latest/guide/coverage/language/java/).

Исправление после автоматического CI: готовый JAR проверяется через `trivy rootfs`, lockfile — через `fs --include-dev-deps`, образы — через `image` без неподдерживаемого флага. Исходный CI выявил NO_INVENTORY/SCANNER_FAILED; эти исходы не были объявлены чистым сканированием. Для сбоев сохраняются безопасные коды завершения и сигналы. Основание: https://trivy.dev/docs/latest/coverage/language/ и исходный CLI Trivy 0.77.0. Ручная приёмка и triage находок остаются отдельным этапом.

После полного отчёта 0707453 (gate blocked, 192 записей HIGH/CRITICAL, 96 уникальных ID, ошибок инструмента нет) обновлены зависимости: Spring Boot 4.0.10 с BOM, FE lockfile; неиспользуемый QueryDSL удалён. Первый повтор b24852f подтвердил отсутствие HIGH/CRITICAL для FE lockfile, BE JAR и BE image; 60 записей оставались в OS-пакетах и gosu контейнеров. PostgreSQL 16.16/SeaweedFS 4.56 теперь собираются из deploy/runtime с apk upgrade; PostgreSQL получает официальный gosu 1.20 с закреплёнными checksum amd64/arm64. nginx тоже обновляет Alpine. CI проверяет и публикует все четыре точных образа, registry.yml берёт database/storage по тому же SHA. Gate не ослаблен, исключений нет. Локально пройдены 186 FE-тестов и production build, AuthServiceTest/GeneratedApiContractTest/LogoutTokenTest и bootJar; полный локальный BE-набор не прошёл из-за отсутствующих TEST_DATABASE_*, в CI BE-набор проходит с отдельной БД. Compose config проверен без запуска контейнеров. Окончательный отчёт по SHA и независимая приёмка фиксируются в #169. PR: https://github.com/w1n73rr/tp_ivt_team6_2026/pull/190 .

Повтор 0efd97b подтвердил: все цели без HIGH/CRITICAL, кроме PostgreSQL gosu (26 записей stdlib Go 1.24.6). Официальный бинарник gosu 1.20 также собран Go 1.24.6 (release notes upstream); вместо него Dockerfile собирает gosu из официального коммита 29b939aa5bd4dc588af765b8248f6e39150d2565 с Go 1.27.4. Go sumdb проверяет модули. Предыдущее решение скачать готовый gosu заменено; поведение PostgreSQL/данные не меняются. Отчёт нового SHA ожидается; исключений из аудита нет.

## Подтверждение исправления pipeline

PR https://github.com/w1n73rr/tp_ivt_team6_2026/pull/190 слит в dev, SHA 864c8c9e1f4d92eba08e07cf9e3132c3745a7661. Зелёный CI: https://github.com/w1n73rr/tp_ivt_team6_2026/actions/runs/47777914685 . Пройдены поиск секретов, тесты/сборки BE и FE, реальный Compose smoke и Trivy по шести целям. Итог аудита clear, HIGH/CRITICAL=0, ошибок инструмента=0, исключений нет. Отчёт security-report-864c8c9e1f4d92eba08e07cf9e3132c3745a7661 доступен в артефактах CI и по ссылке из #169. Публикация штатно пропущена для dev; она выполняется только для master. Локальный релизный стенд не запускался. Независимый человеческий аппрув и приёмка релизного стенда остаются отдельными проверками.
