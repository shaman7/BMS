---
name: versioning
description: Версионирование и релизы LiFePO4 MQTT Dashboard (BMS). Читать перед изменением версии, CHANGELOG, созданием тега или GitHub Release.
---

# Версионирование и релизы — BMS (LiFePO4 MQTT Dashboard)

## Паспорт версий

Проект — статическая веб-панель (PWA) для мониторинга LiFePO4 BMS через MQTT, без сборки.

| Что | Где | Текущее значение |
|---|---|---|
| Версия (строка с суффиксом платы) | `index.html`: `<title>LiFePO4 v12.36.6 C3 (MQTT)</title>` | `12.36.6 C3` |
| Cache-busting в `index.html` | query `?v=...` у `bootstrap.js`, `styles.css`, `cellsChart.js`, `app2.js` | `12.36.6 C3` |
| Версия кэша service worker | `sw.js` → `const CACHE_NAME = 'lifepo4-mqtt-pwa-v...'` | `lifepo4-mqtt-pwa-v12.36.6 C3` |
| История изменений | `CHANGELOG.md` | файла ещё нет — создать при первом релизе |
| Версия на GitHub | git-тег `vX.Y.Z` + GitHub Release | пока нет ни тегов, ни релизов |

Схема: `MAJOR.MINOR.PATCH` + суффикс `C3` (плата ESP32-C3). В коде версия пишется с пробелом: `12.36.6 C3`, в теге — без пробела и без суффикса: `v12.36.7`.

## Устранённые расхождения (25.12.2026)

- `sw.js` → `ASSETS_TO_CACHE` теперь содержит `'./app2.js'` (было `'./app.js'`, файла с таким именем нет) — офлайн-кэш снова включает основной скрипт.
- В `index.html` подключение `app2.js` использует актуальный query `?v=12.36.6 C3` (было устаревшее `?v=12.33`).
- `manifest.webmanifest` версии не содержит — так и задумано, трогать не нужно.

При следующем релизе проверяй, что все `?v=` в `index.html` и `ASSETS_TO_CACHE` в `sw.js` соответствуют актуальным файлам и новой версии.

## Чеклист выпуска версии

1. В `index.html` замени строку версии: `<title>` и все `?v=...` (у `bootstrap.js`, `styles.css`, `cellsChart.js`, `app2.js`) на новую, например `12.36.7 C3`.
2. В `sw.js` обнови `CACHE_NAME` на `lifepo4-mqtt-pwa-v12.36.7 C3` и проверь `ASSETS_TO_CACHE` (см. расхождения выше).
3. Добавь запись в `CHANGELOG.md` (создай файл, если его нет):
   ```markdown
   ## 12.36.7 C3 — YYYY-MM-DD
   - Что изменилось.
   ```
4. Проверь вручную: открыть `index.html` (или через локальный сервер), нет ошибок в консоли, PWA-манифест и service worker подхватываются.
5. Закоммить изменения, поставь аннотированный тег и отправь на GitHub:
   ```powershell
   git add -A
   git commit -m "release: v12.36.7"
   git tag -a v12.36.7 -m "Release v12.36.7 (12.36.7 C3)"
   git push origin main
   git push origin v12.36.7
   ```
6. Создай GitHub Release (заметки — из `CHANGELOG.md`):
   ```powershell
   gh release create v12.36.7 --title "v12.36.7" --notes-file release-notes.md
   ```
   Артефакт-бинарь не требуется (статический сайт). При желании приложи ZIP с файлами панели (`index.html`, `app2.js`, `bootstrap.js`, `cellsChart.js`, `styles.css`, `sw.js`, `manifest.webmanifest`, `favicon.svg`) — тогда в Release будет готовый архив.

## Правила

- Не создавай теги и релизы без запроса пользователя.
- Версия должна совпадать во всех местах (`index.html`, `sw.js`, `CHANGELOG.md`, тег) — расхождения недопустимы.
- Секреты (адреса/логины MQTT и т.п.) в репозиторий не добавлять.
- Не выдумывай протестированные браузеры и устройства; пиши только то, что реально проверено.
