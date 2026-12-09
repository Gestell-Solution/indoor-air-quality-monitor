# 🧪 Testing Plan

How the project will be verified.

[⬅ Back to main README](../README.md)

---

## 📑 Table of Contents

- [Principles](#-principles)
- [Test Levels](#-test-levels)
- [Unit Test Cases](#-unit-test-cases)
- [On-Target Test Cases](#-on-target-test-cases)
- [Acceptance Approach](#-acceptance-approach)

---

## 📏 Principles

- Application logic is tested on a **PC** with Unity, using mocks for the HAL layer.
- Sensor behavior is tested on the **real board**, compared against **reference instruments** where available.
- **No accuracy or response-time figure is published before it is measured**, and every figure is recorded with its test conditions (room, placement, enclosure, supply, duration).
- Status values: 📝 Planned · 🔄 In progress · ✅ Passed · ❌ Failed

---

## 🪜 Test Levels

| Level | Where | Scope | Folder |
|---|---|---|---|
| Unit | PC | APP modules in isolation | `firmware/Test/unit/` |
| Integration (host) | PC | APP modules with HAL mocks | `firmware/Test/unit/` + `mocks/` |
| On-target | ESP32 + bench | Sensors, OLED, buzzer, Wi-Fi, MQTT, long-run | `firmware/Test/on_target/` |
| Dashboard | Browser + broker | Live display, multi-room view, demo mode | `dashboard/` |

---

## 🔬 Unit Test Cases

| ID | Module | Test | Status |
|---|---|---|---|
| UT-01 | `app_measurement` | Values are flagged not valid during warm-up | 📝 |
| UT-02 | `app_measurement` | Values become stale when new data stops arriving | 📝 |
| UT-03 | `app_measurement` | Source selection works when one sensor is missing | 📝 |
| UT-04 | `app_measurement` | Cross-check raises a mismatch only after the configured time | 📝 |
| UT-05 | `app_air_quality` | Each CO₂ range maps to the expected level | 📝 |
| UT-06 | `app_air_quality` | Hysteresis prevents level flicker at boundaries | 📝 |
| UT-07 | `app_air_quality` | No valid CO₂ gives Unknown | 📝 |
| UT-08 | `app_alert` | Alert is raised only after the minimum duration | 📝 |
| UT-09 | `app_alert` | Alert clears only after the hysteresis margin | 📝 |
| UT-10 | `app_alert` | One active alert per code, no repeats | 📝 |
| UT-11 | `app_alert` | Snooze silences the buzzer request and re-arms after expiry | 📝 |
| UT-12 | `app_alert` | No alerts from invalid values | 📝 |
| UT-13 | `app_history` | Raw samples average correctly into 1-minute buckets | 📝 |
| UT-14 | `app_history` | 1-minute buckets roll into 15-minute buckets correctly | 📝 |
| UT-15 | `app_history` | Buffers wrap correctly when full | 📝 |
| UT-16 | `app_history` | Periods without valid data are stored as gaps | 📝 |
| UT-17 | `app_telemetry` | Payloads contain the documented fields | 📝 |
| UT-18 | `app_telemetry` | Invalid values are omitted, never sent as zero | 📝 |

---

## 🔧 On-Target Test Cases

| ID | Area | Test | Status |
|---|---|---|---|
| OT-01 | I2C | Bus scan finds the OLED, SCD40 and BME280 at the configured addresses | 📝 |
| OT-02 | BME280 | Identity check recognizes a real BME280 and rejects a BMP280 | 📝 |
| OT-03 | SCD40 | Record the warm-up behavior after power-on | 📝 |
| OT-04 | SCD40 | Compare CO₂ with a reference CO₂ meter in the same room, and record the difference | 📝 |
| OT-05 | SCD40 | Record readings in a well-ventilated or outdoor-like condition | 📝 |
| OT-06 | SCD40 | Breath-rise and ventilation-decay test, record the time behavior | 📝 |
| OT-07 | Temp / RH | Compare both sensors with a reference thermo-hygrometer, and with each other | 📝 |
| OT-08 | Self-heating | Compare readings with the enclosure open and closed, with the ESP32 running | 📝 |
| OT-09 | Pressure | Confirm pressure compensation is applied, and compare CO₂ with and without it | 📝 |
| OT-10 | OLED | Smoke test: all pages render, trend view draws gaps correctly | 📝 |
| OT-11 | Buzzer | Alert pattern, snooze and re-arm | 📝 |
| OT-12 | Network | Wi-Fi reconnect after router restart | 📝 |
| OT-13 | MQTT | Reconnect after broker restart, Last Will received on power loss | 📝 |
| OT-14 | MQTT | Capture all topics and compare with [mqtt-topics.md](mqtt-topics.md) | 📝 |
| OT-15 | Fault | Unplug each sensor and confirm fault handling and recovery | 📝 |
| OT-16 | Soak | Multi-day run, record resets, missed samples and ASC behavior | 📝 |

---

## 🎯 Acceptance Approach

Acceptance criteria (accepted error band against the reference, cross-check band, alert timing, data loss limits) are **intentionally left open**. They are defined after OT-04 to OT-09 produce real measurements, and then written into this document with the test conditions.
