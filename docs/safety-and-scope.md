# 🛡️ Safety and Scope

What this project is, what it is not, and the rules to follow when building and using it.

[⬅ Back to main README](../README.md)

---

## 📑 Table of Contents

- [What This Project Is](#-what-this-project-is)
- [What This Project Is Not](#-what-this-project-is-not)
- [Safety Rules](#-safety-rules)
- [Interpreting Readings](#-interpreting-readings)
- [Claims Policy](#-claims-policy)

---

## ✅ What This Project Is

- A **monitoring and reporting device** for indoor CO₂, temperature and humidity.
- A **firmware demo core**: layered ESP-IDF code, testable application logic, MQTT events, dashboard.
- Powered from **USB (5 V)**, with no connection to mains wiring.

---

## ❌ What This Project Is Not

| Not this | Why it matters |
|---|---|
| A safety alarm (smoke, gas, carbon monoxide) | CO₂ is not carbon monoxide. This device cannot warn about dangerous gases. |
| A certified or calibrated instrument | No calibration certificate, no traceability |
| A health or medical device | Readings indicate ventilation, not health risk |
| A ventilation controller | It does not switch fans, dampers or HVAC equipment |
| A compliance tool | No claim of conformance to any building or workplace regulation |
| A building-automation gateway (v1) | No BACnet or Modbus. MQTT only. |

---

## 🧯 Safety Rules

1. Do not use the device as a smoke, gas or carbon monoxide alarm.
2. Power it from a proper USB supply only. Do not connect it to mains or to ventilation equipment.
3. Keep credentials out of the repository.
4. Do not present demo data as real measurements. Illustrative values must be labeled as such.
5. If an enclosure is built, keep it free of sharp edges and provide airflow for the sensors.

> ⚠️ **Warning:** If a site needs life-safety gas detection, use certified detectors designed for it.

---

## 📖 Interpreting Readings

- CO₂ level is a **proxy for ventilation**. A good reading does not mean the air is free of other pollutants.
- Readings depend on placement, warm-up, calibration behavior and enclosure heating. See [sensors-and-measurement.md](sensors-and-measurement.md).
- Thresholds are **illustrative** and configurable. Sites should set limits that match their own policy.

---

## 📣 Claims Policy

| Rule | Detail |
|---|---|
| Measure first | Accuracy, response-time and reliability figures appear only after real tests |
| State conditions | Every figure carries its test setup and the reference used |
| Label demo data | Dashboard demo values are labeled "DEMO DATA" |
| No compliance claims | The project does not claim conformance to any standard or regulation |
