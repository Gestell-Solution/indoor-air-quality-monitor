# 🧩 `mcal_i2c`

Shared I2C master bus with locking, used by all I2C drivers.

[⬅ Back to main README](../../../../README.md) · [⬅ Components](../README.md)

---

| Item | Value |
|---|---|
| Layer | MCAL |
| Allowed dependencies | `config`, ESP-IDF I2C driver |
| Built on | ESP-IDF I2C master driver. |
| Status | 📝 Planned |

## 🔌 Interface (described, not yet defined)

- Initialize the bus
- Write, read and write-then-read transfers to a device address
- Serialize access from several callers

## 📝 Notes

No knowledge of any device. It only moves bytes, and keeps concurrent HAL drivers from colliding.
