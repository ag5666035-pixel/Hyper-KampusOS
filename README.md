# Hyper KampusOS OTA (`ziyi` — Xiaomi 13 Lite / Civi 2)

Официальный репозиторий обновлений **Hyper KampusOS** (Port by `@exatd`).

## Как выпускать обновления
1. Загрузите файл `ota.json` в ветку `main` репозитория `ag5666035-pixel/Hyper-KampusOS`.
2. При выходе новой версии (например `v4.0.1`):
   - Создайте релиз в **GitHub Releases** с тегом `v4.0.1` и прикрепите сгенерированные файлы:
     - `KampusOS_OTA_v4.0.1_ziyi.zip` (для бесшовного A/B OTA через `update_engine`)
     - `KampusOS_TWRP_v4.0.1_ziyi.zip` (для установки через TWRP / OrangeFox)
   - Обновите `ota.json` в ветке `main`.
3. Все телефоны с **Hyper KampusOS** автоматически получат уведомление об обновлении!
