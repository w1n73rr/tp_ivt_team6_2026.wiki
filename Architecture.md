# Архитектура и стек

> [RC4](Release-notes) содержит повторное создание тестов и начало попытки заново с подтверждением. Установка на ВМ и ручной ретест этой версии ещё не подтверждены.


[Схема базы данных](Data-model) · [Как работает backend](Backend-reference) · [Контракт API](API-contract) · [Запуск](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/master/README.md)

Приложение состоит из четырёх контейнеров. Браузер работает через nginx. Только сервер приложения обращается к базе, хранилищу файлов и внешней модели.

```mermaid
flowchart LR
    U["Браузер студента"] -->|"HTTP 80 на стенде / 3000 локально"| F["nginx + Angular<br/>exam-ai-frontend"]
    F -->|"HTTP REST /api · 8080"| B["Spring Boot<br/>exam-ai-backend"]
    B -->|"JDBC · 5432"| D[("PostgreSQL 16<br/>exam-ai-db")]
    B -->|"S3 HTTP · 8333"| S["SeaweedFS<br/>seaweedfs"]
    B -->|"HTTPS · 443"| L["Внешняя модель<br/>Cloud.ru на стенде"]
```

**На стенде** наружу опубликован порт 80 фронтенда. Через него открываются [приложение](http://84.54.56.192) и [Swagger](http://84.54.56.192/swagger-ui/index.html). **Локально** Compose по умолчанию привязывает порты 3000, 8080, 5432 и 8333 к `127.0.0.1`.

## Что делает каждый компонент

| Компонент | Технологии и назначение |
|---|---|
| Интерфейс | Angular и Angular Material 22.3.2, TypeScript 6.0.3, RxJS 7.8.2. Node.js 24 собирает приложение, nginx отдаёт файлы и перенаправляет запросы. JSZip 3.10.1 нужен для текстового предпросмотра DOCX. |
| Сервер | Java 25, Spring Boot 4.0.10, Spring MVC и Security. Сервер проверяет права пользователя, запускает генерацию в фоне и рассчитывает результаты. Сборка через Gradle 9.1.0. |
| База данных | PostgreSQL хранит профили, описания материалов, задания, тесты и попытки в томе `pgdata`. Flyway обновляет схему, Spring Data JPA и JDBC читают и записывают данные. |
| Файлы | SeaweedFS хранит оригиналы PDF, DOCX и TXT в томе `seaweeddata`. Сервер обращается к ним через S3 API с помощью AWS SDK 2.25.50. |
| Генерация | Сервер извлекает текст, отправляет его и параметры во внешнюю модель и проверяет полученные вопросы до сохранения. Для PDF используется PDFBox 3.0.8, для DOCX — чтение ZIP и XML, для TXT — UTF-8. |

В последней подтверждённой конфигурации стенда выбран Cloud.ru с моделью `deepseek-ai/DeepSeek-V4.1-Flash-1017`. В локальном шаблоне выбран OpenRouter. Провайдера задаёт `ML_PROVIDER`. Автоматического переключения между ними нет. [Ограничения](Known-limitations).

RC4 добавляет операции повторного создания и начала попытки заново в тех же четырёх контейнерах. Порты, зависимости и схема БД не менялись. [Описание backend](Backend-reference).

## Как сверить версии

В [v1.0.0-rc.2](https://github.com/w1n73rr/tp_ivt_team6_2026/tree/v1.0.0-rc.2) и [360bc75](https://github.com/w1n73rr/tp_ivt_team6_2026/tree/360bc75b49d63004d5330d2a7b3c280b83f3a4a7) совпадают исходники приложения, миграции и настройки контейнеров. Образы для новой сборки основаны на PostgreSQL **16.16** и SeaweedFS **4.56**. При установке RC2 обновили только интерфейс и сервер приложения. В выводе Docker на ВМ остались образы `postgres:16-alpine` и `chrislusf/seaweedfs:4.48`. Точную версию запущенной БД по плавающему тегу определить нельзя.

[Compose](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.2/docker-compose.yml) · [Настройки ВМ](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.2/deploy/compose/server.yml) · [Образы БД и хранилища](https://github.com/w1n73rr/tp_ivt_team6_2026/tree/v1.0.0-rc.2/deploy/runtime) · [nginx](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.2/frontend/nginx.conf) · [Зависимости интерфейса](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.2/frontend/package-lock.json) · [Зависимости сервера](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.2/backend/build.gradle.kts)
