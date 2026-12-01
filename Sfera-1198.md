# Спринт 5

# Спринт 5 · Следующий

Период подтверждает Scrum-мастер.

## Цель

Довести полный MVP от материала и реальной генерации до результата, истории и профиля.

## Объём работ

История [№131](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-131): API, FE и QA по завершённым попыткам и доступу после удаления теста. Профиль [№132](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-132): ник, смена пароля и отзыв прежней сессии. По результатам [№126](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-126) исправляем главную подтверждённую причину сбоев генерации. FE-остаток текущего спринта переносим существующими карточками после ревью.

## Приёмка и итог

План приёмки: все три типа вопросов, повтор с новым ID, история после удаления исходного теста, смена пароля, защита от доступа к чужим данным. Итог заполнить по завершении.

[Все спринты и план до финала](https://github.com/w1n73rr/tp_ivt_team6_2026/wiki/Sfera-601)

## Бэклог к рефайнменту · следующий спринт

Кандидаты заведены до планирования. Они находятся в общем бэклоге. Команда проверяет DoR, оценки и доступность до переноса в спринт.

### Must · История тестов

[История №131](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-131) — в отдельном эпике страницы «История тестов»

[BE: список завершённых попыток](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-143) — блокирующий, перед интеграцией FE нужен согласованный API

[FE: экран и переход к результату](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-144) — высокий, зависит от API и макета

[Testing: повтор, удалённый тест и доступ](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-145) — высокий, ждёт интеграции

### Must · Минимальный профиль

[Эпик «Страница Профиль»](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-137) — ник и смена пароля

[История №132](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-132) — профиль и смена пароля

[BE: API профиля и смены пароля](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-146) — блокирующий, перед реализацией согласовать отзыв сессии

[FE: экран и форма смены пароля](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-147) — высокий, зависит от API и макета

[Testing: смена, отзыв сессии и вход](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-148) — высокий, ждёт интеграции

[ML: замеры генерации](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-126) — после отчёта сформулировать отдельное исправление с критериями

До оценки: принять спецификации и макеты, сверить API, получить оценки команды. Диапазон 28–41 ч по шести карточкам служит ориентиром. Дата refinement ожидает подтверждения SM.

## Структура бэклога и Backend-документация · 19 ноября

[Эпик «Страница История тестов»](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-151) → история «Открыть результат предыдущей попытки» → аналитика, макет, BE, FE и Testing.

[История тестов · пользовательская история](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-131) — завершённые собственные попытки, отдельный повтор и сохранение результатов после удаления теста.

[Эпик «Страница Профиль»](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-137) → история «Посмотреть ник и сменить пароль» → аналитика, макет, BE, FE и Testing.

[Профиль · пользовательская история](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-132) — свой ник, смена пароля с проверкой текущего, отзыв прежнего доступа и повторный вход.

[Актуализация Backend и базы данных](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-152) — задача типа «Задача», высокий приоритет. Обновить действующие технические страницы по принятой ревизии и получить ревью.

Спецификации и макеты истории и профиля выполняются отдельными аналитическими подзадачами. Разработка страниц остаётся в кандидатах следующего спринта. В описаниях задач применены единые заголовки User Story, AC и DoD, списки критериев, ролевые условия приёмки и безопасности. Даты, оценки и назначения уточняются командой.

## Распределение карточек · 20 ноября

История и профиль на реальном API. Незавершённые обязательные работы текущего спринта переносим только по итогам ревью. Спринт подтверждает команда.

[№125 · [Analyst] Обновить базовую структуру приложения и отметить границы текущего MVP](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-125)

[№131 · Открыть результат предыдущей попытки](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-131)

[№132 · Посмотреть ник и сменить пароль](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-132)

[№133 · [Analyst] Описать страницу «История тестов»](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-133)

[№134 · [Analyst] Описать минимальный «Профиль»](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-134)

[№137 · Страница "Профиль"](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-137)

[№141 · [Analyst] Подготовить макет страницы «История тестов»](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-141)

[№142 · [Analyst] Подготовить макет минимального «Профиля»](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-142)

[№143 · [BE] Реализовать API списка завершённых попыток](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-143)

[№144 · [FE] Добавить экран «История тестов» и переход к результату](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-144)

[№145 · [Testing] Проверить историю завершённых попыток](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-145)

[№146 · [BE] Реализовать недостающий API профиля и смены пароля](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-146)

[№147 · [FE] Добавить минимальный экран профиля и форму смены пароля](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-147)

[№148 · [Testing] Проверить профиль, смену пароля и отзыв сессии](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-148)

[№151 · Страница "История тестов"](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-151)

[№152 · [BE] Обновить документацию Backend и базы данных в Сфера.Знаниях](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-152)

[№153 · [BE] Отзывать все прежние сессии после смены пароля](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-153)

## Решение PO перед планированием · 26 ноября

Цель: в конце спринта весь согласованный MVP работает на общем стенде. Сначала остающиеся проверки текущего пути, затем история и профиль. Объём функций фиксируем сейчас. У всех Must на планировании должны появиться владелец, оценка, зависимость и критерий показа.

Must: история своих завершённых попыток с открытием сохранённого результата; профиль со сменой пароля и отзывом сессий; обязательные проверки основного маршрута и доступов. Should: убрать обещания отсутствующих функций и выровнять используемые компоненты главной. Статистика, тренировка, уведомления и перепроектирование UI отложены.

Аналитика и макеты отмечены завершёнными. Перед стартом открыть прямые фреймы и сверить критерии, включая повтор удалённого теста и ошибки пароля. Перед завершением спринта провести пробный прогон регресса и пограничных сценариев.

[История · спецификация](https://github.com/w1n73rr/tp_ivt_team6_2026/wiki/Sfera-1247)

[Профиль · спецификация](https://github.com/w1n73rr/tp_ivt_team6_2026/wiki/Sfera-1232)

[№151 · Страница "История тестов"](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-151)

[№131 · Открыть результат предыдущей попытки](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-131)

[№143 · [BE] Реализовать API списка завершённых попыток](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-143)

[№144 · [FE] Добавить экран «История тестов» и переход к результату](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-144)

[№145 · [Testing] Проверить историю завершённых попыток](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-145)

[№137 · Страница "Профиль"](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-137)

[№132 · Посмотреть ник и сменить пароль](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-132)

[№146 · [BE] Реализовать недостающий API профиля и смены пароля](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-146)

[№147 · [FE] Добавить минимальный экран профиля и форму смены пароля](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-147)

[№148 · [Testing] Проверить профиль, смену пароля и отзыв сессии](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-148)

[№153 · [BE] Отзывать все прежние сессии после смены пароля](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-153)

[[FE] Привести главную и навигацию к границам MVP](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-155)

[[Testing] Проверить пограничные сценарии истории и профиля перед релизом](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-156)

## Пять сквозных сценариев приёмки MVP

[Карточка аналитика](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-161)

1. Войти → загрузить → открыть учебный материал. Материал доступен владельцу и остаётся в списке после обновления.

2. Создать тест на основе материала → найти его в списке → открыть. Реальная генерация сохраняет тест с выбранными параметрами.

3. Начать тест → ответить → обновить страницу → продолжить → завершить. Ответ восстановился в той же попытке. Правильные ответы видны после завершения, итог соответствует ответам.

4. Пройти ещё раз → открыть историю → открыть два результата → удалить исходный тест → снова открыть прежний результат. Повтор создал отдельную попытку. История и сохранённые результаты переживают удаление теста.

5. Открыть профиль → сменить пароль → проверить две прежние сессии → войти с новым паролем. Видно своё имя пользователя, обе прежние сессии отклоняются, новый пароль работает.

## Работы текущего спринта · 30 ноября

Спринт «Хулиганы» — последняя реализация MVP. Сначала история и профиль, затем прозрачный статус генерации, защитные проверки и документация приёмки. Уточнить ёмкость и назначить владельцев новых работ.

[generation](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-165)

[generation-analysis](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-166)

[generation-be](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-167)

[generation-fe](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-168)

[generation-qa](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-169)

[docs](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-170)

[security](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-171)

[notes](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-172)

## Расхождения перед завершением спринта · 30 ноября

[Массовое удаление материалов](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-173)

[Аналитика и макеты восьми экранов](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-174)

[Разбор множественных ответов](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-175)

[Проверка зависимостей и образов](https://ssau.saas.sferaplatform.ru/tasks/task/tpivt6_26-176)

История и профиль остаются Must. При конфликте ёмкости работы списка оцениваются на refinement. Формула балла остаётся предметом решения PO.


---

Перенесено из Сфера.Знаний, страница 1198. Исходная версия 10.
