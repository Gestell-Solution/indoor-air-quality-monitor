# 🧠 Firmware

ESP-IDF firmware for the **Indoor Air Quality Monitor**.

[⬅ Back to main README](../README.md)

> 📝 Structure only. No firmware is implemented yet.

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Folder Layout](#-folder-layout)
- [Layer Rules](#-layer-rules)
- [Toolchain](#-toolchain)
- [Configuration and Secrets](#-configuration-and-secrets)

---

## 📌 Overview

The firmware reads the CO₂ and environment sensors, builds a validated measurement, classifies the air-quality level, raises threshold alerts, keeps a multi-resolution history, drives the OLED and buzzer, and publishes data over MQTT.

It is written in **C on ESP-IDF** and split into `Src/` (the ESP-IDF project) and `Test/` (PC unit tests, mocks and on-target tests).

---

## 🗂️ Folder Layout

```text
firmware/
├── Src/                    ESP-IDF project
│   ├── main/               composition root
│   └── components/         config, MCAL, HAL, APP
└── Test/
    ├── unit/               PC tests (Unity)
    ├── mocks/              HAL mocks for PC tests
    └── on_target/          tests that run on the ESP32
```

| Folder | README |
|---|---|
| Project root | [Src/README.md](Src/README.md) |
| Main | [Src/main/README.md](Src/main/README.md) |
| Components | [Src/components/README.md](Src/components/README.md) |
| Tests | [Test/README.md](Test/README.md) |

---

## 📏 Layer Rules

`main → APP → HAL → MCAL → ESP-IDF`

- Dependencies point downward only.
- APP never includes ESP-IDF headers.
- Lower layers report upward through callbacks.
- Pins and tunables (including thresholds) live only in the `config` component.
- Layers are ESP-IDF components with declared dependencies, so the build rejects violations.

Full details: [docs/architecture.md](../docs/architecture.md)

---

## 🧰 Toolchain

| Item | Choice |
|---|---|
| Framework | ESP-IDF 5.x (exact version to be pinned) |
| Language | C |
| Target | ESP32 |
| Unit tests | Unity on PC |

---

## 🔐 Configuration and Secrets

- Pin map, thresholds, timings, device name and zone: `config` component (committed).
- Wi-Fi and broker credentials: a secrets header created from the example file. The real file is **git-ignored**.

> ⚠️ **Warning:** Never commit real credentials.
