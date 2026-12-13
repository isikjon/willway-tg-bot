# 🤖 WillWay · Telegram-бот и админка

Telegram-бот WillWay: персональный health-ассистент, который совмещает тренера, нутрициолога и психолога в одном чате. На базе GPT бот проводит опрос, подбирает программу под цель, ведёт подписку и реферальную программу. Для блогеров есть отдельный бот и кабинет, для команды — веб-админка.

---

## ✨ Что внутри

| Модуль | Что делает | Где в коде |
|---|---|---|
| 🧠 **Опрос и программа** | `/survey`: пол, возраст, рост, вес, цели, формат работы, частота тренировок. Ответы уходят в GPT-ассистента с промптом из `bot/gpt/` | `bot/handlers.py`, `bot/gpt_assistant.py` |
| 💳 **Подписка** | экран оплаты в боте, страницы успешной оплаты и трекинг через Tilda, отмена подписки | `web/payment_routes.py`, `web/subscription_cancel_routes.py` |
| 🤝 **Рефералы** | личные реферальные ссылки, «Пригласить друга», статистика приглашённых | `bot/handlers.py`, `api_patch.py` |
| 📣 **Блогеры** | отдельный бот и кабинет блогера в Telegram WebApp: переходы, конверсии, платежи | `run_blogger_bot.py`, `web_admin/` |
| 🛠️ **Веб-админка** | дашборд, пользователи, рассылки, настройки бота, реферальные коды, блогеры | `run_admin.py`, `web_admin/app.py` |

## 🧱 Стек

- **Python 3.12**
- **python-telegram-bot 13.15** (API v13: `Updater`, `Filters`, `ConversationHandler`)
- **Flask**, **Flask-SQLAlchemy**, **Flask-Migrate**, **Flask-Cors**
- **SQLAlchemy** и **SQLite** по умолчанию
- **OpenAI API** для GPT-ассистента

## 🏗️ Процессы

```mermaid
flowchart LR
    U["Пользователь в Telegram"] --> B["Основной бот · run_bot.py"]
    BL["Блогер в Telegram"] --> BB["Бот блогеров · run_blogger_bot.py"]
    B --> DB[("SQLite или DATABASE_URL")]
    BB --> DB
    B --> GPT["OpenAI API"]
    T["Tilda · оплата"] -- вебхуки --> F["Flask · внутри run_bot.py"]
    F --> DB
    A["Администратор"] --> AD["Веб-админка · run_admin.py"]
    AD --> DB
```

`run_bots.py` запускает `run_bot.py` и наблюдатель за конфигурацией `run_watcher.py`.

## 📁 Структура

```
.
├── run_bots.py                # запускает бота и наблюдатель за конфигурацией
├── run_bot.py                 # основной бот и Flask для вебхуков оплаты
├── run_blogger_bot.py         # бот для блогеров
├── run_watcher.py             # следит за изменениями bot_config.json
├── run_admin.py               # веб-админка
├── bot/
│   ├── handlers.py            # логика бота: опрос, меню, оплата, рефералы
│   ├── gpt_assistant.py       # GPT-ассистент
│   ├── gpt/                   # системный промпт ассистента
│   └── subscription_cancel_handler.py
├── web/                       # Flask-маршруты оплаты и отмены подписки, скрипты Tilda
├── web_admin/                 # админка, API блогеров, шаблоны и статика
├── database/                  # модели SQLAlchemy и миграции
├── bot_config.json            # тексты, ссылки и команды бота (токены из .env)
├── blogger_bot_config.json    # настройки бота для блогеров
├── bot/main.py                # устаревшая версия, не используется
└── bot/handlers_old.py        # устаревшая версия, не используется
```

## 🚀 Быстрый старт

Нужен **Python 3.12 или ниже**: библиотека python-telegram-bot 13.x не работает на Python 3.13 и новее, там удалён модуль `imghdr`.

```bash
git clone https://github.com/isikjon/willway-tg-bot.git
cd willway-tg-bot

python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Создайте файл `.env` по таблице ниже, затем:

```bash
python run_bots.py       # бот и наблюдатель за конфигурацией
python run_admin.py      # веб-админка, в отдельном терминале
```

## ⚙️ Переменные окружения

| Переменная | Назначение |
|---|---|
| `TELEGRAM_TOKEN` (или `BOT_TOKEN`) | токен основного бота |
| `BLOGGER_BOT_TOKEN` | токен бота для блогеров |
| `TELEGRAM_BOT_USERNAME` | username основного бота, нужен для реферальных ссылок |
| `OPENAI_API_KEY` | ключ OpenAI для GPT-ассистента |
| `DATABASE_URL` | база основного бота, по умолчанию SQLite в корне проекта |
| `BLOGGER_DATABASE_URL` | база блогеров |
| `SECRET_KEY` | секрет Flask |
| `ADMIN_USERNAME`, `ADMIN_PASSWORD` | логин и пароль веб-админки |
| `INIT_ADMIN_PASSWORD` | пароль первого администратора при инициализации |
| `ADMIN_API_KEY` | ключ для API админки |
| `WEBHOOK_BASE_URL` | публичный адрес для вебхуков |
| `TELEGRAM_PROXY_URL` | прокси для Telegram API, если нужен |
| `FLASK_HOST`, `FLASK_PORT`, `PORT` | адрес и порт Flask-сервера |

Токены в `bot_config.json` и `blogger_bot_config.json` оставлены пустыми: бот берёт их из переменных окружения.

## 🗄️ Данные

По умолчанию используются SQLite-файлы в корне проекта. Для продакшена задайте `DATABASE_URL` и `BLOGGER_DATABASE_URL`.
