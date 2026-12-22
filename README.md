# Sunspire ARPG

Яркая, красочная 2D/2.5D изометрическая Action RPG в духе **Path of Exile 2**, разрабатываемая на **Godot 4.8** под **Android**.

## Роли и пайплайн

- **Код и архитектура (Godot 4.8 / GDScript):** разрабатывается с помощью ИИ-ассистента (Antigravity) через коммиты в этот репозиторий.
- **Графика и UI-ассеты:** генерируются через ChatGPT Dot и загружаются напрямую в папку `assets/` согласно правилам из [`docs/ART_PIPELINE.md`](docs/ART_PIPELINE.md) и задачам из [`docs/ASSET_REQUESTS.md`](docs/ASSET_REQUESTS.md).
- **Тестирование и сборка:** владелец проекта открывает репозиторий в Godot 4.8, запускает на ПК / Android и проверяет геймплей.

## Документация

- [`docs/GDD.md`](docs/GDD.md) — Game Design Document (MVP v0.1).
- [`docs/ART_PIPELINE.md`](docs/ART_PIPELINE.md) — ТЗ и правила загрузки графики для ChatGPT Dot.
- [`docs/ASSET_REQUESTS.md`](docs/ASSET_REQUESTS.md) — актуальный список задач на генерацию ассетов (Batch 1).

## Структура проекта

```text
sunspire-arpg/
├── assets/
│   ├── characters/        # Персонаж игрока и враги
│   ├── environment/       # Тайлсеты и пропсы окружения
│   ├── ui/                # Иконки скиллов, предметов, HUD
│   ├── vfx/               # Спрайты эффектов (удары, заклинания, ауры)
│   └── audio/             # SFX и музыка
├── data/                  # Ресурсы данных (.tres / JSON): предметы, скиллы, враги
├── docs/                  # GDD, арт-пайплайн, список ассетов
├── scenes/                # Сцены Godot (.tscn)
├── scripts/               # Скрипты GDScript
└── project.godot
```

## Быстрый старт (Godot 4.8)

1. Клонируй репозиторий:
   ```bash
   git clone https://github.com/maillunex-lang/sunspire-arpg.git
   ```
2. Открой `project.godot` в Godot 4.8.
3. Рекомендуемый рендер для Android: **Compatibility** (или Mobile на современных устройствах).
