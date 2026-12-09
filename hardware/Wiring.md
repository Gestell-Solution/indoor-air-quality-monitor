# 🔧 Wiring Guide

Pin map, connections and bring-up checks.

[⬅ Back to main README](../README.md) · [⬅ Hardware](README.md)

> 📝 Pins are a **proposal**. The final pin map lives in the firmware `config` component. If they differ, `config` wins, and this file must be updated.

---

## 📑 Table of Contents

- [I2C Bus](#-i2c-bus)
- [Pin Map](#-pin-map)
- [Connections](#-connections)
- [Power](#-power)
- [Bring-Up Checks](#-bring-up-checks)

---

## 🚌 I2C Bus

| Device | Typical address | Notes |
|---|---|---|
| SCD40 | 0x62 | Fixed |
| BME280 | 0x76 or 0x77 | Selected by a pin or jumper on the module |
| SSD1306 OLED | 0x3C | Some modules use 0x3D |

Start with a standard bus speed. A faster speed is considered only after the bus is verified stable.

> 💡 **Note:** Many breakouts include pull-up resistors. Several in parallel lower the total resistance. Check the combined value, and remove or disable extra pull-ups if needed.

---

## 📍 Pin Map

> Proposed. Check against your DevKit before wiring.

| Signal | ESP32 pin | Notes |
|---|---|---|
| I2C SDA | GPIO21 | Shared bus |
| I2C SCL | GPIO22 | Shared bus |
| Push button | GPIO27 | Input with pull-up, button to GND |
| Buzzer drive (optional) | GPIO25 | Through an NPN transistor |
| 3V3 / GND | 3V3 / GND | Sensors and OLED supply |

---

## 🔗 Connections

1. Connect SCD40, BME280 and OLED **VCC to 3V3** and **GND to GND**.
2. Connect all three **SDA** pins to GPIO21 and all three **SCL** pins to GPIO22.
3. Set the BME280 address (0x76 or 0x77) and match it in `config`.
4. Connect the push button between GPIO27 and GND.
5. Optional buzzer: GPIO25 → base resistor → NPN base. Emitter to GND. Buzzer between 3V3 and the collector (add a flyback diode for a magnetic buzzer).
6. Keep I2C wires short, and keep the sensor wires away from the ESP32 antenna and regulator.

---

## 🔋 Power

- Power the ESP32 from USB.
- The CO₂ sensor draws **short current pulses**. Make sure the 3V3 rail and the USB supply can deliver them, and follow the sensor datasheet and breakout design for decoupling.
- A weak supply shows up as resets, Wi-Fi drops or sensor read errors, so test with Wi-Fi active.

> ⚠️ **Warning:** Do not connect the device to mains or ventilation equipment. Do not power the 3.3 V I2C devices from 5 V unless the breakout explicitly supports it and level-shifts the bus.

---

## ✅ Bring-Up Checks

Before flashing the full firmware:

| Step | Check |
|---|---|
| 1 | Measure the 3V3 rail with a multimeter |
| 2 | Run an I2C scan and confirm the three expected addresses |
| 3 | Confirm the BME280 reports itself as a BME280 (and has a humidity reading) |
| 4 | Read the SCD40 and confirm it returns data after warm-up |
| 5 | Confirm the OLED displays text |
| 6 | Run with Wi-Fi active and check for resets or read errors |
