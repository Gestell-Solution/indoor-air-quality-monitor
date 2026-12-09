# 🧩 `app_core`

Orchestrates the APP modules.

[⬅ Back to main README](../../../../README.md) · [⬅ Components](../README.md)

---

| Item | Value |
|---|---|
| Layer | APP |
| Allowed dependencies | all `app_*`, `hal_wifi_manager`, `hal_storage` |
| Built on | Glue logic only. |
| Status | 📝 Planned |

## 🔌 Interface (described, not yet defined)

- Initialize the APP modules
- Run the sensor cycle and pass data between modules
- Receive link-status callbacks from HAL

## 📝 Notes

The only APP component `main` talks to.
