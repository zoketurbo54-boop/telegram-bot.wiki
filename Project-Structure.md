# Структура проекта (Project Structure)

Проект `telegram-bot` организован как монолитное приложение с четким разделением на Telegram-бота, backend Mini App и вспомогательные модули.

## Общая структура папок и файлов

```text
telegram-bot/
│
├── miniapp/                 # Telegram Mini App (фронтенд + бэкенд)
│   ├── [app.py](https://vk.com/away.php?to=https%3A%2F%2Fapp.py&utf=1)               # Flask-приложение (API, логика игры)
│   ├── templates/           # HTML-шаблоны
│   │   └── index.html       # Главная страница Mini App
│   ├── static/              # Статические файлы (CSS, JS, изображения)
│   │   ├── style.css        # Стили интерфейса
│   │   └── script.js        # Клиентская логика (подключение Phantom, API)
│   └── requirements.txt     # Зависимости для Mini App (обычно в корне)
│
├── tools/                   # Вспомогательные утилиты
│   └── (скрипты для БД, деплоя, тестов)
│
├── [bot.py](https://vk.com/away.php?to=https%3A%2F%2Fbot.py&utf=1)                   # Основной файл Telegram-бота
├── [parsers.py](https://vk.com/away.php?to=https%3A%2F%2Fparsers.py&utf=1)               # Парсеры и вспомогательные функции
├── config.yml               # Конфигурация (возможно, для бота или парсеров)
├── .env.example             # Пример переменных окружения
├── .gitignore               # Файлы, исключенные из Git
├── requirements.txt         # Все Python-зависимости проекта
├── [ngrok.zip](https://vk.com/away.php?to=https%3A%2F%2Fngrok.zip&utf=1)                # Архив с ngrok (для локального тестирования)
└── [README.md](https://vk.com/away.php?to=https%3A%2F%2FREADME.md&utf=1)                # Общее описание проекта