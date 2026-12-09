# 📡 MQTT Topics

Topic layout, payload fields and delivery rules.

[⬅ Back to main README](../README.md)

---

## 📑 Table of Contents

- [Topic Layout](#-topic-layout)
- [Delivery Rules](#-delivery-rules)
- [Payload Format](#-payload-format)
- [Payload Fields](#-payload-fields)
- [Planned Commands](#-planned-commands)
- [Multi-Room Subscriptions](#-multi-room-subscriptions)
- [Dashboard Access](#-dashboard-access)

---

## 🌳 Topic Layout

Base topic: **`gestell/iaq/<device_id>/`**

`<device_id>` is a unique device name set in the `config` component. The room or zone name is carried in the payload (`zone`), so topics stay stable if a device moves.

| Topic (relative to base) | Direction | Purpose |
|---|---|---|
| `status` | device → broker | `online` / `offline` (offline sent by Last Will) |
| `info` | device → broker | Device name, zone, firmware version, sensors present |
| `state` | device → broker | Current air-quality level and sensor health |
| `telemetry` | device → broker | Periodic measurements |
| `alert` | device → broker | Alert entered / cleared and warnings |

---

## 📦 Delivery Rules

| Topic | QoS | Retained | Reason |
|---|---|---|---|
| `status` | 1 | Yes | New subscribers learn the device status immediately |
| `info` | 1 | Yes | Static device description |
| `state` | 1 | Yes | New subscribers see the current level |
| `alert` | 1 | No | Events should not be lost, and must not replay to new subscribers |
| `telemetry` | 0 | No | Periodic, loss is acceptable |

> 💡 **Note:** Offline buffering of alerts while Wi-Fi is down is not part of the first version (see [roadmap](roadmap.md)).

---

## 🧾 Payload Format

Payloads are **JSON objects** with the fields below. Field names use `snake_case`.

Time fields:

- `uptime_ms` — milliseconds since boot (always present).
- `ts_utc` — ISO 8601 UTC time (present only when the clock has been synchronized).

Measurement values that are **not valid** (warming up, stale, sensor error) are **omitted** from the payload, and the matching validity is reported in `state`. Zero is never used as a placeholder.

---

## 🗒️ Payload Fields

### Common fields (all topics except `status`)

| Field | Type | Description |
|---|---|---|
| `device_id` | string | Device name |
| `zone` | string | Room or zone name |
| `seq` | integer | Message sequence number, increasing since boot |
| `uptime_ms` | integer | Milliseconds since boot |
| `ts_utc` | string | UTC time, optional |

### `status`

Plain text value: `online` or `offline`.

### `info`

| Field | Type | Description |
|---|---|---|
| `fw_version` | string | Firmware version |
| `co2_sensor` | string | CO₂ sensor model, or `none` |
| `env_sensor` | string | Environment sensor model, or `none` |
| `buzzer` | boolean | Whether a buzzer is fitted |

### `state`

| Field | Type | Description |
|---|---|---|
| `level` | string | `GOOD`, `MODERATE`, `POOR` or `UNKNOWN` |
| `co2_valid` | boolean | CO₂ value is valid |
| `env_valid` | boolean | Environment sensor values are valid |
| `active_alerts` | array of strings | Codes of alerts currently active |

### `telemetry`

| Field | Type | Description |
|---|---|---|
| `co2_ppm` | integer | CO₂, omitted if not valid |
| `temp_c` | number | Temperature in °C, omitted if not valid |
| `rh_pct` | number | Relative humidity in %, omitted if not valid |
| `pressure_hpa` | number | Pressure in hPa, omitted if not valid |
| `level` | string | Current level |
| `wifi_rssi` | integer | Signal strength, optional |

### `alert`

| Field | Type | Description |
|---|---|---|
| `event` | string | `entered` or `cleared` |
| `code` | string | Alert code from [air-quality-rules.md](air-quality-rules.md) |
| `tier` | string | `warning` or `alert` |
| `value` | number | Measured value when the event occurred |
| `threshold` | number | Limit that was crossed |
| `unit` | string | `ppm`, `C` or `pct` |

---

## 🎮 Planned Commands

> 📝 Not part of the first version.

| Topic | Purpose |
|---|---|
| `cmd/snooze` | Snooze the buzzer remotely |
| `cmd/set-thresholds` | Change limits at runtime |
| `cmd/history` | Request a history publish |

---

## 🏢 Multi-Room Subscriptions

A building-level client can subscribe with a wildcard on the device level (for example, all `state` topics under `gestell/iaq/`) and get the latest level of every room from the retained messages.

---

## 🖥️ Dashboard Access

The dashboard subscribes through **MQTT over WebSockets**, so the broker must expose a WebSocket listener. Use a read-only account for the dashboard.

> ⚠️ **Warning:** Do not expose an unauthenticated broker to the internet. Credentials belong in the git-ignored secrets file, never in the repository.
