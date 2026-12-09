# 🧩 `app_measurement`

Combines both sensors into one validated measurement.

[⬅ Back to main README](../../../../README.md) · [⬅ Components](../README.md)

---

| Item | Value |
|---|---|
| Layer | APP |
| Allowed dependencies | `hal_co2_sensor`, `hal_env_sensor`, `hal_clock`, `app_types`, `config` |
| Built on | Source selection and validity logic. |
| Status | 📝 Planned |

## 🔌 Interface (described, not yet defined)

- Cyclic update that reads the sensors
- Return the latest validated sample
- Flag warm-up, stale and error states
- Run the temperature / humidity cross-check
- Provide ambient pressure to the CO₂ sensor

## 📝 Notes

Rules: [docs/sensors-and-measurement.md](../../../../docs/sensors-and-measurement.md). Unit-tested on PC with mock sensors.
