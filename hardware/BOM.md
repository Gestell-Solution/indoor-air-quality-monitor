# 🧾 Bill of Materials

Parts for one monitor unit.

[⬅ Back to main README](../README.md) · [⬅ Hardware](README.md)

> 📝 Part choices are a **proposal**. Prices and suppliers are intentionally not listed.

---

## 📑 Table of Contents

- [Main Parts](#-main-parts)
- [Optional Parts](#-optional-parts)
- [Notes](#-notes)

---

## 🧩 Main Parts

| # | Part | Qty | Notes |
|---|---|---|---|
| 1 | ESP32 DevKit (classic ESP32, with USB) | 1 | Exact board to be confirmed |
| 2 | SCD40 breakout (CO₂, temperature, humidity, I2C) | 1 | Check the breakout's supply range, regulator and level shifting |
| 3 | BME280 breakout (temperature, humidity, pressure, I2C) | 1 | Verify it is a real BME280 (not a BMP280) |
| 4 | OLED display, SSD1306, I2C, 128×64 | 1 | 3.3 V compatible module |
| 5 | Push button | 1 | Page change and snooze |
| 6 | Breadboard or prototype board, jumper wires | 1 set | Short wires for the I2C bus |
| 7 | USB cable and USB power supply | 1 | Supply must provide enough current for the ESP32, Wi-Fi and the CO₂ sensor |

---

## ➕ Optional Parts

| # | Part | Qty | Notes |
|---|---|---|---|
| 8 | Active buzzer, 3.3 V compatible | 1 | Audible alert |
| 9 | NPN small-signal transistor + base resistor | 1 + 1 | Drives the buzzer, so the GPIO is not loaded |
| 10 | Flyback diode | 1 | Only if the buzzer is a magnetic type |
| 11 | I2C pull-up resistors | 2 | Only if no breakout provides pull-ups |
| 12 | Bulk capacitor near the CO₂ sensor supply | 1 | Value per sensor datasheet and breakout design |
| 13 | Vented enclosure | 1 | With separation between the ESP32 and the sensors |
| 14 | Short sensor cable or boom | 1 | To move sensors away from the ESP32 heat |

---

## 📝 Notes

- Quantities are for **one unit**. Add spares for prototyping.
- Keep the combined I2C pull-up value in mind when several breakouts (each with pull-ups) are connected in parallel.
- Part choices can change after bench measurements. Update this file together with [Wiring.md](Wiring.md).
- 💡 A custom PCB is not planned for the first versions.
