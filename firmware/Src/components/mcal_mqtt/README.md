# 🧩 `mcal_mqtt`

MQTT client wrapper.

[⬅ Back to main README](../../../../README.md) · [⬅ Components](../README.md)

---

| Item | Value |
|---|---|
| Layer | MCAL |
| Allowed dependencies | `config`, ESP-IDF MQTT client |
| Built on | ESP-IDF MQTT client component. |
| Status | 📝 Planned |

## 🔌 Interface (described, not yet defined)

- Create a client with broker settings and Last Will
- Publish with QoS and retain flags
- Report connect, disconnect and publish events through a callback

## 📝 Notes

Topic names and payloads are not known at this level.
