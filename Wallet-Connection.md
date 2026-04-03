# Подключение криптокошелька (Wallet Connection)

В игре используется блокчейн Solana и кошелек **Phantom** для привязки аккаунта и подтверждения действий.

## Как это работает (схема)

```mermaid
sequenceDiagram
    participant User as Пользователь
    participant Bot as Telegram Bot
    participant MiniApp as Mini App (Flask)
    participant Phantom as Phantom Wallet
    participant DB as SQLite Database

    User->>Bot: /start
    Bot->>User: Кнопка "Открыть игру"
    User->>MiniApp: Нажимает кнопку
    MiniApp->>User: Загружает интерфейс
    User->>MiniApp: Нажимает "Подключить кошелек"
    MiniApp->>Phantom: Запрос на подключение (Web3)
    Phantom->>User: Запрос на выбор аккаунта
    User->>Phantom: Подтверждает подключение
    Phantom->>MiniApp: Возвращает публичный адрес кошелька
    MiniApp->>MiniApp: Генерирует challenge
    MiniApp->>User: Показывает challenge для подписи
    User->>Phantom: Подписывает сообщение
    Phantom->>MiniApp: Возвращает подпись (signature)
    MiniApp->>MiniApp: Проверяет подпись
    MiniApp->>DB: Сохраняет связку telegram_id -> wallet
    MiniApp->>User: "Кошелек успешно привязан!"