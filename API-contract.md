# Контракт API

> [RC4](Release-notes) содержит повторное создание тестов и начало попытки заново с подтверждением. Установка на ВМ и ручной ретест этой версии ещё не подтверждены.



[Swagger стенда](http://84.54.56.192/swagger-ui/index.html) · [Схема со стенда](http://84.54.56.192/backend-api.yaml) · [Копия YAML](https://raw.githubusercontent.com/wiki/w1n73rr/tp_ivt_team6_2026/assets/backend-api.yaml) · [Исходник RC4](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.4/backend/backend-api.yaml)

15 декабря сравнили схемы со стенда, из тега RC2 и из Wiki. После разбора YAML все три совпали. В RC3 было 54 операции на 43 путях. Для RC4 указатель и YAML обновлены по исходникам: 55 операций на 44 путях. Схема RC4 с работающей ВМ после выкладки ещё не сверена. Совпадение схем не устанавливает версию приложения и не подтверждает выполнение каждой операции.

Для защищённых запросов нужен Bearer JWT. Владельца определяет сервер. Тела и модели ответов приведены в YAML. Часть расширений возвращает 501. Ориентируйтесь на [критерии трёх сценариев](Acceptance-scenarios) и [ограничения](Known-limitations).

В описании YAML упомянут WebSocket. Текущий интерфейс получает статусы через HTTP. [Как обновляется статус](Backend-reference).

| Метод и путь | Назначение | Доступ по схеме | Параметры / тело | Ответы |
|---|---|---|---|---|
| `POST /api/auth/register` | Зарегистрироваться | публичный | application/json: RegisterRequest | 200, 400, 409, default |
| `POST /api/auth/login` | Войти по логину или email и паролю | публичный | application/json: LoginRequest | 200, 400, 401, default |
| `POST /api/auth/google` | Обменять Google ID token на JWT приложения | публичный | application/json: GoogleLoginRequest | 200, 401, 409, 501, default |
| `POST /api/auth/password-reset` | Запросить письмо для восстановления пароля | публичный | application/json: PasswordResetRequest | 202, 400, 429, 501, default |
| `POST /api/auth/password-reset/confirm` | Установить новый пароль по одноразовому токену | публичный | application/json: PasswordResetConfirmRequest | 204, 400, 501, default |
| `POST /api/auth/logout` | Завершить текущую сессию | Bearer JWT | — | 204, 401, default |
| `GET /api/users/me` | Получить профиль текущего пользователя | Bearer JWT | — | 200, 401, default |
| `PATCH /api/users/me` | Изменить профиль | Bearer JWT | application/json: UpdateProfileRequest | 200, 400, 409, 501, default |
| `PUT /api/users/me/password` | Изменить пароль с проверкой текущего пароля | Bearer JWT | application/json: ChangePasswordRequest | 204, 400, 401, default |
| `GET /api/users/me/avatar` | Получить свой аватар | Bearer JWT | — | 200, 404, 501, default |
| `PUT /api/users/me/avatar` | Загрузить или заменить аватар PNG/JPEG до 5 MiB | Bearer JWT | multipart/form-data: см. схему | 204, 413, 415, 501, default |
| `DELETE /api/users/me/avatar` | Удалить свой аватар | Bearer JWT | — | 204, 501, default |
| `GET /api/users/me/preferences` | Получить настройки обучения и объяснений | Bearer JWT | — | 200, 501, default |
| `PUT /api/users/me/preferences` | Заменить настройки обучения и объяснений | Bearer JWT | application/json: LearningPreferences | 200, 400, 501, default |
| `GET /api/subjects` | Получить личный каталог предметов | Bearer JWT | — | 200, default |
| `POST /api/subjects` | Создать предмет | Bearer JWT | application/json: CreateSubjectRequest | 201, 400, 409, default |
| `DELETE /api/subjects/{subjectId}` | Удалить неиспользуемый предмет | Bearer JWT | #/components/parameters/SubjectId (ref) | 204, 404, 409, 501, default |
| `GET /api/tags` | Получить теги предметов текущего пользователя | Bearer JWT | — | 200, default |
| `POST /api/subjects/{subjectId}/tags` | Создать тег предмета | Bearer JWT | #/components/parameters/SubjectId (ref); application/json: CreateTagRequest | 201, 400, 404, 409, default |
| `DELETE /api/tags/{tagId}` | Удалить неиспользуемый тег | Bearer JWT | tagId (path) | 204, 404, 409, 501, default |
| `GET /api/materials/allowed-formats` | Получить разрешённые расширения файлов | Bearer JWT | — | 200, default |
| `GET /api/materials` | Получить метаданные всех своих материалов | Bearer JWT | — | 200, 401, default |
| `POST /api/materials` | Создать материал из документа и метаданных | Bearer JWT | multipart/form-data: см. схему | 201, 400, 409, 413, 415, 401, default |
| `GET /api/materials/{materialId}` | Получить сведения о материале без содержимого файла | Bearer JWT | #/components/parameters/MaterialId (ref) | 200, 404, 401, default |
| `PATCH /api/materials/{materialId}` | Изменить название и предмет материала | Bearer JWT | #/components/parameters/MaterialId (ref); application/json: UpdateMaterialRequest | 200, 400, 404, 409, 401, default |
| `DELETE /api/materials/{materialId}` | Удалить один материал | Bearer JWT | #/components/parameters/MaterialId (ref) | 204, 404, 409, 401, default |
| `POST /api/materials/bulk-delete` | Удалить несколько материалов атомарно | Bearer JWT | application/json: BulkDeleteMaterialsRequest | 200, 400, 404, 409, default |
| `GET /api/materials/{materialId}/file` | Открыть оригинал PDF или TXT в браузере | Bearer JWT | #/components/parameters/MaterialId (ref) | 200, 404, 415, 501, default |
| `GET /api/materials/{materialId}/download` | Скачать оригинал PDF, DOCX или TXT | Bearer JWT | #/components/parameters/MaterialId (ref) | 200, 404, 501, default |
| `GET /api/materials/{materialId}/processing` | Получить состояние анализа материала | Bearer JWT | #/components/parameters/MaterialId (ref) | 200, 404, 501, default |
| `POST /api/materials/{materialId}/processing/retry` | Повторить неудавшуюся обработку сохранённого материала | Bearer JWT | #/components/parameters/MaterialId (ref); #/components/parameters/IdempotencyKey (ref) | 202, 404, 409, 501, default |
| `GET /api/materials/{materialId}/topics` | Получить выделенные темы материала | Bearer JWT | #/components/parameters/MaterialId (ref) | 200, 404, 409, 501, default |
| `GET /api/quizzes` | Получить свои сформированные тесты | Bearer JWT | — | 200, 401, 503, default |
| `POST /api/quizzes` | Поставить генерацию теста по одному материалу в очередь | Bearer JWT | #/components/parameters/IdempotencyKey (ref); application/json: GenerateQuizRequest | 202, 400, 401, 404, 409, 429, 501, 503, default |
| `GET /api/generation/parameters` | Получить справочник настроек генерации TY5 | Bearer JWT | — | 200, 401, 503, default |
| `GET /api/quizzes/generation-options` | Серверный справочник параметров TY5 | Bearer JWT | — | 200, default |
| `GET /api/generation-jobs` | Восстановление собственных задач после обновления и повторного входа | Bearer JWT | — | 200, 401 |
| `GET /api/generation-jobs/{jobId}` | Получить состояние генерации теста или тренировки | Bearer JWT | jobId (path) | 200, 404, 501, default |
| `GET /api/quizzes/{quizId}` | Получить собственный сохранённый тест без ключа ответов | Bearer JWT | #/components/parameters/QuizId (ref) | 200, 401, 404, 503, default |
| `PATCH /api/quizzes/{quizId}` | Изменить только название собственного теста | Bearer JWT | #/components/parameters/QuizId (ref); application/json: RenameQuizRequest | 200, 400, 401, 404, 409, 503, default |
| `DELETE /api/quizzes/{quizId}` | Удалить собственный тест со всеми вопросами и вариантами | Bearer JWT | #/components/parameters/QuizId (ref) | 204, 401, 404, 503, default |
| `POST /api/quizzes/{quizId}/attempts` | Начать, продолжить или повторить прохождение своего теста | Bearer JWT | #/components/parameters/QuizId (ref); #/components/parameters/AttemptStartIdempotencyKey (ref) | 200, 201, 400, 401, 409, 404, default |
| `GET /api/attempts` | Получить завершённые попытки текущего пользователя | Bearer JWT | #/components/parameters/Page (ref); #/components/parameters/Size (ref) | 200, 400, 401, 503, default |
| `GET /api/attempts/{attemptId}` | Получить попытку для продолжения после перезагрузки страницы | Bearer JWT | #/components/parameters/AttemptId (ref) | 200, 404, default |
| `POST /api/attempts/{attemptId}/restart` | Начать активный тест заново после подтверждения | Bearer JWT, только владелец | UUID attemptId; UUID Idempotency-Key; без тела | 201 новая пустая попытка; 200 повтор; 400, 401, 404, 409, default |
| `PUT /api/attempts/{attemptId}/answers/{questionId}` | Сохранить или изменить ответ либо пропуск вопроса | Bearer JWT | #/components/parameters/AttemptId (ref); #/components/parameters/QuestionId (ref); application/json: SaveAnswerRequest | 200, 400, 404, 409, default |
| `POST /api/attempts/{attemptId}/complete` | Завершить попытку и вычислить результат | Bearer JWT | #/components/parameters/AttemptId (ref) | 200, 404, 409, default |
| `POST /api/attempts/{attemptId}/abandon` | Отказаться от незавершённой попытки | Bearer JWT | #/components/parameters/AttemptId (ref) | 204, 404, 409, 501, default |
| `GET /api/attempts/{attemptId}/result` | Получить сохранённый итог завершённой попытки | Bearer JWT | #/components/parameters/AttemptId (ref) | 200, 404, 409, default |
| `POST /api/attempts/{attemptId}/questions/{questionId}/hint` | Получить подсказку без раскрытия правильного ответа | Bearer JWT | #/components/parameters/AttemptId (ref); #/components/parameters/QuestionId (ref) | 200, 404, 409, 429, 502, 504, 501, default |
| `POST /api/attempts/{attemptId}/questions/{questionId}/explanation` | Объяснить ответ проще после завершения попытки | Bearer JWT | #/components/parameters/AttemptId (ref); #/components/parameters/QuestionId (ref) | 200, 404, 409, 429, 502, 504, 501, default |
| `GET /api/training/recommendations` | Получить рекомендации по слабым темам | Bearer JWT | — | 200, 501, default |
| `POST /api/training/generations` | Сгенерировать тренировку по слабым темам одного материала | Bearer JWT | #/components/parameters/IdempotencyKey (ref); application/json: GenerateQuizRequest | 202, 400, 404, 409, 429, 501, default |
| `GET /api/dashboard` | Получить реальные счётчики и активность текущего пользователя | Bearer JWT | timezone (query) | 200, default |
| `GET /api/progress` | Получить прогресс обучения | Bearer JWT | from (query); to (query); subjectId (query) | 200, 400, 404, 501, default |

## Файловые операции вне схемы

В [FileController](https://github.com/w1n73rr/tp_ivt_team6_2026/blob/v1.0.0-rc.2/backend/src/main/java/tech/genna/TY3/controller/FileController.java) есть ещё три операции для работы с отдельными файлами. У каждой требуется вход. Они не заменяют загрузку учебных материалов через `/api/materials`.

| Метод | Вход | Успех | Ошибки |
|---|---|---|---|
| `POST /api/files` | Непустое поле `file` в multipart/form-data | 201. В ответе fileId, objectKey, filename, contentType и размер в байтах | 400 при некорректном вводе, 401 без входа, 503 при ошибке хранилища |
| `GET /api/files/{fileId}` | UUID файла | 200. Файл передаётся как вложение | 401 без входа, 404 при отсутствии файла у владельца, 503 при ошибке хранилища |
| `DELETE /api/files/{fileId}` | UUID файла | 204. Повторный запрос допустим | 401 без входа, 503 при ошибке хранилища |

Ключ хранения включает идентификатор владельца. Ответ 204 на удаление действует только в его пространстве. Некоторые ошибки хранилища возвращают поле `error` вместо пары `code` и `message`. [Результаты 10 локальных проверок от 11 декабря](https://raw.githubusercontent.com/wiki/w1n73rr/tp_ivt_team6_2026/assets/legacy-file-security-2026-12-11.json) относятся к прежнему прогону.
