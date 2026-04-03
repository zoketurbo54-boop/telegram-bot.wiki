# API эндпоинты Mini App

## 1. Получить challenge для подписи
- **URL:** `/api/challenge`
- **Метод:** `POST`
- **Тело:** `{"telegram_id": 123456789}`
- **Ответ:** `{"challenge": "random_string", "ttl": 300}`

## 2. Проверить подпись и привязать кошелек
- **URL:** `/api/verify`
- **Метод:** `POST`
- **Тело:** `{"telegram_id": 123456789, "wallet": "SolanaAddress", "signature": "signed_challenge"}`
- **Ответ:** `{"status": "success", "message": "Wallet linked"}`

## 3. Получить игровой прогресс
- **URL:** `/api/state`
- **Метод:** `POST`
- **Тело:** `{"telegram_id": 123456789}`
- **Ответ:** `{"xp": 1500, "pet_stats": {...}, "accessories": [...]}`

## 4. Выполнить игровое действие
- **URL:** `/api/action`
- **Метод:** `POST`
- **Тело:** `{"telegram_id": 123456789, "action": "feed"}`
- **Ответ:** `{"new_stats": {...}, "xp_gained": 10}`

> 🔍 Полный список эндпоинтов смотрите в коде `miniapp/[app.py](https://vk.com/away.php?to=https%3A%2F%2Fapp.py&utf=1)`.