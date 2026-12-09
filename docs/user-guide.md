# 📖 User Guide

Setting up and using the monitor.

[⬅ Back to main README](../README.md)

> 📝 The firmware is not implemented yet. This guide describes the **planned** behavior and will be updated as features are completed.

---

## 📑 Table of Contents

- [What You Need](#-what-you-need)
- [Setup](#-setup)
- [Placement](#-placement)
- [OLED Pages](#-oled-pages)
- [Button](#-button)
- [Buzzer](#-buzzer)
- [Viewing Data](#-viewing-data)
- [Troubleshooting](#-troubleshooting)

---

## 🧰 What You Need

- Assembled hardware: [hardware/Wiring.md](../hardware/Wiring.md)
- A Wi-Fi network and an MQTT broker (with a WebSocket listener for the dashboard)
- ESP-IDF 5.x on a development machine

---

## ⚙️ Setup

1. Assemble the sensors, OLED, button and optional buzzer as described in the wiring guide.
2. Copy the secrets example file in the `config` component, rename it, and fill in Wi-Fi and broker details.
3. Set a unique device name and a zone (room) name in the `config` component.
4. Review the thresholds in `config` and adapt them to your site.
5. Build and flash the firmware with the standard ESP-IDF workflow.
6. Open the dashboard and point it to the broker's WebSocket endpoint.

---

## 📍 Placement

- Mount at breathing height, away from windows, doors, vents and direct sun.
- Do not place it where people breathe directly onto it.
- Keep the sensor area away from warm electronics and allow airflow.
- Give the device a few minutes after power-on before trusting the readings (warm-up).

---

## 🖥️ OLED Pages

| Page | Content |
|---|---|
| 1 — Live | CO₂ value, level (Good / Moderate / Poor), temperature, humidity |
| 2 — Trend | CO₂ trend from the short history, gaps shown as gaps |
| 3 — Alerts | Active alerts and sensor health |
| 4 — Link | Wi-Fi, MQTT status, device name and zone |

---

## 🔘 Button

| Action | Result |
|---|---|
| Short press | Next page |
| Short press while the buzzer is sounding | Snooze the buzzer |

---

## 🔔 Buzzer

Optional. Sounds short beeps on a CO₂ alert or a sensor fault. A button press snoozes it. The visual alert and MQTT alert stay active during snooze.

---

## 📬 Viewing Data

- **Dashboard:** live room view, trends, alerts, and a multi-room overview.
- **Any MQTT client:** subscribe to the base topic from [mqtt-topics.md](mqtt-topics.md).

> 💡 **Note:** The dashboard has a demo mode that replays sample data. Demo values are illustrative and are labeled "DEMO DATA".

---

## 🔍 Troubleshooting

| Symptom | Things to check |
|---|---|
| CO₂ shows "warming up" | Wait for the first valid measurement |
| No CO₂ value at all | SCD40 wiring, address in `config`, sensor power |
| No humidity value | BME280 module may actually be a BMP280 (no humidity) |
| Temperature reads high | Self-heating from the enclosure, sensor too close to the ESP32 |
| OLED blank | I2C wiring, display address in `config` |
| No MQTT data | Wi-Fi settings, broker address, broker credentials |
| Dashboard empty | WebSocket listener, topic prefix, device name |
