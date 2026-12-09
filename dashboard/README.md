# 🖥️ Dashboard

Live web dashboard for the **Indoor Air Quality Monitor**.

[⬅ Back to main README](../README.md)

> 📝 Planned. Not implemented yet.

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Views](#-views)
- [Data Source](#-data-source)
- [Demo Mode](#-demo-mode)
- [Design Notes](#-design-notes)

---

## 📌 Overview

A lightweight, static web page that subscribes to the monitor's MQTT topics and shows air-quality data in real time, for one room or for many.

---

## 🧭 Views

| View | Content |
|---|---|
| Room | CO₂, temperature, humidity, pressure, current level, active alerts |
| Trends | Recent values as charts, built from live telemetry (and from history when available) |
| Alerts | Alert entries and clears with time, code and value |
| Rooms overview | One tile per device with zone name, level and last update, from retained `state` messages |
| Device | Online / offline, firmware version, sensors present |

---

## 📡 Data Source

- MQTT over **WebSockets** (the broker needs a WebSocket listener).
- Topic layout and payload fields: [docs/mqtt-topics.md](../docs/mqtt-topics.md).
- Broker address and a read-only account are set in a local settings file that is **not committed**.

---

## 🎭 Demo Mode

Without a broker, the dashboard can replay sample data from several fake rooms.

> ⚠️ **Warning:** Demo values are **illustrative, not measurements**. The dashboard shows a clear "DEMO DATA" label whenever demo mode is active.

---

## 📝 Design Notes

- Static HTML, CSS and JavaScript. No back-end service of its own.
- Missing or invalid values are shown as "no data", never as zero.
- Framework and MQTT library are not decided yet.
- No account system. Long-term storage is out of scope (see the [roadmap](../docs/roadmap.md)).
