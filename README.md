# Павел Мотявин

Python-разработчик. Основной опыт: Telegram-боты на aiogram, REST и GraphQL API, PostgreSQL. Рассматриваю junior-позиции в backend-разработке и QA. Во время учёбы также много работал с C#/.NET и C++: консольные и WPF-приложения, системное программирование.

За время учёбы и работы над своими проектами попробовал разные направления. Лучше всего сейчас знаком с Python-разработкой и базами данных. Открыт к другим задачам в IT, готов осваивать нужный стек и углублять знания на практике, работая в команде.

[Python и backend](#python-и-backend) · [Ручное тестирование](#ручное-тестирование) · [C# и C++](#c-и-c) · [Другие работы](#другие-работы)

## Python и backend

### [ДоброДел](https://github.com/paulmotyavin/academic-projects/tree/main/dobrodel) · диплом, 2025

Сервис поиска волонтёрских мероприятий и записи на них. Организаторы создают проекты и отмечают посещение по QR-коду. Разработал [GraphQL API](https://github.com/paulmotyavin/academic-projects/tree/main/dobrodel/backend) на FastAPI и Strawberry, Telegram-бота на aiogram и Android-приложение на Kotlin. База данных PostgreSQL.

### [Бот учёта сборов и поездок](projects/trip-collection-bot.md) · проект для организатора поездок, 2026

Telegram-бот для организаторов поездок и групповых сборов: учёт взносов, ручное подтверждение переводов (в том числе за другого участника), передача мест, напоминания и экспорт в Excel. Стек: aiogram, SQLAlchemy, Alembic, SQLite.

### [УМ. Кабинет](projects/um-kabinet.md) · производственная практика

Учебная платформа наподобие Google Classroom для преподавателей и студентов. Разрабатывал REST API курсов, заданий и оценок на Django REST Framework с PostgreSQL. Составлял сценарии ручного тестирования.

### [Youth 3.0](projects/youth-3-0.md) · 2024–2026

Telegram-бот молодёжного служения организации «Слово Жизни»: расписание, заявки, обратная связь, админ-панель и рассылки. Разрабатывал и сопровождал бота, разделил обработчики, сервисы и код доступа к БД. Добавил миграции Alembic, подготовил перенос FSM в Redis. Стек: aiogram, PostgreSQL.

## Ручное тестирование

- [УМ. Кабинет](projects/um-kabinet.md#проверка-формы-создания-курса) — сценарии регистрации, входа и создания курса; дефект валидации обязательных полей.
- [Баг-репорт WPF](https://github.com/paulmotyavin/software-testing/blob/main/docs/defects/wpf-formatted-email.md) — ошибка при отправке письма с форматированием и изображением.
- [Другие материалы тестирования](https://github.com/paulmotyavin/software-testing/blob/main/docs/README.md) — тест-кейсы, баг-репорты и тест-план Lamoda.
- [Испытания ДоброДела](https://github.com/paulmotyavin/academic-projects/blob/main/dobrodel/docs/diploma-tests.pdf) — сценарии функционального тестирования.
- **Postman** — проверка регистрации, получения пользователей и фильтрации проектов по организатору.
- [JMeter](https://github.com/paulmotyavin/software-testing/blob/main/docs/jmeter/practice-6.md) — HTTP-запросы, Response Assertion, анализ результатов.
- **Locust** — нагрузочное тестирование локальных `/graphql` и `/upload`.

## C# и C++

### [C# / .NET](projects/csharp.md)

Консольные программы и WPF-приложения. Среди проектов: [AviaPlace](https://github.com/paulmotyavin/academic-projects/tree/main/avia-place) (рейсы, билеты, SQL Server), [Квазар](https://github.com/paulmotyavin/academic-projects/tree/main/quasar) (система кинотеатра), SunClouds, почтовый клиент, файловый менеджер и конвертер TXT/JSON/XML. Работал с XAML, ООП, SQL Server, файлами, коллекциями и MSTest.

### [C++](projects/cpp.md)

Итоговый проект по системному программированию — система заказов ресторана: роли сотрудников, склад и расчёт себестоимости. Другие работы: UDP-клиент и сервер на WinSock, DLL, STL, работа с файлами, сортировка через `std::thread`, Arduino.

## Другие работы

| Проект | Период | О чём проект |
| --- | --- | --- |
| [Wolrus Music Bot](projects/wolrus-music-bot.md) | 2024–2026 | Приём заявок на прослушивание в музыкальной команде «Слово Жизни», рекомендации и обратная связь. |
| [Markiruyme](projects/markiruyme.md) | 2026 | Обработка видеороликов для публикации в виде круглых видеосообщений Telegram. |
| [Autopark Bot](projects/autopark-bot.md) | 2026 | Архивный Telegram-бот для автопарка. Рабочий MVP в локальной версии, основную часть кода написал Codex. |
| [Star Wars Website](https://github.com/paulmotyavin/academic-projects/tree/main/star-wars-website) | 2022 | Учебный фан-сайт на HTML, CSS и JS: каталог фильмов, видеопереходы и интерактивный световой меч. |

- [УП 04.01](https://github.com/paulmotyavin/UP0401): REST API для учёта мероприятий на Java и Spring Boot, отдельный клиент RestTemplate.
- [Учебная коллекция](https://github.com/paulmotyavin/academic-projects)
- [DevOps, Linux, сети и базы данных](https://github.com/paulmotyavin/engineering-labs) · [Docker, CI/CD и мониторинг](https://github.com/paulmotyavin/engineering-labs/tree/main/devops) · [Дополнительные проекты](ADDITIONAL-PROJECTS.md)

## Образование

В 2025 году окончил Московский приборостроительный техникум РЭУ им. Г. В. Плеханова. Специальность 09.02.07 «Информационные системы и программирование», квалификация техник-программист.

[Технологии и работы](SKILLS.md) · [Результаты проверок](verification/README.md) · [Профиль GitHub](https://github.com/paulmotyavin)
