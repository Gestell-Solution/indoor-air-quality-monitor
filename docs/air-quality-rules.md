# 🚦 Air-Quality Rules

Levels, thresholds and alert behavior.

[⬅ Back to main README](../README.md)

---

## 📑 Table of Contents

- [Principles](#-principles)
- [CO2 Levels](#-co2-levels)
- [Comfort Limits](#-comfort-limits)
- [Alert Behavior](#-alert-behavior)
- [Alert Codes](#-alert-codes)
- [Snooze and Buzzer](#-snooze-and-buzzer)
- [Sensor Fault Handling](#-sensor-fault-handling)

---

## 📏 Principles

- Every limit is **configurable** in the `config` component, so a site can follow its own policy.
- The values below are **illustrative starting points**, not health guidance and not compliance limits.
- Levels describe **ventilation quality**. They do not describe health risk.

---

## 🚦 CO2 Levels

| Level | Starting range (ppm, illustrative) | Meaning |
|---|---|---|
| Good | below 1000 | Ventilation looks adequate |
| Moderate | 1000 to 1500 | Ventilation could be improved |
| Poor | above 1500 | Ventilate the room |
| Unknown | n/a | No valid CO₂ value |

Level changes use **hysteresis**, so a reading hovering near a boundary does not flip the level back and forth. Hysteresis margins are set in `config` and tuned on the bench.

---

## 🌡️ Comfort Limits

| Metric | Low limit | High limit | Note |
|---|---|---|---|
| Temperature | configurable | configurable | Illustrative starting range: about 18 to 26 °C |
| Relative humidity | configurable | configurable | Illustrative starting range: about 30 to 60 % |

> 💡 **Note:** Comfort limits depend on season, clothing and local rules. Sites should set their own.

---

## 🔔 Alert Behavior

| Rule | Description |
|---|---|
| Tiers (CO₂) | **Warning** at the Moderate boundary, **Alert** at the Poor boundary |
| Minimum duration | A condition must hold for a configured time before an alert is raised, so short spikes (a breath on the sensor) do not alert |
| Hysteresis | An alert clears only when the value is back inside the limit by a margin |
| Entry and clear events | Both are published over MQTT |
| One active alert per code | A repeated condition does not create repeated alerts |
| Warm-up | No alerts are raised from values that are not valid |

---

## 🏷️ Alert Codes

| Code | Trigger | Tier |
|---|---|---|
| `CO2_WARN` | CO₂ above the Moderate boundary | Warning |
| `CO2_ALERT` | CO₂ above the Poor boundary | Alert |
| `TEMP_HIGH` / `TEMP_LOW` | Temperature outside comfort limits | Warning |
| `RH_HIGH` / `RH_LOW` | Humidity outside comfort limits | Warning |
| `SENSOR_FAULT` | A required sensor is missing, stale or erroring | Alert |
| `SENSOR_MISMATCH` | Cross-check difference persists | Warning |

---

## 🔕 Snooze and Buzzer

The buzzer is **optional** hardware. When present:

| Rule | Description |
|---|---|
| Audible only for | `CO2_ALERT` and `SENSOR_FAULT` (configurable) |
| Pattern | Short beeps at a configured interval, not continuous |
| Snooze | A button press silences the buzzer for a configured time. The visual alert and the MQTT alert stay active. |
| Quiet hours | Optional. Needs a valid clock (network time), so it is disabled when the time is unknown. |
| Re-arm | After snooze expires, the buzzer sounds again if the alert is still active |

---

## 🛠️ Sensor Fault Handling

| Situation | Result |
|---|---|
| CO₂ sensor not found at start | `SENSOR_FAULT`, display shows the fault, other sensors continue |
| BME280 not found | Warning only. CO₂ monitoring continues without pressure compensation and cross-check. |
| No new data within the expected period | Values become stale, `SENSOR_FAULT` after the configured time |
| Recovery | Fresh valid data clears the fault |
