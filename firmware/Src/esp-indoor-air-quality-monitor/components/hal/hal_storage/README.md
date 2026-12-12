# 🧩 `hal_storage`

Persisted settings and optional history snapshot.

[⬅ Back to main README](../../../../README.md) · [⬅ Components](../README.md)

---

| Item | Value |
|---|---|
| Layer | HAL |
| Allowed dependencies | `mcal_nvs` |
| Built on | `mcal_nvs`. |
| Status | 📝 Planned |

## 🔌 Interface (described, not yet defined)

- Read and write named settings
- Save and load a history snapshot (if adopted)

## 📝 Notes

History persistence is an open decision, see [docs/data-history.md](../../../../docs/data-history.md). Also related to the open Service-layer decision.
