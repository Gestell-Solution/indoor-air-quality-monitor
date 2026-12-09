# 🎭 Mocks

Replacement HAL components used by the PC unit tests.

[⬅ Back to main README](../../../README.md) · [⬅ Test](../README.md)

---

## 📌 Planned Mocks

| Mock of | Lets the test... |
|---|---|
| `hal_co2_sensor` | Feed any CO₂ sequence, including warm-up, stale data and errors |
| `hal_env_sensor` | Feed temperature, humidity and pressure, or report the sensor as missing |
| `hal_clock` | Advance time manually, with or without UTC available |
| `hal_mqtt_client` | Capture published topics, payloads, QoS and retain flags |
| `hal_display` | Capture what would be drawn |
| `hal_buzzer` | Capture the requested pattern |
| `hal_user_button` | Trigger press events |

## 📝 Notes

- A mock exposes the **same interface** as the real component, so the APP code compiles unchanged.
- A mock contains no ESP-IDF code.
