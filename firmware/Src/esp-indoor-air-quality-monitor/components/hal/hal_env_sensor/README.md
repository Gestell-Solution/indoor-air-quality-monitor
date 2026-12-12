# 🧩 `hal_env_sensor`

Generic temperature / humidity / pressure interface. BME280 is the first implementation.

[⬅ Back to main README](../../../../README.md) · [⬅ Components](../README.md)

---

| Item | Value |
|---|---|
| Layer | HAL |
| Allowed dependencies | `mcal_i2c`, `config` |
| Built on | `mcal_i2c`. Calibration data is applied inside the driver. |
| Status | 📝 Planned |

## 🔌 Interface (described, not yet defined)

- Initialize and identify the chip
- Read temperature, humidity and pressure with a validity result

## 📝 Notes

The identity check rejects BMP280 parts sold as BME280 (no humidity).
