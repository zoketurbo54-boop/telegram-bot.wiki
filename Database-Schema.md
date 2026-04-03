# Схема базы данных (Database Schema)

Проект использует **SQLite** для хранения всех данных. Файл базы данных создается автоматически при первом запуске по пути, указанному в переменной `DB_PATH` (по умолчанию `database/pgu.db`).

## Общая схема (ER-диаграмма)

```mermaid
erDiagram
    users ||--o{ pet_stats : has
    users ||--o{ inventory : owns
    users ||--o{ xp_history : earns
    users ||--o{ cooldowns : has
    users ||--o{ crate_history : opens
    
    users {
        INTEGER telegram_id PK
        TEXT wallet_address UK
        TIMESTAMP created_at
        INTEGER total_xp
        INTEGER current_xp
        INTEGER level
    }
    
    pet_stats {
        INTEGER telegram_id PK,FK
        INTEGER hunger
        INTEGER energy
        INTEGER mood
        INTEGER hygiene
        TIMESTAMP last_decay
        TIMESTAMP last_passive_farm
    }
    
    inventory {
        INTEGER id PK
        INTEGER telegram_id FK
        TEXT accessory_id
        TEXT accessory_name
        BOOLEAN equipped
        TIMESTAMP purchased_at
    }
    
    xp_history {
        INTEGER id PK
        INTEGER telegram_id FK
        INTEGER xp_amount
        TEXT source
        TIMESTAMP timestamp
    }
    
    cooldowns {
        INTEGER telegram_id PK,FK
        TEXT action_type PK
        TIMESTAMP last_used
    }
    
    crate_history {
        INTEGER id PK
        INTEGER telegram_id FK
        INTEGER xp_spent
        TEXT reward_type
        INTEGER reward_value
        TIMESTAMP opened_at
    }