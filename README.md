# Sam — DevOps / Python

**Русский** · [English](README.en.md)

Санкт-Петербург, работаю удалённо. Семь лет строю и держу в проде собственный сервис: инфраструктура, автоматизация, Telegram-боты с платежами. Всё, что ниже, — код, который работает и приносит деньги, а не учебные задания.

## Что умею

**Инфраструктура:** Linux (Ubuntu/Debian), Docker и Compose, systemd, Nginx, TLS и Let's Encrypt, SSH-hardening, iptables/UFW/fail2ban, TCP/IP, DNS, диагностика сети (tcpdump, проверки портов, разбор потерь TCP/UDP), тюнинг ядра и MTU, бэкапы и восстановление.

**Код:** Python 3.12, aiogram 3, SQLAlchemy 2 (async), pydantic v2, aiohttp, SQLite и PostgreSQL, Bash, Git.

**Эксплуатация:** собственный сервис мониторинга на Python — внешние TCP-проверки с подтверждением со второй точки, инвентаризация TLS-сроков, heartbeat нод, алерты в Telegram, cron, дебаунс ложных срабатываний.

## Проекты

| Проект | Что внутри |
|---|---|
| [**infra-monitor**](https://github.com/samdsgn/infra-monitor) | Мониторинг инфраструктуры на стандартной библиотеке: http/tcp/tls/heartbeat, алерты в Telegram с дебаунсом, повторами и тихими часами, изоляция прогонов, systemd-таймеры, тесты |
| [**naile_bot**](https://github.com/samdsgn/naile_bot) | Бот записи для nail-студии: FSM из 7 шагов, кабинет клиента, админка с расписанием и галереей, напоминания за 24 ч и 2 ч. ~4 900 строк, тесты, Docker |
| [**remind_me_bot**](https://github.com/samdsgn/remind_me_bot) | Напоминания на естественном языке («завтра 10:00 позвонить маме»), повторы, откладывание, часовые пояса, экспорт. aiogram 3 + APScheduler |
| [**cryptoallert_bot**](https://github.com/samdsgn/cryptoallert_bot) | Алерты по цене и проценту изменения, три биржи (Binance/Bybit/OKX), свечные графики через matplotlib, три уровня защиты от спама |
| [**gs2txt**](https://github.com/samdsgn/gs2txt) | Голосовые и видео в текст: без серверной нагрузки, лёгкий MVP |
| [**weather-bot**](https://github.com/samdsgn/weather-bot) | Погода и прогноз на 5 дней, ежедневные рассылки с восстановлением задач из SQLite |

Боевой сервис с платежами и данными клиентов публично не выкладываю — там ключи эквайрингов и персональные данные. Логику и архитектуру разбираю на созвоне или на тестовом.

## Связь

Почта: samatdsgn@gmail.com
