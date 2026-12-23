# Павел Мотявин

Пишу Telegram-ботов и API на Python. С 2024 года работаю над ботами для молодёжной и музыкальной команд. Среди моих проектов есть приложение для учёта взносов, дипломный сервис волонтёрских мероприятий и учебная платформа на Django. Рассматриваю junior-позиции и стажировки в разработке и тестировании.

[Python и backend](#python-и-backend) · [Ручное тестирование](#ручное-тестирование) · [Другие работы](#другие-работы) · [Результаты проверок](verification/README.md)

## Python и backend

### [ДоброДел](https://github.com/paulmotyavin/academic-projects/tree/main/dobrodel) · диплом, 2025

Для диплома сделал сервис поиска волонтёрских мероприятий. Искать их можно в Android-приложении или Telegram-боте. Оба клиента работают с одним GraphQL API на FastAPI и Strawberry. Данные хранятся в PostgreSQL, бот написан на aiogram 3, приложение на Kotlin. В репозитории есть исходники и схема базы.

### [Бот учёта сборов и поездок](projects/trip-collection-bot.md) · разработка по запросу, 2026

В боте можно вносить деньги частями и оплачивать участие за другого человека. Если планы меняются, уже оплаченное место можно передать с согласия нового участника. Организатор подтверждает переводы вручную и выгружает отчёт в Excel. [Локально прошли 322 теста pytest и 14 миграций на пустой SQLite](verification/README.md#автоматизированные-тесты-бота-сборов). Исходники закрыты.

### [УМ. Кабинет](projects/um-kabinet.md) · производственная практика

Работал над REST API учебной платформы на Django REST Framework: курсы, задания, пользователи и другие связанные данные. Также составлял сценарии проверок веб-приложения. В описании проекта есть пример CRUD и результаты проверки формы создания курса.

### [Youth 3.0](projects/youth-3-0.md) · 2024–2026

Сделал расписание, заявки и публикации в Telegram-боте. Позже разделил обработчики, сервисы и код работы с PostgreSQL, добавил миграции Alembic и подготовил перенос состояний диалогов в Redis.

## Ручное тестирование

- [УМ. Кабинет](projects/um-kabinet.md#проверка-формы-создания-курса). Проверял обязательные поля: без названия форма показала ошибку, а без описания сообщила, что курс добавлен.
- [Тестовая документация](https://github.com/paulmotyavin/software-testing/blob/main/docs/README.md). Для Lamoda составил тест-план, для почтового клиента на WPF описал дефекты и шаги их воспроизведения.
- [Испытания ДоброДела](https://github.com/paulmotyavin/academic-projects/blob/main/dobrodel/docs/diploma-tests.pdf). В дипломе оформил сценарии с ожидаемыми и фактическими результатами.
- **Postman.** Проверял регистрацию, получение списка пользователей и поиск проектов по организатору.
- [JMeter](https://github.com/paulmotyavin/software-testing/blob/main/docs/jmeter/practice-6.md). Настраивал проверки кода и сообщения HTTP-ответа, разбирал ошибки по отчётам.
- **Locust.** В отдельной учебной работе запускал нагрузку на локальные `/graphql` и `/upload`: за 30 секунд прошло 164 запроса без ошибок.

## Другие работы

| Проект | Период | О чём проект |
| --- | --- | --- |
| [Wolrus Music Bot](projects/wolrus-music-bot.md) | 2024–2026 | Заявки на музыкальное прослушивание и вопросы организаторам. Дорабатывал повторную выдачу рекомендаций. |
| [Markiruyme](projects/markiruyme.md) | 2026 | Бот превращает видео в кружки Telegram и при необходимости добавляет маркировку. |
| [Autopark Bot](projects/autopark-bot.md) | 2026 | Фриланс-заказ: MVP для учёта машин, водителей, аренды и обслуживания. |
| [Квазар](https://github.com/paulmotyavin/academic-projects/tree/main/quasar) | 2024 | Курсовой проект кинотеатра на Android и WPF с Firebase Realtime Database. |
| [AviaPlace](https://github.com/paulmotyavin/academic-projects/tree/main/avia-place) | 2024 | Поиск рейсов и бронирование билетов, приложение WPF с SQL Server. |
| [Star Wars Website](https://github.com/paulmotyavin/academic-projects/tree/main/star-wars-website) | 2022 | Сайт на HTML, CSS и JavaScript: бегущие титры, видеопереходы и выбор цвета светового меча. |

- [УП 04.01](https://github.com/paulmotyavin/UP0401): REST API для учёта мероприятий на Java и Spring Boot, отдельный клиент RestTemplate.
- **C++ · IMPORTANT_20task:** учебная программа для ресторана. Гость оформляет заказ, повар готовит, официант отмечает подачу. Есть заявки на склад и расчёт себестоимости.
- [MessengerAndroid](https://github.com/paulmotyavin/MessengerAndroid) · [FlutterNotes](https://github.com/paulmotyavin/FlutterNotes) · [Учебная коллекция](https://github.com/paulmotyavin/academic-projects)
- [SQL и инженерные практикумы](https://github.com/paulmotyavin/engineering-labs) · [Docker, CI/CD и мониторинг](https://github.com/paulmotyavin/engineering-labs/tree/main/devops) · [Дополнительные проекты](ADDITIONAL-PROJECTS.md)

## Образование

В 2025 году окончил Московский приборостроительный техникум РЭУ им. Г. В. Плеханова. Специальность 09.02.07 «Информационные системы и программирование», квалификация техник-программист.

[Технологии и работы](SKILLS.md) · [Результаты проверок](verification/README.md) · [Профиль GitHub](https://github.com/paulmotyavin)
