# 🧩 `app_telemetry`

Builds MQTT messages and publishes them.

[⬅ Back to main README](../../../../README.md) · [⬅ Components](../README.md)

---

| Item | Value |
|---|---|
| Layer | APP |
| Allowed dependencies | `hal_mqtt_client`, `hal_clock`, `app_types`, `config` |
| Built on | A small serializer of its own, so APP needs no ESP-IDF JSON component. |
| Status | 📝 Planned |

## 🔌 Interface (described, not yet defined)

- Publish telemetry, state, alert and info messages
- Publish online / offline status
- Omit invalid values instead of sending placeholders

## 📝 Notes

Topics and payloads: [docs/mqtt-topics.md](../../../../docs/mqtt-topics.md).
