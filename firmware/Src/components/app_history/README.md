# 🧩 `app_history`

Multi-resolution history buckets and trend data.

[⬅ Back to main README](../../../../README.md) · [⬅ Components](../README.md)

---

| Item | Value |
|---|---|
| Layer | APP |
| Allowed dependencies | `hal_clock`, `app_types`, `config` |
| Built on | Fixed-size ring buffers. |
| Status | 📝 Planned |

## 🔌 Interface (described, not yet defined)

- Add a sample to the current bucket
- Close buckets on time and roll short buckets into long ones
- Read buckets for trend display or publish
- Mark periods without valid data as gaps

## 📝 Notes

Details: [docs/data-history.md](../../../../docs/data-history.md).
