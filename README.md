<div align="center">

# 🌬️ Indoor Air Quality Monitor

**An ESP32 device that measures CO₂, temperature and humidity in enclosed spaces, raises threshold alerts, keeps a data history and publishes everything over MQTT.**

![ESP-IDF](https://img.shields.io/badge/ESP--IDF-5.x-red)
![Target](https://img.shields.io/badge/Target-ESP32-blue)
![Language](https://img.shields.io/badge/Language-C-informational)
![Protocol](https://img.shields.io/badge/Protocol-MQTT-purple)
![Status](https://img.shields.io/badge/Status-Concept%20%2F%20Planning-orange)
![License](https://img.shields.io/badge/License-Proprietary-lightgrey)

*A Gestell — Professional Embedded Solutions project*

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Scope](#-scope)
- [Features](#-features)
- [Architecture](#-architecture)
- [Hardware](#-hardware)
- [MQTT Events](#-mqtt-events)
- [Repository Structure](#-repository-structure)
- [Testing](#-testing)
- [Getting Started](#-getting-started)
- [Roadmap](#-roadmap)
- [Target Users](#-target-users)
- [Safety Notice](#-safety-notice)
- [Team](#-team)
- [License](#-license)

---

## 📌 Overview

Poorly ventilated rooms are hard to judge by feel. A CO₂ reading is a practical indicator of how well a room is being ventilated, and temperature and humidity describe how comfortable it is.

This device reads a **CO₂ sensor (SCD40)** and an **environment sensor (BME280)**, shows the values on an **OLED**, evaluates configurable **thresholds**, keeps a **local history**, and publishes measurements and alerts over **MQTT**, so it can feed dashboards and smart-building systems. An optional **buzzer** gives an audible alert.

> 💡 **Note:** The BME280 also provides barometric pressure, which can be fed to the SCD40 for pressure compensation, and gives a second temperature / humidity source for cross-checking.

---

## 🎯 Scope

This project is a **core** (a foundation for firmware demos and pilots), not a finished product.

| ✅ In scope | ❌ Out of scope |
|---|---|
| CO₂, temperature, humidity (and pressure) measurement | A certified or calibrated measurement instrument |
| Air-quality level classification and threshold alerts | Health, medical or regulatory-compliance claims |
| Optional buzzer, OLED and button | A gas, smoke or carbon monoxide safety alarm |
| On-device multi-resolution data history | Ventilation / HVAC control |
| Wi-Fi + MQTT publishing | Building-automation protocols (BACnet, Modbus) in v1 |
| Web dashboard (single room and multi-room view) | Long-term database storage and analytics |

> ⚠️ **Warning:** No accuracy, response-time or compliance figures are claimed. Any such figure appears only after real bench testing against a reference, with its test conditions.

Details: [docs/safety-and-scope.md](docs/safety-and-scope.md)

---

## ✨ Features

| Feature | Description | Status |
|---|---|---|
| CO₂ monitoring | SCD40 readings in ppm, with warm-up and validity handling | 📝 Planned |
| Temperature and humidity | From the SCD40 and the BME280, with cross-check | 📝 Planned |
| Pressure compensation | BME280 pressure passed to the CO₂ sensor | 📝 Planned |
| Air-quality levels | Good / Moderate / Poor from configurable CO₂ limits | 📝 Planned |
| Threshold alerts | Per-metric alerts with hysteresis, minimum duration and snooze | 📝 Planned |
| Data history | On-device history at two resolutions, with trend view on the OLED | 📝 Planned |
| OLED display | Live values, level, trend, link status | 📝 Planned |
| Buzzer (optional) | Audible alert with snooze | 📝 Planned |
| MQTT | Telemetry, state, alerts, device info | 📝 Planned |
| Dashboard | Live room view and multi-room overview | 📝 Planned |

Rules and levels: [docs/air-quality-rules.md](docs/air-quality-rules.md)

---

## 🏗️ Architecture

```text
   ┌──────────┐   ┌──────────┐
   │  SCD40   │   │  BME280  │       shared I2C bus
   │  (CO₂)   │   │ (T/RH/P) │──┐
   └────┬─────┘   └────┬─────┘  │
        └───────┬──────┘        │
                │ I2C           │
                ▼               │
   ┌───────────────────────────────────────────┐
   │  ESP32  (ESP-IDF, C)                      │
   │                                           │
   │   main ──► APP ──► HAL ──► MCAL ──► IDF   │◄── OLED (I2C)
   │                                           │◄── Button
   └───────────────────┬───────────────────────┘──► Buzzer (optional)
                       │ Wi-Fi / MQTT
                       ▼
                ┌─────────────┐        ┌───────────┐
                │ MQTT Broker │ ─────► │ Dashboard │
                └─────────────┘        └───────────┘
```

The firmware is layered (**MCAL / HAL / APP**), and each layer is an ESP-IDF component, so the build system enforces the dependency direction. The APP layer never includes ESP-IDF headers, which keeps it testable on a PC. Sensors sit behind generic HAL interfaces, so the SCD40 can be replaced by another CO₂ sensor without touching APP.

Details: [docs/architecture.md](docs/architecture.md)

---

## 🔌 Hardware

| Part | Purpose |
|---|---|
| ESP32 DevKit | Main controller |
| SCD40 (CO₂, temperature, humidity) | Primary air-quality sensor, I2C |
| BME280 (temperature, humidity, pressure) | Secondary sensor and pressure source, I2C |
| SSD1306 OLED (I2C) | Local display |
| Push button | Page change and alert snooze |
| Buzzer (optional) | Audible alert |

Bill of materials, wiring and sensor placement: [hardware/](hardware/README.md)

---

## 📡 MQTT Events

| Topic (relative) | Purpose |
|---|---|
| `status` | Device online / offline |
| `info` | Device name, zone, firmware version, sensors present |
| `state` | Current air-quality level and sensor health |
| `telemetry` | Periodic measurements |
| `alert` | Alert entered / cleared, warnings |

Topic layout, payload fields and QoS: [docs/mqtt-topics.md](docs/mqtt-topics.md)

---

## 🗂️ Repository Structure

```text
indoor-air-quality-monitor/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── .gitignore  .gitattributes  .editorconfig
├── .github/
│   ├── ISSUE_TEMPLATE/
│   └── PULL_REQUEST_TEMPLATE.md
├── firmware/
│   ├── Src/            ESP-IDF project (main + layered components)
│   └── Test/           unit (PC) / mocks / on_target
├── dashboard/          Web dashboard (MQTT over WebSockets)
├── hardware/           BOM + Wiring + placement notes
└── docs/               Architecture, sensors, rules, history, MQTT, testing, safety, guide, roadmap
```

| Folder | README |
|---|---|
| Firmware | [firmware/README.md](firmware/README.md) |
| Dashboard | [dashboard/README.md](dashboard/README.md) |
| Hardware | [hardware/README.md](hardware/README.md) |
| Documentation | [docs/README.md](docs/README.md) |

---

## 🧪 Testing

| Level | Where | Tooling |
|---|---|---|
| Unit | PC | Unity, with mocks for the HAL layer |
| On-target | ESP32 + bench | Reference CO₂ meter and thermo-hygrometer, serial log, MQTT client |

Plan: [docs/testing-plan.md](docs/testing-plan.md)

---

## 🚀 Getting Started

> 📝 The firmware is not implemented yet. This section describes the intended workflow.

1. Install ESP-IDF 5.x (exact version to be pinned at implementation) following the official Espressif guide.
2. Copy the secrets example file in the `config` component and fill in Wi-Fi and broker settings. The real file is git-ignored.
3. Set the device name and zone in the `config` component.
4. Build the ESP-IDF project in `firmware/Src` and flash it with the standard ESP-IDF workflow.
5. Assemble the sensors, OLED and button per [hardware/Wiring.md](hardware/Wiring.md), and follow the placement notes.
6. Point the dashboard at your MQTT broker's WebSocket endpoint.

Full usage: [docs/user-guide.md](docs/user-guide.md)

---

## 🗺️ Roadmap

| Stage | Focus |
|---|---|
| v0.1 | Project structure and documentation |
| v0.2 | Sensors on the bench, measurement pipeline |
| v0.3 | Levels, alerts, OLED, buzzer, button |
| v0.4 | Data history |
| v0.5 | Wi-Fi + MQTT |
| v0.6 | Dashboard |

Full roadmap: [docs/roadmap.md](docs/roadmap.md)

---

## 👔 Target Users

| Segment | Typical need |
|---|---|
| Offices | See when meeting rooms and open spaces need ventilation |
| Schools | Room-by-room visibility of air quality during lessons |
| Building management companies | A fleet of rooms reporting to one place |
| Smart-building systems | A simple MQTT source for an existing platform |

> 💡 **Note:** This is a demonstration core for such conversations. It is not a certified product, and pilots would need their own validation.

---

## ⚠️ Safety Notice

- This device is **not** a smoke, gas or carbon monoxide alarm, and must not be used as one.
- CO₂ readings indicate ventilation, not health risk. The device gives no medical advice.
- Powered from USB (5 V) only. Do not connect it to mains or to ventilation equipment.

Details: [docs/safety-and-scope.md](docs/safety-and-scope.md)

---

## 👥 Team

| Name | Role |
|---|---|
| Hesham | Maintainer, Embedded Systems |
| Gestell | Professional Embedded Solutions |

---

## 📄 License

Proprietary. Copyright © 2026 Gestell. All rights reserved. See [LICENSE](LICENSE).
