# 🧩 `app_alert`

Threshold alerts with hysteresis, minimum duration and snooze.

[⬅ Back to main README](../../../../README.md) · [⬅ Components](../README.md)

---

| Item | Value |
|---|---|
| Layer | APP |
| Allowed dependencies | `hal_clock`, `app_types`, `config` |
| Built on | Timers on the monotonic clock. |
| Status | 📝 Planned |

## 🔌 Interface (described, not yet defined)

- Evaluate a sample and the level for alert conditions
- Report alerts entered and cleared
- Provide the list of active alerts
- Handle snooze requests and report whether the buzzer should sound

## 📝 Notes

Rules: [docs/air-quality-rules.md](../../../../docs/air-quality-rules.md).
