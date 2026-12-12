# 🧩 `config`

Single home for pin assignments, I2C addresses, thresholds, timings, topic prefix, device name and zone.

[⬅ Back to main README](../../../../README.md) · [⬅ Components](../README.md)

---

| Item | Value |
|---|---|
| Layer | Config |
| Allowed dependencies | none |
| Built on | Plain constants and a secrets template. No logic. |
| Status | 📝 Planned |

## 🔌 Interface (described, not yet defined)

- Pin map (I2C, button, buzzer)
- I2C addresses of the sensors and the display
- CO₂ levels, comfort limits, hysteresis margins and minimum alert durations
- Sensor period, stale-data margin, cross-check band, temperature offset, ASC option
- History bucket lengths and depths
- MQTT base topic, device name, zone, telemetry interval
- Secrets template (Wi-Fi and broker settings)

## 📝 Notes

Pins and tunables are changed **only here**. The real secrets file is created from the template and is git-ignored.
