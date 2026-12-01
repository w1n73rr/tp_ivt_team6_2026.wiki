# Backend

# Backend

## Ответственные

Гридяев Егор — Backend Lead

Седойкин Ратмир — Backend



## Назначение

Backend отвечает за серверную часть приложения: HTTP API, авторизацию, бизнес-логику, взаимодействие с PostgreSQL, файловым хранилищем и внешними языковыми моделями.

Основные функции:

регистрация и вход пользователей;

ведение личных предметов и тегов;

загрузка, просмотр, скачивание, редактирование и удаление учебных материалов;

асинхронная генерация тестов по материалам;

передача состояния генерации через HTTP и WebSocket;

хранение, просмотр, переименование и удаление тестов;

прохождение тестов, сохранение ответов и расчёт результатов;

проверка принадлежности данных текущему пользователю.

ML-модуль находится внутри backend в Java-пакете ml и выполняется в том же Spring Boot приложении.

## Технологии

| Компонент | Технология |
| --- | --- |
| Язык | Java 25 |
| Framework | Spring Boot 4.0.6 |
| Сборка | Gradle Wrapper 9.1.0, Kotlin DSL |
| HTTP API | Spring Web MVC |
| Безопасность | Spring Security, JWT, BCrypt |
| База данных | PostgreSQL; в основном Docker Compose — PostgreSQL 16 |
| Работа с БД | Spring Data JPA / Hibernate, а также JdbcTemplate |
| Миграции | Flyway |
| Контракт API | OpenAPI 3.0.3 |
| Генерация интерфейсов и DTO | OpenAPI Generator 7.20.0 |
| Документация API | springdoc-openapi 3.0.3, Swagger UI |
| WebSocket | Spring WebSocket |
| Файловое хранилище | S3-совместимое хранилище, AWS SDK for Java |
| Хранилище в основном Docker Compose | SeaweedFS |
| Извлечение текста PDF | Apache PDFBox 3.0.8 |
| Генерация тестов | Cloud.ru или OpenRouter |
| Проверка входных данных | Jakarta Bean Validation |
| Тестирование | JUnit 5, Spring Boot Test, Spring Security Test, REST Assured |
| Контейнеризация | Docker, Docker Compose |

Версия Hibernate управляется зависимостями Spring Boot и отдельно в build.gradle.kts не закреплена.

## Структура

backend/
├── build.gradle.kts
├── settings.gradle
├── backend-api.yaml                 # Контракт HTTP API
├── Dockerfile
├── gradlew
├── gradlew.bat
├── scripts/                         # Проверки и служебные скрипты
└── src/
    ├── main/
    │   ├── java/tech/genna/TY3/
    │   │   ├── Ty3Application.java   # Точка входа
    │   │   ├── config/              # S3, фоновые задачи, WebSocket
    │   │   ├── controller/          # HTTP-контроллеры и обработчик ошибок
    │   │   ├── service/
    │   │   │   ├── auth/
    │   │   │   ├── user/
    │   │   │   ├── jwt/
    │   │   │   ├── subject/
    │   │   │   ├── tag/
    │   │   │   ├── material/
    │   │   │   ├── file/
    │   │   │   ├── generation/
    │   │   │   ├── quiz/
    │   │   │   └── attempt/
    │   │   ├── repository/          # JPA-репозитории и SQL через JdbcTemplate
    │   │   ├── entity/              # User, Subject, Tag, Material
    │   │   ├── dto/file/            # DTO общего файлового API
    │   │   ├── model/
    │   │   │   └── exception/       # Прикладные исключения
    │   │   ├── security/            # SecurityConfig, CurrentUser
    │   │   │   └── filter/          # JwtAuthFilter
    │   │   └── ml/                  # Клиенты моделей, генератор, проверки
    │   └── resources/
    │       ├── application.properties
    │       ├── db/migration/        # SQL-миграции Flyway
    │       └── ml/                  # Промпты и JSON-схема результата
    └── test/
        ├── java/                    # Модульные и интеграционные тесты
        └── resources/
            └── application-test.properties

Интерфейсы API и большинство DTO генерируются из backend-api.yaml в:

build/generated/openapi/src/main/java/tech/genna/TY3/
├── api/
└── api/model/

Сгенерированные файлы вручную не редактируются. Задача compileJava автоматически запускает проверку контракта и генерацию.

## API

Префикс прикладного HTTP API — /api. Идентификаторы ресурсов преимущественно имеют тип UUID.

В таблице «JWT» означает заголовок:

Authorization: Bearer <token>

### Реализованные методы

| Метод | Endpoint | Назначение | Авторизация |
| --- | --- | --- | --- |
| POST | /api/auth/register | Регистрация, выдача JWT | Нет |
| POST | /api/auth/login | Вход по логину или email, выдача JWT | Нет |
| GET | /api/subjects | Список личных предметов | JWT |
| POST | /api/subjects | Создание предмета | JWT |
| GET | /api/tags | Список личных тегов | JWT |
| POST | /api/subjects/{subjectId}/tags | Создание тега в предмете | JWT |
| GET | /api/materials/allowed-formats | Допустимые форматы материалов | JWT |
| GET | /api/materials | Список личных материалов | JWT |
| POST | /api/materials | Загрузка файла и метаданных материала | JWT |
| GET | /api/materials/{materialId} | Сведения о материале | JWT |
| PATCH | /api/materials/{materialId} | Изменение названия и предмета | JWT |
| DELETE | /api/materials/{materialId} | Удаление материала | JWT |
| GET | /api/materials/{materialId}/file | Просмотр PDF/TXT | JWT |
| GET | /api/materials/{materialId}/download | Скачивание оригинала | JWT |
| GET | /api/generation/parameters | Полный справочник параметров генерации | JWT |
| GET | /api/quizzes/generation-options | Доступные значения и настройки по умолчанию | JWT |
| POST | /api/quizzes | Постановка генерации теста в очередь | JWT |
| GET | /api/generation-jobs/{jobId} | Состояние задачи генерации | JWT |
| GET | /api/quizzes | Список сохранённых тестов | JWT |
| GET | /api/quizzes/{quizId} | Тест, вопросы и варианты ответа | JWT |
| PATCH | /api/quizzes/{quizId} | Переименование теста | JWT |
| DELETE | /api/quizzes/{quizId} | Удаление теста | JWT |
| POST | /api/quizzes/{quizId}/attempts | Начало или продолжение попытки | JWT |
| GET | /api/attempts/{attemptId} | Попытка и сохранённые ответы | JWT |
| PUT | /api/attempts/{attemptId}/answers/{questionId} | Сохранение или изменение ответа | JWT |
| POST | /api/attempts/{attemptId}/complete | Завершение попытки и расчёт результата | JWT |
| GET | /api/attempts/{attemptId}/result | Итог и правильные варианты | JWT |
| POST | /api/files | Загрузка отдельного файла без создания материала | JWT |
| GET | /api/files/{fileId} | Скачивание отдельного файла | JWT |
| DELETE | /api/files/{fileId} | Удаление отдельного файла | JWT |

Общие маршруты /api/files объявлены непосредственно в контроллере, отдельно от OpenAPI-контракта.

Дополнительные точки доступа:

| Протокол / метод | Endpoint | Назначение | Авторизация |
| --- | --- | --- | --- |
| WebSocket | /api/ws/generation | Подписка на изменения задачи | JWT в первом сообщении |
| GET | /actuator/health | Проверка состояния приложения | Нет |
| GET | /swagger-ui.html | Swagger UI | Нет |
| GET | /backend-api.yaml | Исходный контракт API | Нет |
| GET | /v3/api-docs | OpenAPI-описание от springdoc | Нет |

Для создания генерации и начала попытки требуется заголовок Idempotency-Key со значением UUID.

### Методы, объявленные в контракте, но пока не реализованные

Наличие метода в Swagger не означает наличие бизнес-логики. Следующие операции используют сгенерированные заготовки с ответом 501 Not Implemented:

| Область | Методы |
| --- | --- |
| Дополнительная авторизация | POST /api/auth/google, /api/auth/password-reset, /api/auth/password-reset/confirm, /api/auth/logout |
| Профиль | GET/PATCH /api/users/me, PUT /api/users/me/password |
| Аватар | GET/PUT/DELETE /api/users/me/avatar |
| Настройки | GET/PUT /api/users/me/preferences |
| Удаление справочников | DELETE /api/subjects/{subjectId}, DELETE /api/tags/{tagId} |
| Массовое удаление материалов | POST /api/materials/bulk-delete |
| Обработка материала | GET /api/materials/{materialId}/processing, POST /api/materials/{materialId}/processing/retry, GET /api/materials/{materialId}/topics |
| История и отказ от попытки | GET /api/attempts, POST /api/attempts/{attemptId}/abandon |
| Подсказки и объяснения | POST /api/attempts/{attemptId}/questions/{questionId}/hint, /explanation |
| Персональные тренировки | GET /api/training/recommendations, POST /api/training/generations |
| Аналитика | GET /api/dashboard, GET /api/progress |

Google-вход и оба этапа восстановления пароля разрешены без JWT. Остальные перечисленные заготовки защищены авторизацией.

## Авторизация

Авторизация построена на JWT в режиме Bearer Token со stateless-сессией.

**Регистрация.** Пользователь передаёт username, email и password на /api/auth/register. Backend проверяет уникальность логина и email, хеширует пароль через BCryptPasswordEncoder, сохраняет пользователя с ролью USER и возвращает {"token":"..."}.

**Вход.** Пользователь передаёт username и password на /api/auth/login. Поле username принимает логин либо email. Учётные данные проверяются через AuthenticationManager, DaoAuthenticationProvider и CustomUserDetailsService. При успехе возвращается JWT.

**Содержимое токена.** JWT содержит sub — имя пользователя, iat — время выдачи и exp — время истечения. Подпись создаётся через JJWT симметричным HMAC-ключом из jwt.secret. Конкретный алгоритм выбирается библиотекой по ключу: HS256 явно в коде не закреплён.

**Срок действия.** jwt.expiration задаётся через JWT_EXPIRATION в миллисекундах. В .env.example и основном Compose указано 86400000, то есть 24 часа. В application.properties собственного значения по умолчанию нет.

**Проверка запросов.** JwtAuthFilter извлекает JWT из Authorization: Bearer <token>, проверяет подпись, срок действия и соответствие пользователю. Пользователь загружается из БД. При успехе аутентификация помещается в SecurityContext.

**Роли и владение.** Модель поддерживает USER и ADMIN, которые преобразуются в ROLE_USER и ROLE_ADMIN. Сейчас SecurityConfig требует аутентификацию для защищённых маршрутов; правил .hasRole("ADMIN") нет. Принадлежность материалов, тестов, задач и попыток проверяется отдельно в прикладном коде. Чужие ресурсы обычно возвращают 404.

**Stateless.** Используется SessionCreationPolicy.STATELESS; серверные HTTP-сессии для авторизации не создаются. CSRF отключён. Разрешённые CORS origins задаются через APP_CORS_ALLOWED_ORIGINS, по умолчанию — http://localhost:3000.

Механизма refresh-токенов и серверного отзыва JWT сейчас нет. Endpoint выхода остаётся заготовкой.

## Работа с базой данных

СУБД — PostgreSQL. Доступ к данным реализован двумя способами:

Spring Data JPA / Hibernate — пользователи, предметы, теги и материалы;

JdbcTemplate — справочник генерации, задачи, сохранённые тесты, попытки и служебные операции.

Схемой управляет Flyway. При запуске Hibernate выполняет проверку соответствия схеме:

spring.jpa.hibernate.ddl-auto=validate

### Основные таблицы

| Таблица | Назначение и основные данные |
| --- | --- |
| users | UUID, уникальные username и email, BCrypt-хеш пароля, роль |
| subjects | Предметы пользователя; название уникально в пределах владельца |
| tags | Теги предмета; название уникально в пределах предмета |
| materials | Владелец, предмет, название, описание, fileId, исходное имя, формат, размер, статус, дата |
| material_tags | Связь материалов и тегов |
| material_file_cleanup | Сохраняемая в БД очередь удаления файлов из S3 |
| generation_options | Параметры генерации, доступность значений и defaults |
| generation_settings_snapshots | Снимок настроек принятой задачи |
| generation_jobs | Очередь генерации, владелец, снимки исходных данных, статус, этап, версия, ошибка и срок выполнения |
| quizzes | Сохранённые тесты: публичное описание и приватный результат с вопросами и ключами ответов |
| attempts | Снимок теста, вопросы, ответы, статус, время начала и сохранённый итог |
| attempt_start_requests | Привязка ключей идемпотентности к попыткам |

JSON-данные тестов и попыток хранятся в текстовых столбцах. Отдельных таблиц вопросов и вариантов ответа в текущей схеме нет.

Попытки сохраняют независимые снимки тестов: удаление исходного теста или материала не уничтожает уже сохранённые данные попытки. Для одного пользователя и теста допускается только одна активная попытка IN_PROGRESS; это ограничение закреплено уникальным частичным индексом.

### Подключение

При обычном запуске настройки берутся из окружения:

spring.datasource.url=${DB_URL}
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}

Также поддерживается загрузка .env из текущей рабочей директории. Основной Docker Compose передаёт подключение через SPRING_DATASOURCE_URL, SPRING_DATASOURCE_USERNAME и SPRING_DATASOURCE_PASSWORD.

## Работа с материалами и файлами

Учебные материалы поддерживают PDF, DOCX и TXT. Максимальный размер файла — 10 MiB.

Загрузка выполняется через POST /api/materials с multipart/form-data:

file — файл;

metadata — JSON с обязательными name, subjectName и необязательными description, tagIds, newTagNames.

Предмет и новые теги создаются либо переиспользуются в процессе сохранения материала. Название материала уникально в пределах пользователя с учётом регистра. После загрузки материал получает статус STORED; вызов модели автоматически не начинается.

При редактировании изменяются название и предмет. Перенос в другой предмет отсоединяет прежние теги.

Байты файлов находятся в S3-совместимом хранилище, метаданные — в PostgreSQL. Основной Compose использует SeaweedFS; backend подключается через S3 API. Файлы выдаются через защищённые маршруты backend. PDF и TXT доступны для просмотра, DOCX — для скачивания.

Удаление материала сначала фиксируется в БД вместе с заданием очистки, после чего удаляется объект в хранилище. Если S3 недоступно, очистка повторяется фоновым обработчиком. Материал с активной задачей генерации удалить нельзя.

## Генерация тестов

Генерация выполняется асинхронно по одному сохранённому материалу пользователя.

Клиент получает доступные настройки.

Отправляет POST /api/quizzes с JWT, Idempotency-Key и параметрами.

Backend проверяет владельца и настройки, сохраняет задачу со статусом QUEUED.

Клиент получает 202 Accepted, задачу и заголовок Location.

Фоновый worker получает файл из S3, извлекает текст и вызывает ML-модуль.

Результат проверяется, тест и статус COMPLETED сохраняются одной транзакцией.

Поддерживаемые настройки:

| Параметр | Значения |
| --- | --- |
| Количество вопросов | 5, 10 |
| Сложность | EASY, MEDIUM, HARD |
| Тип вопросов | SINGLE_CHOICE, MULTIPLE_CHOICE, TRUE_FALSE |
| Язык | ru |

За один запуск выбирается один тип вопросов. Начальные defaults в БД: 10, MEDIUM, SINGLE_CHOICE. Доступность и defaults берутся из серверного справочника.

Статусы задачи: QUEUED, RUNNING, COMPLETED, FAILED. Дополнительные поля stage, detailStage и version описывают ход выполнения. Ошибка фоновой задачи возвращается в её теле; чтение задачи со статусом FAILED остаётся успешным HTTP-запросом с кодом 200.

Очередь хранится в PostgreSQL, задания выбираются с FOR UPDATE SKIP LOCKED. По умолчанию работают два потока генерации. Повтор запроса с тем же ключом и параметрами в течение 24 часов возвращает исходную задачу; изменение параметров с тем же ключом приводит к 409.

Для извлечения текста действуют дополнительные ограничения: PDF до 10 страниц, текст до 30 000 Unicode code points. OCR не реализован; скан без текстового слоя не подходит для генерации.

ML-провайдер выбирается через ML_PROVIDER: openrouter или cloudru. Ключи и модель задаются на сервере. Полученный тест проходит формальные проверки и проверку содержания моделью; это не гарантирует безошибочность каждого вопроса.

### WebSocket

Подключение выполняется к /api/ws/generation. В течение 10 секунд клиент передаёт:

{
  "type": "SUBSCRIBE",
  "token": "<JWT без Bearer>",
  "jobId": "<UUID задачи>"
}

Backend проверяет JWT и владельца задачи, затем отправляет актуальный снимок и обновления с новой version. По умолчанию состояние подписок проверяется в БД каждые две секунды. При недоступности WebSocket клиент может опрашивать HTTP endpoint задачи.

## Прохождение тестов

Начало попытки требует Idempotency-Key. Если уже существует активная попытка этого теста, backend возвращает её для продолжения. Новая попытка получает независимый снимок вопросов.

Ответы сохраняются отдельно для каждого вопроса. Проверяются принадлежность вариантов вопросу и допустимое количество выбранных вариантов. До завершения попытки правильные ответы не раскрываются.

При завершении результат рассчитывается на сервере без обращения к LLM:

полное совпадение выбранных и правильных вариантов — один балл;

неполное или ошибочное совпадение — ноль;

отсутствие выбора — пропущенный вопрос;

процент равен доле правильных ответов от общего числа вопросов.

Итог и время завершения сохраняются в БД. Повторное завершение возвращает сохранённый результат. После завершения ответы менять нельзя. Endpoint результата выдаёт выбранные и правильные варианты, а также итог по каждому вопросу.

## Ошибки и форматы ответов

Списки материалов, предметов, тегов и тестов возвращаются в оболочке:

{"items":[]}

Основной формат ошибки:

{
  "code": "VALIDATION_ERROR",
  "message": "Проверьте поля запроса",
  "fieldErrors": [
    {"field": "name", "message": "..."}
  ]
}

В отдельных обработчиках файлового API используется формат {"error":"..."}.

Основные HTTP-коды: 400 — некорректный запрос, 401 — требуется вход, 403 — недостаточно прав, 404 — ресурс отсутствует или недоступен, 409 — конфликт, 413 — превышен размер файла, 415 — неподдерживаемый формат, 501 — заготовка метода, 503 — недоступность хранилища или БД в соответствующих операциях.

## Запуск и проверка

Из корня репозитория после заполнения .env по .env.example:

docker compose up -d --build --wait

Локальный backend доступен на http://localhost:8080, Swagger UI — на http://localhost:8080/swagger-ui.html.

Для запуска из директории backend с JDK 25 и настроенным окружением:

.\gradlew.bat bootRun

Проверка контракта и сборка:

.\gradlew.bat openApiValidate
.\gradlew.bat bootJar

Интеграционные Spring-тесты используют отдельную PostgreSQL через TEST_DATABASE_URL, TEST_DATABASE_USERNAME, TEST_DATABASE_PASSWORD. Реальные обращения к модели включаются отдельно; обычные проверки могут использовать управляемые подмены провайдера.Назначение

Backend отвечает за серверную часть приложения: HTTP API, авторизацию, бизнес-логику, взаимодействие с PostgreSQL, файловым хранилищем и внешними языковыми моделями.

Основные функции:

регистрация и вход пользователей;

ведение личных предметов и тегов;

загрузка, просмотр, скачивание, редактирование и удаление учебных материалов;

асинхронная генерация тестов по материалам;

передача состояния генерации через HTTP и WebSocket;

хранение, просмотр, переименование и удаление тестов;

прохождение тестов, сохранение ответов и расчёт результатов;

проверка принадлежности данных текущему пользователю.

ML-модуль находится внутри backend в Java-пакете ml и выполняется в том же Spring Boot приложении.

## Технологии

| Компонент | Технология |
| --- | --- |
| Язык | Java 25 |
| Framework | Spring Boot 4.0.6 |
| Сборка | Gradle Wrapper 9.1.0, Kotlin DSL |
| HTTP API | Spring Web MVC |
| Безопасность | Spring Security, JWT, BCrypt |
| База данных | PostgreSQL; в основном Docker Compose — PostgreSQL 16 |
| Работа с БД | Spring Data JPA / Hibernate, а также JdbcTemplate |
| Миграции | Flyway |
| Контракт API | OpenAPI 3.0.3 |
| Генерация интерфейсов и DTO | OpenAPI Generator 7.20.0 |
| Документация API | springdoc-openapi 3.0.3, Swagger UI |
| WebSocket | Spring WebSocket |
| Файловое хранилище | S3-совместимое хранилище, AWS SDK for Java |
| Хранилище в основном Docker Compose | SeaweedFS |
| Извлечение текста PDF | Apache PDFBox 3.0.8 |
| Генерация тестов | Cloud.ru или OpenRouter |
| Проверка входных данных | Jakarta Bean Validation |
| Тестирование | JUnit 5, Spring Boot Test, Spring Security Test, REST Assured |
| Контейнеризация | Docker, Docker Compose |

Версия Hibernate управляется зависимостями Spring Boot и отдельно в build.gradle.kts не закреплена.

## Структура

backend/
├── build.gradle.kts
├── settings.gradle
├── backend-api.yaml                 # Контракт HTTP API
├── Dockerfile
├── gradlew
├── gradlew.bat
├── scripts/                         # Проверки и служебные скрипты
└── src/
    ├── main/
    │   ├── java/tech/genna/TY3/
    │   │   ├── Ty3Application.java   # Точка входа
    │   │   ├── config/              # S3, фоновые задачи, WebSocket
    │   │   ├── controller/          # HTTP-контроллеры и обработчик ошибок
    │   │   ├── service/
    │   │   │   ├── auth/
    │   │   │   ├── user/
    │   │   │   ├── jwt/
    │   │   │   ├── subject/
    │   │   │   ├── tag/
    │   │   │   ├── material/
    │   │   │   ├── file/
    │   │   │   ├── generation/
    │   │   │   ├── quiz/
    │   │   │   └── attempt/
    │   │   ├── repository/          # JPA-репозитории и SQL через JdbcTemplate
    │   │   ├── entity/              # User, Subject, Tag, Material
    │   │   ├── dto/file/            # DTO общего файлового API
    │   │   ├── model/
    │   │   │   └── exception/       # Прикладные исключения
    │   │   ├── security/            # SecurityConfig, CurrentUser
    │   │   │   └── filter/          # JwtAuthFilter
    │   │   └── ml/                  # Клиенты моделей, генератор, проверки
    │   └── resources/
    │       ├── application.properties
    │       ├── db/migration/        # SQL-миграции Flyway
    │       └── ml/                  # Промпты и JSON-схема результата
    └── test/
        ├── java/                    # Модульные и интеграционные тесты
        └── resources/
            └── application-test.properties

Интерфейсы API и большинство DTO генерируются из backend-api.yaml в:

build/generated/openapi/src/main/java/tech/genna/TY3/
├── api/
└── api/model/

Сгенерированные файлы вручную не редактируются. Задача compileJava автоматически запускает проверку контракта и генерацию.

## API

Префикс прикладного HTTP API — /api. Идентификаторы ресурсов преимущественно имеют тип UUID.

В таблице «JWT» означает заголовок:

Authorization: Bearer <token>

### Реализованные методы

| Метод | Endpoint | Назначение | Авторизация |
| --- | --- | --- | --- |
| POST | /api/auth/register | Регистрация, выдача JWT | Нет |
| POST | /api/auth/login | Вход по логину или email, выдача JWT | Нет |
| GET | /api/subjects | Список личных предметов | JWT |
| POST | /api/subjects | Создание предмета | JWT |
| GET | /api/tags | Список личных тегов | JWT |
| POST | /api/subjects/{subjectId}/tags | Создание тега в предмете | JWT |
| GET | /api/materials/allowed-formats | Допустимые форматы материалов | JWT |
| GET | /api/materials | Список личных материалов | JWT |
| POST | /api/materials | Загрузка файла и метаданных материала | JWT |
| GET | /api/materials/{materialId} | Сведения о материале | JWT |
| PATCH | /api/materials/{materialId} | Изменение названия и предмета | JWT |
| DELETE | /api/materials/{materialId} | Удаление материала | JWT |
| GET | /api/materials/{materialId}/file | Просмотр PDF/TXT | JWT |
| GET | /api/materials/{materialId}/download | Скачивание оригинала | JWT |
| GET | /api/generation/parameters | Полный справочник параметров генерации | JWT |
| GET | /api/quizzes/generation-options | Доступные значения и настройки по умолчанию | JWT |
| POST | /api/quizzes | Постановка генерации теста в очередь | JWT |
| GET | /api/generation-jobs/{jobId} | Состояние задачи генерации | JWT |
| GET | /api/quizzes | Список сохранённых тестов | JWT |
| GET | /api/quizzes/{quizId} | Тест, вопросы и варианты ответа | JWT |
| PATCH | /api/quizzes/{quizId} | Переименование теста | JWT |
| DELETE | /api/quizzes/{quizId} | Удаление теста | JWT |
| POST | /api/quizzes/{quizId}/attempts | Начало или продолжение попытки | JWT |
| GET | /api/attempts/{attemptId} | Попытка и сохранённые ответы | JWT |
| PUT | /api/attempts/{attemptId}/answers/{questionId} | Сохранение или изменение ответа | JWT |
| POST | /api/attempts/{attemptId}/complete | Завершение попытки и расчёт результата | JWT |
| GET | /api/attempts/{attemptId}/result | Итог и правильные варианты | JWT |
| POST | /api/files | Загрузка отдельного файла без создания материала | JWT |
| GET | /api/files/{fileId} | Скачивание отдельного файла | JWT |
| DELETE | /api/files/{fileId} | Удаление отдельного файла | JWT |

Общие маршруты /api/files объявлены непосредственно в контроллере, отдельно от OpenAPI-контракта.

Дополнительные точки доступа:

| Протокол / метод | Endpoint | Назначение | Авторизация |
| --- | --- | --- | --- |
| WebSocket | /api/ws/generation | Подписка на изменения задачи | JWT в первом сообщении |
| GET | /actuator/health | Проверка состояния приложения | Нет |
| GET | /swagger-ui.html | Swagger UI | Нет |
| GET | /backend-api.yaml | Исходный контракт API | Нет |
| GET | /v3/api-docs | OpenAPI-описание от springdoc | Нет |

Для создания генерации и начала попытки требуется заголовок Idempotency-Key со значением UUID.

### Методы, объявленные в контракте, но пока не реализованные

Наличие метода в Swagger не означает наличие бизнес-логики. Следующие операции используют сгенерированные заготовки с ответом 501 Not Implemented:

| Область | Методы |
| --- | --- |
| Дополнительная авторизация | POST /api/auth/google, /api/auth/password-reset, /api/auth/password-reset/confirm, /api/auth/logout |
| Профиль | GET/PATCH /api/users/me, PUT /api/users/me/password |
| Аватар | GET/PUT/DELETE /api/users/me/avatar |
| Настройки | GET/PUT /api/users/me/preferences |
| Удаление справочников | DELETE /api/subjects/{subjectId}, DELETE /api/tags/{tagId} |
| Массовое удаление материалов | POST /api/materials/bulk-delete |
| Обработка материала | GET /api/materials/{materialId}/processing, POST /api/materials/{materialId}/processing/retry, GET /api/materials/{materialId}/topics |
| История и отказ от попытки | GET /api/attempts, POST /api/attempts/{attemptId}/abandon |
| Подсказки и объяснения | POST /api/attempts/{attemptId}/questions/{questionId}/hint, /explanation |
| Персональные тренировки | GET /api/training/recommendations, POST /api/training/generations |
| Аналитика | GET /api/dashboard, GET /api/progress |

Google-вход и оба этапа восстановления пароля разрешены без JWT. Остальные перечисленные заготовки защищены авторизацией.

## Авторизация

Авторизация построена на JWT в режиме Bearer Token со stateless-сессией.

**Регистрация.** Пользователь передаёт username, email и password на /api/auth/register. Backend проверяет уникальность логина и email, хеширует пароль через BCryptPasswordEncoder, сохраняет пользователя с ролью USER и возвращает {"token":"..."}.

**Вход.** Пользователь передаёт username и password на /api/auth/login. Поле username принимает логин либо email. Учётные данные проверяются через AuthenticationManager, DaoAuthenticationProvider и CustomUserDetailsService. При успехе возвращается JWT.

**Содержимое токена.** JWT содержит sub — имя пользователя, iat — время выдачи и exp — время истечения. Подпись создаётся через JJWT симметричным HMAC-ключом из jwt.secret. Конкретный алгоритм выбирается библиотекой по ключу: HS256 явно в коде не закреплён.

**Срок действия.** jwt.expiration задаётся через JWT_EXPIRATION в миллисекундах. В .env.example и основном Compose указано 86400000, то есть 24 часа. В application.properties собственного значения по умолчанию нет.

**Проверка запросов.** JwtAuthFilter извлекает JWT из Authorization: Bearer <token>, проверяет подпись, срок действия и соответствие пользователю. Пользователь загружается из БД. При успехе аутентификация помещается в SecurityContext.

**Роли и владение.** Модель поддерживает USER и ADMIN, которые преобразуются в ROLE_USER и ROLE_ADMIN. Сейчас SecurityConfig требует аутентификацию для защищённых маршрутов; правил .hasRole("ADMIN") нет. Принадлежность материалов, тестов, задач и попыток проверяется отдельно в прикладном коде. Чужие ресурсы обычно возвращают 404.

**Stateless.** Используется SessionCreationPolicy.STATELESS; серверные HTTP-сессии для авторизации не создаются. CSRF отключён. Разрешённые CORS origins задаются через APP_CORS_ALLOWED_ORIGINS, по умолчанию — http://localhost:3000.

Механизма refresh-токенов и серверного отзыва JWT сейчас нет. Endpoint выхода остаётся заготовкой.

## Работа с базой данных

СУБД — PostgreSQL. Доступ к данным реализован двумя способами:

Spring Data JPA / Hibernate — пользователи, предметы, теги и материалы;

JdbcTemplate — справочник генерации, задачи, сохранённые тесты, попытки и служебные операции.

Схемой управляет Flyway. При запуске Hibernate выполняет проверку соответствия схеме:

spring.jpa.hibernate.ddl-auto=validate

### Основные таблицы

| Таблица | Назначение и основные данные |
| --- | --- |
| users | UUID, уникальные username и email, BCrypt-хеш пароля, роль |
| subjects | Предметы пользователя; название уникально в пределах владельца |
| tags | Теги предмета; название уникально в пределах предмета |
| materials | Владелец, предмет, название, описание, fileId, исходное имя, формат, размер, статус, дата |
| material_tags | Связь материалов и тегов |
| material_file_cleanup | Сохраняемая в БД очередь удаления файлов из S3 |
| generation_options | Параметры генерации, доступность значений и defaults |
| generation_settings_snapshots | Снимок настроек принятой задачи |
| generation_jobs | Очередь генерации, владелец, снимки исходных данных, статус, этап, версия, ошибка и срок выполнения |
| quizzes | Сохранённые тесты: публичное описание и приватный результат с вопросами и ключами ответов |
| attempts | Снимок теста, вопросы, ответы, статус, время начала и сохранённый итог |
| attempt_start_requests | Привязка ключей идемпотентности к попыткам |

JSON-данные тестов и попыток хранятся в текстовых столбцах. Отдельных таблиц вопросов и вариантов ответа в текущей схеме нет.

Попытки сохраняют независимые снимки тестов: удаление исходного теста или материала не уничтожает уже сохранённые данные попытки. Для одного пользователя и теста допускается только одна активная попытка IN_PROGRESS; это ограничение закреплено уникальным частичным индексом.

### Подключение

При обычном запуске настройки берутся из окружения:

spring.datasource.url=${DB_URL}
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}

Также поддерживается загрузка .env из текущей рабочей директории. Основной Docker Compose передаёт подключение через SPRING_DATASOURCE_URL, SPRING_DATASOURCE_USERNAME и SPRING_DATASOURCE_PASSWORD.

## Работа с материалами и файлами

Учебные материалы поддерживают PDF, DOCX и TXT. Максимальный размер файла — 10 MiB.

Загрузка выполняется через POST /api/materials с multipart/form-data:

file — файл;

metadata — JSON с обязательными name, subjectName и необязательными description, tagIds, newTagNames.

Предмет и новые теги создаются либо переиспользуются в процессе сохранения материала. Название материала уникально в пределах пользователя с учётом регистра. После загрузки материал получает статус STORED; вызов модели автоматически не начинается.

При редактировании изменяются название и предмет. Перенос в другой предмет отсоединяет прежние теги.

Байты файлов находятся в S3-совместимом хранилище, метаданные — в PostgreSQL. Основной Compose использует SeaweedFS; backend подключается через S3 API. Файлы выдаются через защищённые маршруты backend. PDF и TXT доступны для просмотра, DOCX — для скачивания.

Удаление материала сначала фиксируется в БД вместе с заданием очистки, после чего удаляется объект в хранилище. Если S3 недоступно, очистка повторяется фоновым обработчиком. Материал с активной задачей генерации удалить нельзя.

## Генерация тестов

Генерация выполняется асинхронно по одному сохранённому материалу пользователя.

Клиент получает доступные настройки.

Отправляет POST /api/quizzes с JWT, Idempotency-Key и параметрами.

Backend проверяет владельца и настройки, сохраняет задачу со статусом QUEUED.

Клиент получает 202 Accepted, задачу и заголовок Location.

Фоновый worker получает файл из S3, извлекает текст и вызывает ML-модуль.

Результат проверяется, тест и статус COMPLETED сохраняются одной транзакцией.

Поддерживаемые настройки:

| Параметр | Значения |
| --- | --- |
| Количество вопросов | 5, 10 |
| Сложность | EASY, MEDIUM, HARD |
| Тип вопросов | SINGLE_CHOICE, MULTIPLE_CHOICE, TRUE_FALSE |
| Язык | ru |

За один запуск выбирается один тип вопросов. Начальные defaults в БД: 10, MEDIUM, SINGLE_CHOICE. Доступность и defaults берутся из серверного справочника.

Статусы задачи: QUEUED, RUNNING, COMPLETED, FAILED. Дополнительные поля stage, detailStage и version описывают ход выполнения. Ошибка фоновой задачи возвращается в её теле; чтение задачи со статусом FAILED остаётся успешным HTTP-запросом с кодом 200.

Очередь хранится в PostgreSQL, задания выбираются с FOR UPDATE SKIP LOCKED. По умолчанию работают два потока генерации. Повтор запроса с тем же ключом и параметрами в течение 24 часов возвращает исходную задачу; изменение параметров с тем же ключом приводит к 409.

Для извлечения текста действуют дополнительные ограничения: PDF до 10 страниц, текст до 30 000 Unicode code points. OCR не реализован; скан без текстового слоя не подходит для генерации.

ML-провайдер выбирается через ML_PROVIDER: openrouter или cloudru. Ключи и модель задаются на сервере. Полученный тест проходит формальные проверки и проверку содержания моделью; это не гарантирует безошибочность каждого вопроса.

### WebSocket

Подключение выполняется к /api/ws/generation. В течение 10 секунд клиент передаёт:

{
  "type": "SUBSCRIBE",
  "token": "<JWT без Bearer>",
  "jobId": "<UUID задачи>"
}

Backend проверяет JWT и владельца задачи, затем отправляет актуальный снимок и обновления с новой version. По умолчанию состояние подписок проверяется в БД каждые две секунды. При недоступности WebSocket клиент может опрашивать HTTP endpoint задачи.

## Прохождение тестов

Начало попытки требует Idempotency-Key. Если уже существует активная попытка этого теста, backend возвращает её для продолжения. Новая попытка получает независимый снимок вопросов.

Ответы сохраняются отдельно для каждого вопроса. Проверяются принадлежность вариантов вопросу и допустимое количество выбранных вариантов. До завершения попытки правильные ответы не раскрываются.

При завершении результат рассчитывается на сервере без обращения к LLM:

полное совпадение выбранных и правильных вариантов — один балл;

неполное или ошибочное совпадение — ноль;

отсутствие выбора — пропущенный вопрос;

процент равен доле правильных ответов от общего числа вопросов.

Итог и время завершения сохраняются в БД. Повторное завершение возвращает сохранённый результат. После завершения ответы менять нельзя. Endpoint результата выдаёт выбранные и правильные варианты, а также итог по каждому вопросу.

## Ошибки и форматы ответов

Списки материалов, предметов, тегов и тестов возвращаются в оболочке:

{"items":[]}

Основной формат ошибки:

{
  "code": "VALIDATION_ERROR",
  "message": "Проверьте поля запроса",
  "fieldErrors": [
    {"field": "name", "message": "..."}
  ]
}

В отдельных обработчиках файлового API используется формат {"error":"..."}.

Основные HTTP-коды: 400 — некорректный запрос, 401 — требуется вход, 403 — недостаточно прав, 404 — ресурс отсутствует или недоступен, 409 — конфликт, 413 — превышен размер файла, 415 — неподдерживаемый формат, 501 — заготовка метода, 503 — недоступность хранилища или БД в соответствующих операциях.

## Запуск и проверка

Из корня репозитория после заполнения .env по .env.example:

docker compose up -d --build --wait

Для запуска из директории backend с JDK 25 и настроенным окружением:

.\gradlew.bat bootRun

Проверка контракта и сборка:

.\gradlew.bat openApiValidate
.\gradlew.bat bootJar

Интеграционные Spring-тесты используют отдельную PostgreSQL через TEST_DATABASE_URL, TEST_DATABASE_USERNAME, TEST_DATABASE_PASSWORD. Реальные обращения к модели включаются отдельно; обычные проверки могут использовать управляемые подмены провайдера.

## Полезные ссылки

Репозиторий: [https://ssau.saas.sferaplatform.ru/sourcecode/projects/tp_ivt_team6_2026/repos/tp_ivt_team6_2026/code/browse/branch/master?view=dir](https://ssau.saas.sferaplatform.ru/sourcecode/projects/tp_ivt_team6_2026/repos/tp_ivt_team6_2026/code/browse/branch/master?view=dir)

Документация API: [ссылка] 


---

Перенесено из Сфера.Знаний, страница 700. Исходная версия 9.
