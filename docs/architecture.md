# Архитектура приложения

## Обзор

Система состоит из трёх основных компонентов:

1. **Игровой клиент (Godot)** — игровая логика, рендер, ввод.
2. **ML-сервис (Python/FastAPI)** — анализ поведения, профиль игрока,
   выбор состава комнаты.
3. **Локальное хранилище (SQLite)** — логи поведения, профиль,
   статистика по врагам, решения сценариста.

## Схема компонентов (flowchart)

```mermaid
flowchart LR
    Player[Игрок] --> Game[Godot: игровой клиент]
    Game -->|HTTP-запрос состава комнаты| ML[Python ML-сервис]
    ML -->|Состав комнаты: мобы, характеристики| Game
    Game -->|Логи поведения| ML
    ML --> DB[(SQLite: профиль и логи)]
    ML -->|Профиль игрока| Game
```

## Диаграмма последовательности (sequenceDiagram)

Взаимодействие при переходе в новую комнату:

```mermaid
sequenceDiagram
    autonumber
    actor P as Игрок
    participant G as Godot
    participant M as ML-сервис
    participant D as SQLite

    P->>G: Вход в комнату
    G->>M: POST /room/compose (профиль, этаж)
    M->>D: Чтение профиля и статистики
    D-->>M: Данные профиля
    M->>M: Анализ слабых мест игрока
    M->>M: Подбор состава (бюджет очков, давление)
    M-->>G: JSON: мобы, характеристики, защита
    G->>G: Спавн врагов
    P->>G: Бой и зачистка комнаты
    G->>M: POST /profile/update (метрики боя)
    M->>D: Запись логов и обновление статистики
```

## Схема базы данных (erDiagram)

```mermaid
erDiagram
    WEAPON {
        int id PK
        string name
        string damage_type
        bool is_ranged
    }

    ENEMY_TYPE {
        int id PK
        string name
        string defense_type
    }

    PLAYER_PROFILE {
        int player_id PK
        string player_type
        float avg_clear_time
        float avg_damage_taken
        float aggression_score
        int preferred_weapon_id FK
        string least_used_damage_type
        int most_died_to_enemy_type FK
        datetime updated_at
    }

    BEHAVIOR_LOG {
        int log_id PK
        int player_id FK
        int floor
        int room
        float clear_time
        int damage_dealt
        int damage_taken
        int weapon_used_id FK
        bool died
        datetime created_at
    }

    ENEMY_STAT {
        int stat_id PK
        int player_id FK
        int enemy_type_id FK
        int damage_to_player
        int kills_by_player
        int deaths_caused
        float avg_time_to_kill
        int encounters
    }

    SCENARIO_DECISION {
        int decision_id PK
        int player_id FK
        int floor
        int room
        json mob_composition
        int point_budget
        string pressure_target
        float diversity_score
        datetime created_at
    }

    WEAPON ||--o{ PLAYER_PROFILE : "preferred"
    WEAPON ||--o{ BEHAVIOR_LOG : "used_in"
    ENEMY_TYPE ||--o{ PLAYER_PROFILE : "most_kills_player"
    ENEMY_TYPE ||--o{ ENEMY_STAT : "has_stat"
    PLAYER_PROFILE ||--o{ BEHAVIOR_LOG : "generates"
    PLAYER_PROFILE ||--o{ ENEMY_STAT : "accumulates"
    PLAYER_PROFILE ||--o{ SCENARIO_DECISION : "receives"
```

## Описание таблиц

### WEAPON — справочник оружия
| Поле | Тип | Описание |
|---|---|---|
| id | int PK | Идентификатор |
| name | string | Название оружия |
| damage_type | string | kinetic / energy / emp |
| is_ranged | bool | Ближний (false) / дальний (true) |

### ENEMY_TYPE — справочник типов врагов
| Поле | Тип | Описание |
|---|---|---|
| id | int PK | Идентификатор |
| name | string | Название врага |
| defense_type | string | armor / shield / reactive |

### PLAYER_PROFILE — профиль игрока
| Поле | Тип | Описание |
|---|---|---|
| player_id | int PK | Идентификатор игрока |
| player_type | string | cautious / fast |
| avg_clear_time | float | Среднее время зачистки комнаты |
| avg_damage_taken | float | Средний получаемый урон |
| aggression_score | float | Агрессивность (производная) |
| preferred_weapon_id | int FK → WEAPON | На чём «залипает» |
| least_used_damage_type | string | Реже всего используемый тип урона |
| most_died_to_enemy_type | int FK → ENEMY_TYPE | От кого чаще умирает |
| updated_at | datetime | Когда обновлён |

### BEHAVIOR_LOG — сырые логи поведения
| Поле | Тип | Описание |
|---|---|---|
| log_id | int PK | Идентификатор записи |
| player_id | int FK → PLAYER_PROFILE | Игрок |
| floor | int | Этаж |
| room | int | Комната |
| clear_time | float | Время зачистки |
| damage_dealt | int | Нанесённый урон |
| damage_taken | int | Полученный урон |
| weapon_used_id | int FK → WEAPON | Использованное оружие |
| died | bool | Погиб ли |
| created_at | datetime | Когда записано |

### ENEMY_STAT — статистика по врагам
| Поле | Тип | Описание |
|---|---|---|
| stat_id | int PK | Идентификатор |
| player_id | int FK → PLAYER_PROFILE | Игрок |
| enemy_type_id | int FK → ENEMY_TYPE | Тип врага |
| damage_to_player | int | Сколько урона нанёс игроку |
| kills_by_player | int | Сколько раз игрок убил |
| deaths_caused | int | Сколько раз игрок умер от него |
| avg_time_to_kill | float | Среднее время убийства |
| encounters | int | Сколько раз встречался |

### SCENARIO_DECISION — решения сценариста
| Поле | Тип | Описание |
|---|---|---|
| decision_id | int PK | Идентификатор |
| player_id | int FK → PLAYER_PROFILE | Игрок |
| floor | int | Этаж |
| room | int | Комната |
| mob_composition | json | Состав: типы + количество |
| point_budget | int | Бюджет очков на комнату |
| pressure_target | string | На что давили (kinetic / armor / shield) |
| diversity_score | float | Разнообразие состава |
| created_at | datetime | Когда принято |

## Взаимодействие компонентов

| Компонент | Вход | Выход |
|---|---|---|
| Godot | Ввод игрока | События, запросы к ML |
| ML-сервис | Профиль, метрики | Состав комнаты, обновлённый профиль |
| SQLite | Запросы ML | Профиль, логи, статистика по врагам |