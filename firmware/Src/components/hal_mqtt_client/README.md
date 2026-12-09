# 🧩 `hal_mqtt_client`

Publish-oriented MQTT client with Last Will and reconnect.

[⬅ Back to main README](../../../../README.md) · [⬅ Components](../README.md)

---

| Item | Value |
|---|---|
| Layer | HAL |
| Allowed dependencies | `mcal_mqtt`, `config` |
| Built on | `mcal_mqtt`. |
| Status | 📝 Planned |

## 🔌 Interface (described, not yet defined)

- Start and stop the client
- Publish a message to a topic with QoS and retain
- Register a connection-status callback

## 📝 Notes

Does not decide topic names or payloads. That is `app_telemetry`.
