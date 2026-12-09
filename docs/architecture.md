# 🏗️ Architecture

How the firmware is organized, and why.

[⬅ Back to main README](../README.md)

---

## 📑 Table of Contents

- [Goals](#-goals)
- [System Overview](#-system-overview)
- [Layers](#-layers)
- [Dependency Rules](#-dependency-rules)
- [Components](#-components)
- [Data Flow](#-data-flow)
- [Task Model](#-task-model)
- [Open Decisions](#-open-decisions)

---

## 🎯 Goals

- Keep the **application logic independent of ESP-IDF**, so it can be unit-tested on a PC.
- Let the **build system enforce** the layering, not just code review.
- Keep **all pins and tunables (including thresholds)** in one place: the `config` component.
- Put sensors behind **generic HAL interfaces**, so a different CO₂ sensor can be used without changing APP.

---

## 🧭 System Overview

```text
 SCD40 ──┐
         ├─ I2C ──► firmware ──┬──► OLED (same I2C bus)
 BME280 ─┘                     ├──► Buzzer (optional)
 Button ───────────────────────┤
                               └──► Wi-Fi ──► MQTT broker ──► Dashboard
```

---

## 🧱 Layers

```text
 ┌──────────────────────────────────────────────┐
 │ main        composition root, RTOS tasks     │
 ├──────────────────────────────────────────────┤
 │ APP         measurement, levels, alerts,     │
 │             history, telemetry, UI content   │
 ├──────────────────────────────────────────────┤
 │ HAL         CO₂ sensor, environment sensor,  │
 │             display, buzzer, button, Wi-Fi,  │
 │             MQTT client, clock               │
 ├──────────────────────────────────────────────┤
 │ MCAL        thin wrappers over ESP-IDF       │
 │             drivers (I2C, GPIO, Wi-Fi, ...)  │
 ├──────────────────────────────────────────────┤
 │ ESP-IDF                                      │
 └──────────────────────────────────────────────┘
```

| Layer | Role | May use |
|---|---|---|
| `main` | Initializes the system, creates RTOS tasks, calls APP cyclic functions | APP, `config`, ESP-IDF (RTOS only) |
| APP | Application logic. No ESP-IDF includes | HAL, `config` |
| HAL | Hardware-facing services (sensors, display, network client) | MCAL, `config` |
| MCAL | Microcontroller abstraction over ESP-IDF drivers | ESP-IDF, `config` |

---

## 📏 Dependency Rules

1. Dependencies point **downward only**: `main → APP → HAL → MCAL → ESP-IDF`.
2. **APP never includes ESP-IDF headers.** Anything it needs from the platform comes through HAL.
3. A lower layer reports upward through **callbacks** (registered by the upper layer). Callbacks must be short and non-blocking.
4. Cross-task hand-off (RTOS queues) is owned by `main`, so APP stays OS-independent.
5. Pins and tunable constants live **only** in the `config` component.
6. Each layer is an **ESP-IDF component**, and its allowed dependencies are declared with `REQUIRES`, so a forbidden include fails the build.
7. The I2C bus is **shared** by several HAL drivers. Bus locking is handled inside `mcal_i2c`, so HAL drivers never coordinate with each other.

> ⚠️ **Warning:** A dependency not listed in the component table below is a layering violation, not a convenience.

---

## 🧩 Components

All components live in `firmware/Src/components/`. Overview: [firmware/Src/components/README.md](../firmware/Src/components/README.md)

| Layer | Component | Responsibility | Allowed dependencies |
|---|---|---|---|
| Config | `config` | Pin map, thresholds, timings, topic prefix, device name and zone, secrets template | none |
| MCAL | `mcal_i2c` | Shared I2C master bus with locking | `config`, ESP-IDF |
| MCAL | `mcal_gpio` | Digital input / output | `config`, ESP-IDF |
| MCAL | `mcal_wifi` | Wi-Fi station start, connect, events | `config`, ESP-IDF |
| MCAL | `mcal_mqtt` | MQTT client wrapper | `config`, ESP-IDF |
| MCAL | `mcal_nvs` | Non-volatile key-value storage | ESP-IDF |
| MCAL | `mcal_time` | Monotonic time and optional wall-clock sync | `config`, ESP-IDF |
| HAL | `hal_co2_sensor` | Generic CO₂ sensor interface, SCD40 first implementation | `mcal_i2c`, `mcal_time`, `config` |
| HAL | `hal_env_sensor` | Generic temperature / humidity / pressure interface, BME280 implementation | `mcal_i2c`, `config` |
| HAL | `hal_display` | SSD1306 OLED driver and text / graphics primitives | `mcal_i2c`, `config` |
| HAL | `hal_buzzer` | Buzzer on / off and beep patterns | `mcal_gpio`, `config` |
| HAL | `hal_user_button` | Debounced button events | `mcal_gpio`, `mcal_time`, `config` |
| HAL | `hal_wifi_manager` | Connect, reconnect, link-status callbacks | `mcal_wifi`, `config` |
| HAL | `hal_mqtt_client` | Publish, last-will, reconnect, status callbacks | `mcal_mqtt`, `config` |
| HAL | `hal_clock` | Uptime and optional UTC time | `mcal_time` |
| HAL | `hal_storage` | Persisted settings and optional history snapshot | `mcal_nvs` |
| APP | `app_types` | Shared domain types (header-only) | none |
| APP | `app_measurement` | Combines sensor readings into one validated measurement (warm-up, staleness, cross-check) | `hal_co2_sensor`, `hal_env_sensor`, `hal_clock`, `app_types`, `config` |
| APP | `app_air_quality` | CO₂ level classification and comfort evaluation | `app_types`, `config` |
| APP | `app_alert` | Threshold alerts with hysteresis, minimum duration, snooze | `hal_clock`, `app_types`, `config` |
| APP | `app_history` | Multi-resolution history buckets and trend data | `hal_clock`, `app_types`, `config` |
| APP | `app_telemetry` | Builds MQTT messages and publishes them | `hal_mqtt_client`, `hal_clock`, `app_types`, `config` |
| APP | `app_ui` | OLED pages, buzzer and button behavior | `hal_display`, `hal_buzzer`, `hal_user_button`, `app_types`, `config` |
| APP | `app_core` | Orchestrates the APP modules | all `app_*`, `hal_wifi_manager`, `hal_storage` |

> 💡 **Note:** `app_air_quality`, `app_alert` and `app_history` take plain measurement data and do not depend on any HAL component. They are the easiest to unit-test.

> 💡 **Note:** `app_telemetry` builds its payloads with a small serializer of its own, so the APP layer does not need an ESP-IDF JSON component.

---

## 🔄 Data Flow

```text
 hal_co2_sensor ─┐
                 ├─► app_measurement ──► app_core ──┬─► app_air_quality
 hal_env_sensor ─┘   (validated sample)             ├─► app_alert ──► app_ui ──► display / buzzer
          ▲                                         ├─► app_history
          └── ambient pressure (from app_core)      └─► app_telemetry ──► MQTT
```

Link status (Wi-Fi / MQTT) travels the other way: HAL callbacks → `app_core` → `app_ui` and `app_telemetry`.

---

## ⏱️ Task Model

> 📝 Proposed. To be confirmed during implementation.

| Task | Period | Work |
|---|---|---|
| Sensor task | Sensor measurement period (SCD40 periodic mode, see sensors document) | Read sensors, build a validated sample, run levels, alerts and history |
| UI task | Low rate | Refresh OLED, buzzer patterns, handle button events |
| Network task | Event-driven | Wi-Fi / MQTT lifecycle, drain the outbound message queue |

---

## ❓ Open Decisions

| Topic | Status |
|---|---|
| Separate **Service** layer (Wi-Fi / MQTT / storage) between HAL and APP | Not decided. For now Wi-Fi and MQTT sit in HAL. |
| History persistence in flash (and which storage mechanism) | Open. See [data-history.md](data-history.md). |
| Exact ESP-IDF version | To be pinned at implementation |
| Passive buzzer (tone via PWM) support | Not in v1 |
