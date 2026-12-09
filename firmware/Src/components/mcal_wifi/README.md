# 🧩 `mcal_wifi`

Wi-Fi station start, connect and event reporting.

[⬅ Back to main README](../../../../README.md) · [⬅ Components](../README.md)

---

| Item | Value |
|---|---|
| Layer | MCAL |
| Allowed dependencies | `config`, ESP-IDF Wi-Fi, event and network-interface components |
| Built on | ESP-IDF Wi-Fi stack. |
| Status | 📝 Planned |

## 🔌 Interface (described, not yet defined)

- Start the station
- Connect and disconnect
- Report connection events through a callback

## 📝 Notes

Reconnect policy belongs to `hal_wifi_manager`, not here.
