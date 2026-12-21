# Павел Мотявин · Python и тестирование

Разрабатываю Telegram-ботов и серверные приложения на Python. В 2025 году окончил Московский приборостроительный техникум РЭУ им. Г. В. Плеханова по специальности «Информационные системы и программирование» (09.02.07).

[Python и backend](#python-и-backend) · [Ручное тестирование](#ручное-тестирование) · [Другие работы](#другие-работы) · [Результаты проверок](verification/README.md)

## Python и backend

### [ДоброДел](https://github.com/paulmotyavin/academic-projects/tree/main/dobrodel) · диплом, 2025

Разработал систему поиска волонтёрских мероприятий. Связал Telegram-бота на aiogram 3 и Android-приложение на Kotlin с GraphQL API на FastAPI и Strawberry. Данные хранятся в PostgreSQL. В репозитории доступны исходники и схема БД.

### [Бот учёта сборов и поездок](projects/trip-collection-bot.md) · разработка по запросу, 2026

Реализовал поэтапные взносы, оплату за другого участника и передачу места с согласия получателя. Организатор вручную подтверждает переводы и выгружает отчёт в Excel. На локальной SQLite применены 14 миграций Alembic. [Все 322 теста pytest прошли локально](verification/README.md#автоматизированные-тесты-бота-сборов). Код закрыт.

### [УМ. Кабинет](projects/um-kabinet.md) · производственная практика

Работал над REST API учебной платформы на Django REST Framework и подготовил сценарии испытаний. В карточке разобрал создание, чтение, изменение и удаление курса, а также проверку обязательных полей веб-формы.

### [Youth 3.0](projects/youth-3-0.md) · разработка и сопровождение, 2024–2026

Реализовал расписание, заявки и публикации. При обновлении разделил обработчики, сервисы и работу с БД, оформил миграции Alembic и подготовил перенос состояний диалогов из PostgreSQL в Redis.

## Ручное тестирование

- [УМ. Кабинет](projects/um-kabinet.md#проверка-формы-создания-курса) — три проверки формы. При пустом описании пользователь увидел сообщение об успешном создании курса. Привёл шаги воспроизведения и план проверки через API.
- [Тестовая документация](https://github.com/paulmotyavin/software-testing/blob/main/docs/README.md) — тест-план Lamoda, тест-кейсы и отчёты о дефектах других учебных приложений.
- [Испытания ДоброДела](https://github.com/paulmotyavin/academic-projects/blob/main/dobrodel/docs/diploma-tests.pdf) — сценарии с ожидаемыми и фактическими результатами.
- **Postman** — проверял получение пользователей, регистрацию и выборку проектов по организатору.
- [JMeter](https://github.com/paulmotyavin/software-testing/blob/main/docs/jmeter/practice-6.md) — HTTP-проверки. В отдельной учебной работе с Locust за 30 секунд локально выполнил 164 запроса к `/graphql` и `/upload` без ошибок.

## Другие работы

| Проект | Период | Назначение |
| --- | --- | --- |
| [Wolrus Music Bot](projects/wolrus-music-bot.md) | 2024–2026 | Заявки на музыкальное прослушивание и обратная связь. Первоначальная разработка и дальнейшее сопровождение. |
| [Markiruyme](projects/markiruyme.md) | 2026 | Подготовка круглых видеосообщений с наложением маркировки. |
| [Autopark Bot](projects/autopark-bot.md) | 2026 | MVP учёта автомобилей, водителей, аренды и обслуживания. Фриланс-заказ. |
| [Квазар](https://github.com/paulmotyavin/academic-projects/tree/main/quasar) | 2024 | Курсовая система кинотеатра: Android, WPF и Firebase Realtime Database. |
| [AviaPlace](https://github.com/paulmotyavin/academic-projects/tree/main/avia-place) | 2024 | Курсовое WPF-приложение поиска рейсов и бронирования авиабилетов с SQL Server. |
| [Star Wars Website](https://github.com/paulmotyavin/academic-projects/tree/main/star-wars-website) | 2022 | Самостоятельный сайт на HTML, CSS и JavaScript с анимациями, видеопереходами и интерактивными элементами. |

- [УП 04.01](https://github.com/paulmotyavin/UP0401) — REST API на Java и Spring Boot с общими CRUD-обработчиками и клиентом RestTemplate.
- **C++ · IMPORTANT_20task** — учебная система ресторана. Описал путь заказа от оформления до выдачи, реализовал заявки на склад и расчёт себестоимости.
- [MessengerAndroid](https://github.com/paulmotyavin/MessengerAndroid) · [FlutterNotes](https://github.com/paulmotyavin/FlutterNotes) · [Учебная коллекция](https://github.com/paulmotyavin/academic-projects)
- [SQL и инженерные практикумы](https://github.com/paulmotyavin/engineering-labs) · [Docker, CI/CD и мониторинг](https://github.com/paulmotyavin/engineering-labs/tree/main/devops) · [Дополнительные проекты](ADDITIONAL-PROJECTS.md)

## Дополнительно

[Технологии и работы](SKILLS.md) · [Результаты проверок](verification/README.md) · [Профиль GitHub](https://github.com/paulmotyavin)
