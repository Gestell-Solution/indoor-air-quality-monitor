# 🧩 `hal_clock`

Uptime and optional UTC time for the rest of the firmware.

[⬅ Back to main README](../../../../README.md) · [⬅ Components](../README.md)

---

| Item | Value |
|---|---|
| Layer | HAL |
| Allowed dependencies | `mcal_time` |
| Built on | `mcal_time`. |
| Status | 📝 Planned |

## 🔌 Interface (described, not yet defined)

- Return uptime in milliseconds
- Return UTC time if synchronized, otherwise report unavailable

## 📝 Notes

APP modules get all their timing from this component, which makes them testable with a mock clock.
