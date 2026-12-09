# 🔌 Hardware

Hardware overview for the **Indoor Air Quality Monitor**.

[⬅ Back to main README](../README.md)

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Block Diagram](#-block-diagram)
- [Files](#-files)
- [Design Principles](#-design-principles)
- [Placement and Enclosure](#-placement-and-enclosure)

---

## 📌 Overview

The hardware is deliberately small: an ESP32 DevKit, an **SCD40** CO₂ / temperature / humidity sensor, a **BME280** temperature / humidity / pressure sensor, an I2C **OLED**, a push button and an optional buzzer.

All three I2C devices share one bus. The device is powered from USB.

---

## 🧱 Block Diagram

```text
                      USB 5 V
                         │
                  ┌──────┴───────┐
                  │    ESP32     │
                  │   DevKit     │
                  └──┬───┬───┬───┘
                     │   │   │
        I2C (SDA/SCL)│   │   │ GPIO            GPIO
     ┌───────────────┤   │   └──────► Button     └──► Buzzer (optional,
     │               │   │                             via transistor)
   SCD40          BME280 OLED
   (0x62)       (0x76/77) (0x3C)
```

---

## 📂 Files

| File | Content |
|---|---|
| [BOM.md](BOM.md) | Bill of materials |
| [Wiring.md](Wiring.md) | Pin map, connections, bring-up checks |

---

## 📏 Design Principles

- **One I2C bus** for SCD40, BME280 and OLED. Addresses do not collide.
- **3.3 V logic** everywhere. Breakout boards are checked for their logic and supply levels.
- **Stable supply.** The CO₂ sensor draws short current pulses, so the supply and decoupling follow the sensor datasheet and the breakout design.
- **Thermal separation.** Sensors are kept away from the ESP32 and regulator heat.
- **Real parts only.** The BME280 module is verified (cheap modules can be BMP280 parts without humidity).

> ⚠️ **Warning:** USB power only. Do not connect the device to mains or to ventilation equipment.

---

## 🏠 Placement and Enclosure

| Topic | Guidance |
|---|---|
| Sensor position | Away from the ESP32 and regulator, ideally on a short cable or a separated area of the board |
| Airflow | Vents in the enclosure, with free air path to both sensors |
| Heat | No heat sources under or next to the sensors. Thermal slots between the ESP32 and the sensors help. |
| Room placement | Breathing height, away from windows, doors, vents and direct sun |
| Breath | Not directly in front of where people stand or sit |

> 💡 **Note:** Placement effects are measured and recorded during bench tests (see [testing plan](../docs/testing-plan.md)), and the temperature offset is set from those results.
