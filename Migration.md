# Работа на GitHub

Код и PR ведём в [репозитории](https://github.com/w1n73rr/tp_ivt_team6_2026), задачи в [Issues](https://github.com/w1n73rr/tp_ivt_team6_2026/issues), состояние работы на [доске](https://github.com/users/w1n73rr/projects/1), документацию в этой Wiki.


## Рабочие ключи с 3 декабря

Номер GitHub Issue определяет рабочий ключ. Например, [Issue #174](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/174) имеет ключ `tpivt6_26-174`. Заголовки содержат только роль и название. В Project добавлено поле «Рабочий ключ». Таблица ниже хранит исходные номера Сферы для поиска старых артефактов.

## Как работать с задачей

1. Открыть Issue и проверить User Story, AC, DoD, приоритет, зависимости и источники.
2. Взять задачу и обновить Status на доске. Блокер описать комментарием со следующим шагом.
3. Рабочий ключ любой задачи формируется по номеру GitHub Issue: для #174 это `tpivt6_26-174`. В заголовке оставляем название с ролью. Для новой работы используем `feature/tpivt6_26-174-dependency-scan` или `fix/tpivt6_26-174-dependency-scan`, коммит `feat(tpivt6_26-174): описание`. Старые ключи сохраняются в архиве, существующих ветках и PR.
4. В PR дать ссылку на GitHub Issue и шаги проверки. В Issue приложить PR, зелёный CI нужного SHA, проверку QA и применимые страницы Wiki.
5. Получить независимое ревью и проверить результат в принятой ветке. Обновить документацию и закрыть задачу по DoD.

## Как перенесена история

Описания, US, AC, DoD, приоритеты, исходные статусы и обсуждения сохранены. Обсуждение из Сферы находится в разделе карточки с исходными датами и идентификаторами авторов. Время создания GitHub Issue соответствует импорту. Исходные даты сохранены отдельно. Эпики, истории и подзадачи связаны через GitHub sub-issues и отмечены метками типа. Старые PR Сфера.Кода остаются ссылками на исторические доказательства.

В Status используются Todo, In Progress и Done. Исходный статус и ключ хранятся в отдельных полях. Закрытое состояние перенесено по исходному снимку. Приёмку функций подтверждают действующие артефакты и QA.

Известен GitHub-логин аналитика Клима Зубкова — [Zubk0v](https://github.com/Zubk0v). Для остальных участников сопоставление исполнителей проверяется по списку команды. Исходные назначения сохранены в выгрузке и метаданных.

## Соответствие ключей

| Ключ Сферы | GitHub Issue | Задача |
| --- | --- | --- |
| tpivt6_26-1 | [#10](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/10) | [SM] Создание в Сфере.Знания страницы про дейли с расписание звонов и структурой Meeting Notes |
| tpivt6_26-2 | [#9](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/9) | [Analyst] Определить функциональные требования к системе + базовую структуру приложения |
| tpivt6_26-3 | [#11](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/11) | [Analyst] Организация wiki в Сфере.Знания |
| tpivt6_26-4 | [#12](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/12) | [BE] Организовать структуру репозитория |
| tpivt6_26-5 | [#13](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/13) | [BE] Описать и создать схему DB |
| tpivt6_26-6 | [#14](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/14) | [BE] Создать базовое BE приложение |
| tpivt6_26-7 | [#15](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/15) | [BE] Добавить Docker конфиг для BE и DB |
| tpivt6_26-8 | [#16](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/16) | [BE] Создать API для регистрации и авторизации пользователей |
| tpivt6_26-9 | [#17](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/17) | [FE] Создать базовое FE приложение |
| tpivt6_26-10 | [#18](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/18) | [FE] Добавить Docker конфиг для FE |
| tpivt6_26-11 | [#19](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/19) | [FE] Создать страницу регистрации и авторизации пользователей |
| tpivt6_26-12 | [#20](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/20) | [FE] Создать главную страницу приложения |
| tpivt6_26-13 | [#21](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/21) | [FE] Создать меню и роутинг приложения |
| tpivt6_26-14 | [#22](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/22) | [PO] Описать User Story для ВСЕХ созданных задач + AC + DoD |
| tpivt6_26-15 | [#23](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/23) | [Testing] Определить какие виды тестирования будут в приложении |
| tpivt6_26-16 | [#24](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/24) | [Testing] Создание в репозитории пространства для автотестов |
| tpivt6_26-17 | [#25](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/25) | [Testing] Описание Test Case для регистрации пользователя |
| tpivt6_26-18 | [#26](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/26) | [Testing] Описание Test Case для авторизации пользователя |
| tpivt6_26-19 | [#27](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/27) | [Testing] Создать автотест для регистрации пользователя |
| tpivt6_26-20 | [#28](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/28) | [Testing] Создать автотест для авторизации пользователя |
| tpivt6_26-21 | [#29](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/29) | [BE] Создание Docker конфига для запуска всего приложения |
| tpivt6_26-22 | [#30](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/30) | [Analyst] Определить функциональные требования к системе + базовую структуру приложения |
| tpivt6_26-23 | [#32](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/32) | [Analyst] Определить функциональные требования к системе + базовую структуру приложения |
| tpivt6_26-24 | [#31](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/31) | [PO] Добавить описание для всех задача спринта 2 |
| tpivt6_26-25 | [#33](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/33) | Страница "Мои материалы" |
| tpivt6_26-26 | [#34](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/34) | [Analyst] Детальная аналитика работы страницы "Мои материалы" |
| tpivt6_26-27 | [#35](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/35) | [Analyst] Детальная аналитика работы страницы "Загрузка материала" |
| tpivt6_26-28 | [#36](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/36) | [BE] Создать словарь для хранения разрешённых типов файлов |
| tpivt6_26-29 | [#37](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/37) | [BE] Создать API для получения разрешённых типов файлов |
| tpivt6_26-30 | [#38](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/38) | [BE] Создать словарь для хранения списка предметов и тегов |
| tpivt6_26-31 | [#54](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/54) | [BE] Создать API для добавления предмета и тега |
| tpivt6_26-32 | [#39](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/39) | [BE] Создать API для получения списка предметов и списка тегов |
| tpivt6_26-33 | [#40](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/40) | [BE] Создать CRUD для материалов  |
| tpivt6_26-34 | [#41](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/41) | [BE] Создать API для получения материалов пользователя  |
| tpivt6_26-35 | [#42](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/42) | [FE] Создать кнопку и форму "Загрузить материал" |
| tpivt6_26-36 | [#43](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/43) | [FE] Создать экран для отображения материалов пользователя |
| tpivt6_26-37 | [#44](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/44) | [FE] Добавить логику для поиска и фильтрации материалов |
| tpivt6_26-38 | [#45](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/45) | [BE] Организовать файловое хранилище |
| tpivt6_26-39 | [#46](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/46) | [ML] Описать формат хранения тестов |
| tpivt6_26-40 | [#47](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/47) | [ML] Написать метод для получения тестов из файла |
| tpivt6_26-41 | [#48](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/48) | [Testing] Протестировать API для получения, создания, изменения и удаления материалов |
| tpivt6_26-42 | [#49](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/49) | [Testing] Написать Test Case для загрузки материалов |
| tpivt6_26-43 | [#50](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/50) | [Testing] Написать Test Case для просмотра доступных материалов |
| tpivt6_26-44 | [#51](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/51) | [Testing] Написать Test Case для удаления материалов |
| tpivt6_26-45 | [#52](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/52) | [Testing] Написать Test Case для изменения материалов |
| tpivt6_26-46 | [#53](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/53) | [Testing] Написать автотест для загрузки материалов |
| tpivt6_26-47 | [#55](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/55) | [Testing] Написать автотест для получения списка материалов |
| tpivt6_26-48 | [#57](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/57) | [Testing] Написать автотест для удаления материалов |
| tpivt6_26-49 | [#56](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/56) | [Testing] Написать автотест для изменения материалов |
| tpivt6_26-51 | [#58](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/58) | [Analyst] Детальная аналитика работы страницы "Экран настройки генерации теста" |
| tpivt6_26-52 | [#59](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/59) | [Analyst] Перенести макеты в Figma или Miro |
| tpivt6_26-53 | [#60](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/60) | [FE] Изменить дизайна страницы авторизация/регистрация в соответствии с макетами |
| tpivt6_26-54 | [#61](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/61) | [FE] Сделать переброс на главную страницу после авторизации |
| tpivt6_26-57 | [#62](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/62) | [Analyst] Перенести макет страницы "Мои материалы" в Figma |
| tpivt6_26-58 | [#63](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/63) | [FE] Создать главную страницу приложения |
| tpivt6_26-59 | [#64](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/64) | Страница "Генерация теста" |
| tpivt6_26-60 | [#65](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/65) | [BE] Создать API для запуска генерации теста |
| tpivt6_26-61 | [#66](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/66) | [BE] Создать API для получения параметров генерации тестов |
| tpivt6_26-62 | [#67](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/67) | [FE] Создать страницу для генерации теста |
| tpivt6_26-63 | [#68](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/68) | [Analyst + BE] Решить и описать как показывать статус готовности теста |
| tpivt6_26-64 | [#69](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/69) | [ML] Создать сервис для генерации теста |
| tpivt6_26-65 | [#70](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/70) | [FE] Создать форму, что не удалось сгенерировать тест |
| tpivt6_26-66 | [#71](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/71) | [FE] Создать форму, что тест готов |
| tpivt6_26-67 | [#72](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/72) | [Testing] Протестировать API для генерации теста |
| tpivt6_26-68 | [#73](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/73) | [Testing] Написать автотесты для генерации теста |
| tpivt6_26-69 | [#75](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/75) | [Testing] Написать тест кейсы для генерации теста |
| tpivt6_26-70 | [#74](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/74) | [Testing] Протестировать страницу генерации теста |
| tpivt6_26-71 | [#77](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/77) | Страница "Тесты" |
| tpivt6_26-72 | [#76](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/76) | [Analyst] Добавить описание и аналитику для страницы "Тесты" |
| tpivt6_26-73 | [#78](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/78) | [UX/UI] Нарисовать прототипы страницы "Тесты" по аналитике |
| tpivt6_26-74 | [#79](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/79) | [BE] Создать cRUD для тестов |
| tpivt6_26-75 | [#80](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/80) | [FE] Создать страницу "Тесты" и отображать их в таблице |
| tpivt6_26-76 | [#81](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/81) | [FE] Добавить логику для удаления теста |
| tpivt6_26-77 | [#82](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/82) | [FE] Добавить логику для редактирования теста(настройка генерации теста) |
| tpivt6_26-78 | [#83](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/83) | [FE] Добавить фильтрацию тестов в таблице |
| tpivt6_26-79 | [#84](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/84) | [Testing] Протестировать API для страницы "Тесты" |
| tpivt6_26-80 | [#85](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/85) | [Testing] Написать тест кейсы для страницы "Тесты" |
| tpivt6_26-81 | [#86](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/86) | [Testing] Написать автотесты для страницы "Тесты" |
| tpivt6_26-82 | [#87](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/87) | [Testing] Протестировать страницу "Тесты" |
| tpivt6_26-83 | [#88](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/88) | [BE] Изучить где деплоить проект GitVerse или Github Actions  |
| tpivt6_26-84 | [#89](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/89) | [PO] Добавить описание задач для спринта 3 |
| tpivt6_26-85 | [#90](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/90) | [BE] Добавить CI в GitHub Actions |
| tpivt6_26-86 | [#91](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/91) | [BE] Добавить описание CI в Сфера.Знания |
| tpivt6_26-87 | [#92](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/92) | [BE] Добавить CD приложения в Cloude.ru |
| tpivt6_26-88 | [#94](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/94) | [Testing] Провести регресс тестирования после деплоя приложения |
| tpivt6_26-89 | [#93](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/93) | [PO] Добавить описание всех задач спринта 4 |
| tpivt6_26-90 | [#95](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/95) | [Analyst] Добавить описание для запуска и прохождения теста |
| tpivt6_26-91 | [#96](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/96) | [Analyst] Добавить макеты для запуска и прохождения тестов |
| tpivt6_26-92 | [#97](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/97) | [Analyst] Добавить описание для отображения результатов прохождения теста |
| tpivt6_26-93 | [#98](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/98) | [Analyst] Добавить макеты для отображения результатов прохождения теста |
| tpivt6_26-94 | [#99](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/99) | [Testing] Написать тест кейс для тестирования API для получения, создания, изменения и удаления материалов |
| tpivt6_26-96 | [#100](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/100) | Страница "Экран прохождения теста" |
| tpivt6_26-97 | [#101](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/101) | Страница "Экран результатов теста" |
| tpivt6_26-98 | [#102](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/102) | [BE] Создать API для запуска, продолжения и повторного прохождения теста |
| tpivt6_26-99 | [#103](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/103) | [BE] Создать API для сохранения и изменения ответов в попытке |
| tpivt6_26-100 | [#104](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/104) | [BE] Создать API для завершения попытки и проверки ответов |
| tpivt6_26-101 | [#105](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/105) | [FE] Добавить переход к прохождению со страницы «Тесты» |
| tpivt6_26-102 | [#106](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/106) | [FE] Создать экран прохождения теста и отображать вопросы трёх типов |
| tpivt6_26-103 | [#107](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/107) | [FE] Добавить навигацию между вопросами и индикатор прохождения |
| tpivt6_26-104 | [#108](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/108) | [FE] Подключить сохранение ответов и восстановление незавершённой попытки |
| tpivt6_26-105 | [#109](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/109) | [FE] Добавить подтверждение завершения теста и переход к результату |
| tpivt6_26-106 | [#110](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/110) | [Testing] Написать тест-кейсы для запуска и прохождения теста |
| tpivt6_26-107 | [#111](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/111) | [Testing] Протестировать API прохождения теста |
| tpivt6_26-108 | [#112](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/112) | [Testing] Написать UI-автотесты для прохождения теста |
| tpivt6_26-109 | [#114](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/114) | [Testing] Протестировать экран прохождения теста |
| tpivt6_26-110 | [#113](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/113) | [BE] Создать API для получения сохранённого результата и ответов завершённой попытки |
| tpivt6_26-111 | [#115](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/115) | [FE] Создать экран результата теста и отображать итоговые показатели |
| tpivt6_26-112 | [#116](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/116) | [FE] Отобразить ответы пользователя и правильные варианты после завершения теста |
| tpivt6_26-113 | [#117](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/117) | [FE] Добавить возврат к списку тестов и повторное прохождение |
| tpivt6_26-114 | [#134](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/134) | [Testing] Написать тест-кейсы для страницы результата теста |
| tpivt6_26-115 | [#118](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/118) | [Testing] Протестировать API получения результата и ответов |
| tpivt6_26-116 | [#119](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/119) | [Testing] Написать UI-автотесты для страницы результата теста |
| tpivt6_26-117 | [#120](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/120) | [Testing] Протестировать экран результата теста |
| tpivt6_26-118 | [#121](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/121) | [BE] Проверить права доступа к материалам, тестам, попыткам и результатам |
| tpivt6_26-119 | [#122](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/122) | [FE] Проверить обработку авторизации и защиту данных в интерфейсе |
| tpivt6_26-120 | [#123](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/123) | [Testing] Проверить отказ в доступе к чужим данным и раскрытие правильных ответов |
| tpivt6_26-125 | [#124](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/124) | [Analyst] Обновить базовую структуру приложения и отметить границы текущего MVP |
| tpivt6_26-126 | [#125](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/125) | [ML] Оценить качество генерации тестов на контрольных материалах |
| tpivt6_26-127 | [#126](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/126) | [PO] Спланировать 3 спринта вперед |
| tpivt6_26-128 | [#127](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/127) | [PO] Подготовить сценарий демо |
| tpivt6_26-129 | [#128](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/128) | [PO] Подготовить бэклог ДО рефайнмента  |
| tpivt6_26-130 | [#129](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/129) | [PO] Навести порядок в задачах |
| tpivt6_26-131 | [#130](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/130) | Открыть результат предыдущей попытки |
| tpivt6_26-132 | [#131](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/131) | Посмотреть ник и сменить пароль |
| tpivt6_26-133 | [#132](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/132) | [Analyst] Описать страницу «История тестов» |
| tpivt6_26-134 | [#133](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/133) | [Analyst] Описать минимальный «Профиль» |
| tpivt6_26-135 | [#135](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/135) | [Analyst] Подготовить сценарий ближайшего спринт-ревью |
| tpivt6_26-137 | [#136](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/136) | Страница "Профиль" |
| tpivt6_26-138 | [#137](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/137) | Финальный релиз и демонстрация |
| tpivt6_26-139 | [#138](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/138) | Показать принятый MVP на стенде |
| tpivt6_26-140 | [#139](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/139) | [PO/SM] Согласовать и провести репетицию финального демо |
| tpivt6_26-141 | [#140](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/140) | [Analyst] Подготовить макет страницы «История тестов» |
| tpivt6_26-142 | [#141](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/141) | [Analyst] Подготовить макет минимального «Профиля» |
| tpivt6_26-143 | [#142](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/142) | [BE] Реализовать API списка завершённых попыток |
| tpivt6_26-144 | [#143](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/143) | [FE] Добавить экран «История тестов» и переход к результату |
| tpivt6_26-145 | [#144](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/144) | [Testing] Проверить историю завершённых попыток |
| tpivt6_26-146 | [#145](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/145) | [BE] Реализовать недостающий API профиля и смены пароля |
| tpivt6_26-147 | [#146](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/146) | [FE] Добавить минимальный экран профиля и форму смены пароля |
| tpivt6_26-148 | [#147](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/147) | [Testing] Проверить профиль, смену пароля и отзыв сессии |
| tpivt6_26-149 | [#148](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/148) | [DevOps] Подтвердить воспроизводимый запуск финальной сборки |
| tpivt6_26-150 | [#149](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/149) | [Analyst] Сверить сценарий финального демо с принятым MVP |
| tpivt6_26-151 | [#150](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/150) | Страница "История тестов" |
| tpivt6_26-152 | [#151](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/151) | [BE] Обновить документацию Backend и базы данных в Сфера.Знаниях |
| tpivt6_26-153 | [#152](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/152) | [BE] Отзывать все прежние сессии после смены пароля |
| tpivt6_26-155 | [#153](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/153) | [FE] Привести главную и навигацию к границам MVP |
| tpivt6_26-156 | [#154](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/154) | [Testing] Проверить пограничные сценарии истории и профиля перед релизом |
| tpivt6_26-157 | [#155](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/155) | [DevOps] Подготовить воспроизводимые демо-данные и сброс стенда |
| tpivt6_26-158 | [#156](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/156) | [ML] Подтвердить реальную генерацию на релизной версии |
| tpivt6_26-159 | [#157](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/157) | [SM] Подготовить календарь релиза и пакет для команды приёмки |
| tpivt6_26-160 | [#158](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/158) | [FE] На экране результата длительность меньше часа отображается с часами |
| tpivt6_26-161 | [#159](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/159) | [Analyst] Подготовить 5 сквозных сценариев приёмки MVP |
| tpivt6_26-162 | [#160](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/160) | [PO] Принять релизный кандидат и оформить go/no-go |
| tpivt6_26-163 | [#161](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/161) | [BE/ML] Генерация 10 вопросов с несколькими ответами по DOCX завершается ошибкой лимита вывода |
| tpivt6_26-164 | [#162](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/162) | [BE][Security] Logout возвращает 501 и не отзывает действующий JWT |
| tpivt6_26-165 | [#163](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/163) | Видеть состояние генерации после ухода с экрана |
| tpivt6_26-166 | [#164](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/164) | [Analyst] Описать состояния фоновой генерации на главной |
| tpivt6_26-167 | [#165](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/165) | [BE] Выдавать статусы собственных генераций после ухода с экрана |
| tpivt6_26-168 | [#166](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/166) | [FE] Показать состояние генерации на главной |
| tpivt6_26-169 | [#167](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/167) | [Testing] Проверить статус генерации после ухода и при таймауте |
| tpivt6_26-170 | [#168](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/168) | [BE/DevOps] Подготовить README, OpenAPI и схему релиза для приёмки |
| tpivt6_26-171 | [#169](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/169) | [Testing] Свести защитные проверки и доказательства по релизному SHA |
| tpivt6_26-172 | [#170](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/170) | [PO] Подготовить release notes и карту пакета приёмки |
| tpivt6_26-173 | [#171](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/171) | [BE/FE] Массовое удаление материалов выполняется частично |
| tpivt6_26-174 | [#172](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/172) | [Analyst] Сверить детальный анализ и макеты восьми экранов с MVP |
| tpivt6_26-175 | [#173](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/173) | [FE] Показать все варианты в разборе множественного ответа |
| tpivt6_26-176 | [#174](https://github.com/w1n73rr/tp_ivt_team6_2026/issues/174) | [DevOps/BE] Проверить зависимости и образы релиза, настроить проверку в CI |

## Результат сверки переноса

- 166 исходных карточек, 133 закрытые и 33 открытые. Проверены полные описания, состояния, приоритеты, типы и поля доски.
- 100 связей родитель → подзадача и 85 блокировок восстановлены как отношения GitHub. Остальные исходные связи сохранены в тексте и резервной копии.
- Сохранены 100 комментариев из Сферы и 257 ссылок на артефакты.
- В Wiki перенесены 52 исходные страницы и все 10 встроенных изображений.
- Ссылки на новые Issues добавлены в восемь существующих GitHub PR.
- [Исторические PR Сфера.Кода](Historical-PRs) — 83 записи.
- [PR обновления README и правил](https://github.com/w1n73rr/tp_ivt_team6_2026/pull/176) прошёл [CI](https://github.com/w1n73rr/tp_ivt_team6_2026/actions/runs/46733247392), независимое ревью и merge ожидаются.

Исходные назначения сохранены идентификаторами Сферы. Подтверждённое назначение PO восстановлено на w1n73rr. Сопоставление других аккаунтов завершается по списку команды.

## Точечная сверка состояний после принятия главной · 02.12.2026

Прочитаны десять актуальных карточек через API Сферы; полный повторный экспорт
Сферы не завершился по сети. Ниже только подтверждённая выборка, не полный аудит.
Исходные поля/метки переноса в Issues сохраняются как история; актуальное решение
и доказательства фиксируются в GitHub, Сфера больше не изменяется.

| Старая карточка | GitHub | Статус Сферы при сверке | Фактический следующий шаг |
| --- | --- | --- | --- |
| 144 — история | #143 | inProgress | PR #7 слит, независимая QA #144 |
| 147 — профиль | #146 | done | Реализация слита, QA #147 |
| 155 — главная | #153 | done | PR #177 слит; импортная отметка inProgress отстала; QA/review ещё нужны |
| 175 — множественный ответ | #173 | analysis | PR #6 слит, подтвердить QA и статус |
| 166 — аналитика статусов | #164 | created | Согласовать поведение |
| 167 — API статусов | #165 | created | Реализовать после аналитики |
| 168 — FE статусов | #166 | created | Зависит от аналитики и API |
| 145 — QA истории | #144 | created | Проверить принятую версию |
| 148 — QA профиля | #147 | created | Проверить принятую версию |
| 164 — logout | #162 | fixing | Backend-исправление и ретест |

PR #176 уже слит в dev, прежняя запись «merge ожидается» выше относится ко времени
переноса. Независимое review не подтверждено этой сверкой. Принятый dev fcb18e0;
готовится кандидат переноса в master. Слияние и выкладка — отдельные шаги.
