# 🧩 `hal_co2_sensor`

Generic CO₂ sensor interface. SCD40 is the first implementation.

[⬅ Back to main README](../../../../README.md) · [⬅ Components](../README.md)

---

| Item | Value |
|---|---|
| Layer | HAL |
| Allowed dependencies | `mcal_i2c`, `mcal_time`, `config` |
| Built on | `mcal_i2c`. Frame CRC is checked by the driver. |
| Status | 📝 Planned |

## 🔌 Interface (described, not yet defined)

- Start and stop periodic measurement
- Check whether new data is ready
- Read CO₂, temperature and humidity with a validity result
- Set ambient pressure for compensation
- Apply ASC and temperature-offset settings

## 📝 Notes

Another CO₂ sensor can be added behind the same interface without changing APP. Details: [docs/sensors-and-measurement.md](../../../../docs/sensors-and-measurement.md).
