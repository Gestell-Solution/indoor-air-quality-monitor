# 🧩 `hal_wifi_manager`

Connects to Wi-Fi, reconnects after loss and reports link status.

[⬅ Back to main README](../../../../README.md) · [⬅ Components](../README.md)

---

| Item | Value |
|---|---|
| Layer | HAL |
| Allowed dependencies | `mcal_wifi`, `config` |
| Built on | `mcal_wifi`. |
| Status | 📝 Planned |

## 🔌 Interface (described, not yet defined)

- Start connection management
- Query link status and signal strength
- Register a link-status callback

## 📝 Notes

Credentials come from the git-ignored secrets file via `config`.
