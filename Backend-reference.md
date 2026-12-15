# Как работает backend

[Архитектура и версии](Architecture) · [Модель данных](Data-model) · [Контракт API](API-contract) · [Swagger стенда](http://84.54.56.192/swagger-ui/index.html)

В релизном кандидате `v1.0.0-rc.2` и коммите `360bc75` серверный код одинаков. Это одно приложение Spring Boot. Контроллеры обрабатывают HTTP-запросы, сервисы применяют правила продукта, репозитории обращаются к PostgreSQL. Отдельный фоновый обработчик внутри приложения выполняет генерацию.

## От входа до результата

| Действие | Что происходит на сервере |
|---|---|
| Войти и открыть профиль | После `POST /api/auth/login` клиент использует JWT. Для `GET /api/users/me` сервер определяет пользователя по токену. Выход отзывает конкретный токен, успешная смена пароля через `PUT /api/users/me/password` отзывает все ранее выданные сессии. |
| Загрузить материал | `POST /api/materials` связывает запись в БД с оригиналом в SeaweedFS. Для PDF и TXT доступно открытие через `GET /api/materials/{materialId}/file`. Для DOCX этот маршрут возвращает 415. Интерфейс скачивает оригинал через `/download` и показывает только текст. |
| Создать тест | `POST /api/quizzes` с заголовком `Idempotency-Key` возвращает 202 и адрес задания. Повтор с тем же ключом и параметрами в пределах 24 часов возвращает то же задание. При изменении параметров с тем же ключом сервер отвечает 409. |
| Получить вопросы | Обработчик извлекает текст, запрашивает модель и проверяет результат. Для множественного выбора допустимы **2 или 3 правильных варианта из 4**. Чередование количества правильных вариантов не задано. После сохранения тест появляется в `GET /api/quizzes`. |
| Пройти тест | `POST /api/quizzes/{quizId}/attempts` начинает или возобновляет попытку. `PUT /api/attempts/{attemptId}/answers/{questionId}` сохраняет ответ. `POST /api/attempts/{attemptId}/complete` фиксирует результат. |
| Вернуться к результату | `GET /api/attempts` показывает завершённые попытки владельца. `GET /api/attempts/{attemptId}/result` читает сохранённый результат даже после удаления теста. До завершения попытки ответ — 409 `RESULT_NOT_READY`. |

## Как обновляется статус генерации

Сервер хранит состояние в PostgreSQL. У задания есть статус `QUEUED`, `RUNNING`, `COMPLETED` или `FAILED`. Поля `stage` и `detailStage` уточняют текущий шаг. Номер `version` позволяет игнорировать устаревшие ответы.

- **Экран генерации** опрашивает `GET /api/generation-jobs/{jobId}` каждые 2 секунды. При успехе интерфейс дополнительно читает сохранённый тест.
- **Фоновая лента и страница состояния** получают `GET /api/generation-jobs` каждые 4 секунды. Быстрые этапы могут пройти между запросами. При возвращении к заданию проверяют конечное состояние и доступность теста либо сообщение об ошибке.
- **WebSocket** `/api/ws/generation` реализован для отдельной подписки на сервере. Текущий интерфейс использует HTTP. Сервер проверяет сессию и владельца, отправляет новые версии состояния и закрывает подписку после успеха или ошибки.
- **Поток ответа модели** обрабатывает сервер. Для Cloud.ru DeepSeek V4 установлен `thinking.type=disabled`. Переход к «Получаем ответ модели» запускает первый фрагмент самого ответа. Промежуточные рассуждения модели для этого не нужны.

[Экран генерации](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.2/frontend/src/app/features/generation/generation.ts#L171) · [Фоновая лента](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.2/frontend/src/app/features/generation/background-generation.ts#L33) · [Обработчик и WebSocket](https://github.com/w1n73rr/tp_ivt_team6_2026/tree/v1.0.0-rc.2/backend/src/main/java/tech/genna/TY3/service/generation) · [Клиент модели](https://github.com/w1n73rr/tp_ivt_team6_2026/tree/v1.0.0-rc.2/backend/src/main/java/tech/genna/TY3/ml)

## Доступ и границы контракта

Spring Security проверяет JWT. При чтении личных данных сервер учитывает владельца. Новые пароли хешируются PBKDF2-HMAC-SHA256. Ранее сохранённые хеши BCrypt поддерживаются при входе.

В [OpenAPI](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.2/backend/backend-api.yaml) описаны **54 операции**, включая заготовки с ответом 501. При сборке OpenAPI Generator 7.20.0 создаёт интерфейсы и модели. Дополнительно в [FileController](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.2/backend/src/main/java/tech/genna/TY3/controller/FileController.java) есть три старые операции вне YAML — `POST /api/files`, `GET /api/files/{fileId}` и `DELETE /api/files/{fileId}`. Для пользовательских сценариев используйте маршруты материалов.

[Код сервера на теге](https://github.com/w1n73rr/tp_ivt_team6_2026/tree/v1.0.0-rc.2/backend/src/main/java/tech/genna/TY3) · [Подробная документация в master](https://github.com/w1n73rr/tp_ivt_team6_2026/tree/master/docs/backend)
