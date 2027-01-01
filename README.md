![Умное освещение](docs/cover.svg)

# Умное освещение

Управление лентой WS2812B с ESP32. Световые сцены, датчики и сетевые команды через MQTT и HTTP.

[Исходный код](src/main.cpp) · [Скачать ZIP](https://github.com/nikita8334750/esp32-smart-led/archive/refs/heads/main.zip) · [Каталог проектов](https://github.com/nikita8334750/project-lab)

[![CI](https://github.com/nikita8334750/esp32-smart-led/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/nikita8334750/esp32-smart-led/actions/workflows/ci.yml) · [MIT](LICENSE) · [Релизы](https://github.com/nikita8334750/esp32-smart-led/releases)

## Как это работает

```mermaid
flowchart LR
    A["Команда MQTT"] --> B["контроллер"] --> C["выбор сцены"] --> D["FastLED"]
```

Сборка использует шаблон настроек. Проверку датчиков, питания и цвета светодиодов выполняют отдельно на плате.

## Подготовка контроллера

Сборка [esp32dev](platformio.ini) использует Arduino и FastLED. Сначала проверьте параметры своей платы в [config.h](include/config.h).

1. Скопируйте [secrets.example.h](secrets.example.h) в `include/secrets.h` и заполните параметры Wi-Fi.
2. Укажите GPIO, число светодиодов и ограничение тока. Проверьте адрес брокера и базовую тему MQTT.
3. В терминале PlatformIO выполните `pio run`. После успешной сборки подключите плату и выполните `pio run -t upload`.
4. Откройте последовательный монитор командой `pio device monitor` со скоростью 115200 бод.

## Управление

Приоритет команд от высшего к низшему — оповещение, ручное управление, автоматизация, настройки по умолчанию.

## Сцены
1. Off
2. Warm solid (2700K emulation)
3. Cool solid
4. Gradient
5. Fire
6. Rainbow slow
+ `NIGHT_LOW` служебная сцена автоматизации.

## ALERT режимы
- `doorbell` — 3 белых вспышки
- `timer` — оранжевая пульсация 10 сек
- `call` — breathing blue

## MQTT API
Base topic: `led/room1`

### Subscribe/Publish
- `led/room1/set` (input JSON)
- `led/room1/state` (retained JSON)
- `led/room1/availability` (`online/offline`, retained LWT)

### Пример команды
```bash
mosquitto_pub -h 192.168.1.10 -p 1883 -t led/room1/set -m '{"power":true,"scene":5,"brightness":120,"transition_ms":1200}'
```

Alert через MQTT:
```bash
mosquitto_pub -h 192.168.1.10 -p 1883 -t led/room1/set -m '{"alert":"doorbell"}'
```

## HTTP API
- `GET /state`
- `POST /state`
- `POST /alert`

Примеры:
```bash
curl http://<device-ip>/state
curl -X POST http://<device-ip>/state -H 'Content-Type: application/json' -d '{"power":true,"scene":3,"brightness":90}'
curl -X POST http://<device-ip>/alert -H 'Content-Type: application/json' -d '{"alert":"timer"}'
```

## Автоматизации (дефолт)
- Night mode: `23:00-07:00`, ограничение яркости до 20%.
- Motion ночью: если темно + движение => warm low-light на 60 сек.
- Circadian: днем холоднее, вечером теплее.
- DND: ночью блокируются «агрессивные» эффекты (fire -> soft fallback).

## Кнопка
- Short press: toggle on/off
- Double press: next scene
- Long hold: dim up/down (ping-pong)

## Нюансы и как изменить
- Сейчас драйвер FastLED в `LedEngine::begin()` сконфигурирован как `WS2812B`. Для `SK6812` или `APA102` замените шаблон `FastLED.addLeds<...>` (и укажите clock pin для APA102).
- Порог темноты LDR (`LDR_DARK_THRESHOLD`) зависит от делителя — откалибруйте под свою схему.
