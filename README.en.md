# Sam — DevOps / Python

[Русский](README.md) · **English**

Saint Petersburg, working remotely. For seven years I have been building and running my own service in production: infrastructure, automation, Telegram bots with payments. Everything below is code that runs and earns money, not coursework.

## What I do

**Infrastructure:** Linux (Ubuntu/Debian), Docker and Compose, systemd, Nginx, TLS and Let's Encrypt, SSH hardening, iptables/UFW/fail2ban, TCP/IP, DNS, network diagnostics (tcpdump, port checks, TCP/UDP loss analysis), kernel and MTU tuning, backups and recovery.

**Code:** Python 3.12, aiogram 3, SQLAlchemy 2 (async), pydantic v2, aiohttp, SQLite and PostgreSQL, Bash, Git.

**Operations:** my own monitoring service in Python — external TCP checks confirmed from a second vantage point, TLS expiry inventory, node heartbeats, Telegram alerts, cron, debounce against false positives.

## Projects

| Project | What is inside |
|---|---|
| [**infra-monitor**](https://github.com/samdsgn/infra-monitor) | Infrastructure monitoring on the standard library: http/tcp/tls/heartbeat, Telegram alerts with debounce, repeat throttling and quiet hours, run isolation, systemd timers, tests |
| [**naile_bot**](https://github.com/samdsgn/naile_bot) | Booking bot for a nail studio: 7-step FSM, client area, admin panel with schedule and gallery, reminders 24 h and 2 h ahead. ~4,900 lines, tests, Docker |
| [**remind_me_bot**](https://github.com/samdsgn/remind_me_bot) | Natural-language reminders ("tomorrow 10:00 call mom"), repeats, snooze, time zones, export. aiogram 3 + APScheduler |
| [**cryptoallert_bot**](https://github.com/samdsgn/cryptoallert_bot) | Price and percentage alerts, three exchanges (Binance/Bybit/OKX), candlestick charts via matplotlib, three layers of anti-spam |
| [**gs2txt**](https://github.com/samdsgn/gs2txt) | Voice and video to text: no server-side load, a lean MVP |
| [**weather-bot**](https://github.com/samdsgn/weather-bot) | Weather and 5-day forecast, daily digests with jobs restored from SQLite |

The commercial service with payments and customer data is not published: it holds payment-provider keys and personal data. I walk through its logic and architecture on a call or in a live test.

## Contact

Email: samatdsgn@gmail.com
