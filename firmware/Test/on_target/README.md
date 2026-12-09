# 🔧 On-Target Tests

Tests that run on the ESP32 on the bench.

[⬅ Back to main README](../../../README.md) · [⬅ Test](../README.md)

---

## 📌 Planned Tests

| Test (planned) | Purpose | Test IDs |
|---|---|---|
| I2C scan and BME280 identity | Confirm the devices and reject a BMP280 | OT-01, OT-02 |
| SCD40 behavior | Warm-up, comparison with a reference CO₂ meter, fresh-air readings, breath and ventilation response | OT-03 to OT-06 |
| Temperature / humidity | Compare with a reference, check self-heating, check pressure compensation | OT-07 to OT-09 |
| OLED and buzzer | Render every page, alert pattern and snooze | OT-10, OT-11 |
| Wi-Fi / MQTT | Reconnect behavior, Last Will, topic capture | OT-12 to OT-14 |
| Fault handling | Unplug each sensor and check recovery | OT-15 |
| Soak test | Multi-day stability, ASC behavior | OT-16 |

## 📝 Notes

- Record **test conditions** with every result (room, placement, enclosure, supply, reference instrument, firmware commit).
- Results feed the acceptance criteria in [docs/testing-plan.md](../../../docs/testing-plan.md).
