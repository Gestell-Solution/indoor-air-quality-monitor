# 🧩 `mcal_time`

Monotonic time source and optional wall-clock synchronization.

[⬅ Back to main README](../../../../README.md) · [⬅ Components](../README.md)

---

| Item | Value |
|---|---|
| Layer | MCAL |
| Allowed dependencies | `config`, ESP-IDF timer and network time support |
| Built on | ESP-IDF high-resolution timer and SNTP support. |
| Status | 📝 Planned |

## 🔌 Interface (described, not yet defined)

- Read monotonic time in milliseconds
- Start optional network time sync
- Read UTC time when available

## 📝 Notes

Monotonic time is the base of every timer and history bucket in the project.
