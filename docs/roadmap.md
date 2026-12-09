# 🗺️ Roadmap

Planned stages and future ideas.

[⬅ Back to main README](../README.md)

> 📝 Stages are planning aids, not commitments. Status values: 📝 Planned · 🔄 In progress · ✅ Done

---

## 📑 Table of Contents

- [Stages](#-stages)
- [Future Ideas](#-future-ideas)

---

## 🪜 Stages

| Stage | Focus | Content | Status |
|---|---|---|---|
| v0.1 | Foundation | Repository structure, documentation, layer layout, test layout | 🔄 |
| v0.2 | Sensors | Both sensors on the bench, validated measurement, first unit tests | 📝 |
| v0.3 | Behavior | CO₂ levels, alerts, OLED, button, buzzer | 📝 |
| v0.4 | History | Multi-resolution history and OLED trend | 📝 |
| v0.5 | Connectivity | Wi-Fi manager, MQTT telemetry, state, alerts, Last Will | 📝 |
| v0.6 | Dashboard | Live view, multi-room overview, demo mode | 📝 |
| v1.0 | Core release | Tested core with documented measurements against a reference, and test conditions | 📝 |

---

## 💭 Future Ideas

| Idea | Note |
|---|---|
| Home Assistant discovery messages | Easier integration for building and home setups |
| Broker-side storage and charts | For example a time-series database with a dashboard tool, for long-term history |
| Offline alert buffering | Keep alerts while Wi-Fi is down |
| Remote commands | Snooze, threshold changes, history request |
| Additional sensors | Particulate matter, VOC, light, noise |
| Alternative CO₂ sensors | Through the generic HAL interface |
| Passive buzzer with tones | Needs PWM output |
| BACnet / Modbus gateway | For building-automation integration, as a separate component or gateway |
| Custom PCB and enclosure | With thermal isolation for the sensors |
| Service layer | Decide whether Wi-Fi / MQTT / storage deserve a layer between HAL and APP |
| OTA updates | Firmware update over Wi-Fi |
