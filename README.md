<div align="center">

# 🔋 LiFePO4 MQTT Dashboard

**Веб-интерфейс для мониторинга LiFePO4 BMS через MQTT · PWA · тёмная мобильная тема**

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-ready-5A0FC8?style=flat-square&logo=pwa&logoColor=white)
![No build](https://img.shields.io/badge/build-none-2ea44f?style=flat-square)

</div>

---

## ✨ Возможности

- **Батарея целиком** — напряжение, ток, SOC, оставшееся время, статус заряда/разряда.
- **Банки (ячейки)** — напряжения отдельных ячеек и график их истории (`cellsChart.js`).
- **Управление MOSFET** — индикация и переключение ключей заряда/разряда.
- **Настройки MQTT** — подключение к брокеру, выбор режима работы, публикация команд.
- **PWA** — устанавливается как приложение на телефон, работает через service worker.
- **OTA-обновление** — отдельная страница [`firmware_updater.html`](firmware_updater.html) для загрузки прошивки.

---

## 🚀 Запуск

Сборка не требуется — это статические HTML/CSS/JS.

1. Склонируйте репозиторий или скачайте файлы.
2. Откройте `index.html` в браузере (или раздайте папку любым статическим сервером).
3. В настройках укажите адрес MQTT-брокера и топики.

> Для установки как приложения (PWA) и работы service worker откройте дашборд по `http://localhost` или `https://`.

---

## 🗂️ Структура

| Файл | Назначение |
|---|---|
| `index.html` | Основной интерфейс дашборда |
| `styles.css` | Тёмная мобильная тема |
| `bootstrap.js` | Инициализация приложения |
| `app2.js` | Логика MQTT, телеметрия, публикация команд |
| `cellsChart.js` | График напряжений банок |
| `firmware_updater.html` | Страница OTA-обновления прошивки |
| `manifest.webmanifest`, `sw.js`, `favicon.svg` | PWA: манифест, service worker, иконка |

---

## 📡 Как это работает

```
BMS / ESP32  ──MQTT──▶  брокер  ──MQTT──▶  LiFePO4 MQTT Dashboard
     ▲                                              │
     └──────────────── команды / уставки ◀──────────┘
```

Дашборд подписывается на топики телеметрии и отображает данные в реальном времени; команды управления публикуются обратно в MQTT.


## История изменений

Подтверждённые изменения проекта фиксируются в [CHANGELOG.md](CHANGELOG.md). История до создания журнала не реконструируется.
