# 🔬 Sensors and Measurement

How the sensors are used, and what affects their readings.

[⬅ Back to main README](../README.md)

---

## 📑 Table of Contents

- [Sensor Roles](#-sensor-roles)
- [I2C Bus](#-i2c-bus)
- [SCD40 Usage](#-scd40-usage)
- [BME280 Usage](#-bme280-usage)
- [Pressure Compensation](#-pressure-compensation)
- [Validated Measurement](#-validated-measurement)
- [Cross-Check](#-cross-check)
- [Placement and Self-Heating](#-placement-and-self-heating)

---

## 🧭 Sensor Roles

| Sensor | Provides | Role |
|---|---|---|
| SCD40 | CO₂, temperature, relative humidity | Primary source for CO₂. Primary source for temperature and humidity (configurable). |
| BME280 | Temperature, relative humidity, pressure | Pressure source for compensation, second source for cross-check |

> 📝 The CO₂ sensor sits behind a **generic HAL interface**. SCD40 is the first implementation. Another suitable CO₂ sensor can be added later without changing APP.

> ⚠️ **Warning:** Always consult the manufacturers' datasheets for ranges, timing and accuracy. This project makes **no accuracy claims**. Figures are published only after bench testing.

---

## 🔌 I2C Bus

| Device | Typical address |
|---|---|
| SCD40 | 0x62 |
| BME280 | 0x76 or 0x77 (module-dependent) |
| SSD1306 OLED | 0x3C (module-dependent) |

All three share one bus. Addresses are set in the `config` component. `mcal_i2c` serializes access.

> 💡 **Note:** The bus uses pull-up resistors. Breakout boards often include their own, so check the combined pull-up value when several boards are connected. See [hardware/Wiring.md](../hardware/Wiring.md).

---

## 🌬️ SCD40 Usage

| Topic | Planned approach |
|---|---|
| Measurement mode | Periodic measurement. A low-power periodic mode is an option for later. Periods per datasheet. |
| Data-ready check | The driver checks that new data is available before reading |
| Frame integrity | Sensor data frames carry a CRC, and the driver verifies it |
| Warm-up | Readings are flagged **not valid** until the first measurement after start has been received |
| Automatic self-calibration (ASC) | A configuration option in `config`. It assumes the sensor regularly sees fresh-air conditions. |
| Temperature offset | Configurable, to correct for self-heating in the enclosure |
| Forced recalibration | Not in v1 (needs a known reference concentration) |

> ⚠️ **Warning:** ASC can drift in rooms that are occupied around the clock and never reach outdoor-like CO₂. Decide per site whether to keep it enabled, and record the decision.

> 📝 The SCD40 supports only periodic measurement. Single-shot mode belongs to a different model.

---

## 🌡️ BME280 Usage

| Topic | Planned approach |
|---|---|
| Mode | Forced or normal mode at the sensor period (decided at implementation) |
| Compensation | Calibration data is read from the chip and applied by the driver |
| Identity check | At start, the driver confirms the chip reports itself as a BME280 |

> ⚠️ **Warning:** Many low-cost modules sold as "BME280" are actually BMP280 parts, which have **no humidity sensor**. The identity check catches this and reports a clear error.

---

## 🧭 Pressure Compensation

The CO₂ reading depends on ambient pressure. The BME280 pressure is passed to the SCD40 periodically (not on every sample), so the CO₂ value is compensated for the real site pressure.

If the BME280 is missing or invalid, the CO₂ sensor keeps its last setting (or the default), and the measurement is flagged accordingly.

---

## ✅ Validated Measurement

`app_measurement` merges both sensors into **one sample** with validity flags.

| Field | Meaning |
|---|---|
| CO₂, temperature, humidity, pressure | Values selected from the configured source |
| Validity per value | Valid / warming up / stale / sensor error |
| Sample time | Uptime, plus UTC when available |

A value becomes **stale** if no new data arrives within the expected period plus a margin. Stale or erroring values are never shown or published as if they were good.

---

## ⚖️ Cross-Check

Temperature and humidity come from two sensors, so they can be compared.

| Rule | Behavior |
|---|---|
| Difference within a configured band | Normal |
| Difference outside the band for a configured time | `SENSOR_MISMATCH` warning (not an alert) |

The band is **not fixed yet**. It is chosen after bench comparison with a reference instrument. A mismatch usually points to placement or self-heating, not to a failed sensor.

---

## 🏠 Placement and Self-Heating

- Electronics (ESP32, regulator) warm the enclosure, which biases temperature and humidity readings. Keep sensors away from heat sources, or isolate them thermally.
- Keep sensors away from direct breath, windows, doors, vents and direct sun, so readings reflect the room.
- Allow free airflow through the enclosure.
- Use the temperature offset setting to correct a stable bias, once measured.

Details: [hardware/README.md](../hardware/README.md)
