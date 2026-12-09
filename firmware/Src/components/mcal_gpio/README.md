# 🧩 `mcal_gpio`

Digital input and output wrapper.

[⬅ Back to main README](../../../../README.md) · [⬅ Components](../README.md)

---

| Item | Value |
|---|---|
| Layer | MCAL |
| Allowed dependencies | `config`, ESP-IDF GPIO driver |
| Built on | ESP-IDF GPIO driver. |
| Status | 📝 Planned |

## 🔌 Interface (described, not yet defined)

- Configure a pin as input or output
- Read and write a level
- Register an edge callback

## 📝 Notes

Pin numbers come from `config`, never from callers.
