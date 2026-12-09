# 📈 Data History

How measurements are kept over time.

[⬅ Back to main README](../README.md)

---

## 📑 Table of Contents

- [Purpose](#-purpose)
- [Resolutions](#-resolutions)
- [Bucket Contents](#-bucket-contents)
- [Memory Estimate](#-memory-estimate)
- [Gaps and Time](#-gaps-and-time)
- [Persistence](#-persistence)
- [Where History Is Used](#-where-history-is-used)

---

## 🎯 Purpose

- Show **trends** on the OLED without a network.
- Let the dashboard and other tools see recent behavior.
- Support troubleshooting (when did CO₂ start to rise, how fast did it fall after ventilation).

Long-term storage and analytics are **out of scope**. A broker-side database is the right place for them (see [roadmap](roadmap.md)).

---

## 🪜 Resolutions

> 📝 Proposed values. Tuned after on-target testing.

| Buffer | Bucket length | Depth | Use |
|---|---|---|---|
| Short | 1 minute | 24 hours | OLED trend, recent dashboard view |
| Long | 15 minutes | 7 days | Day-to-day comparison |

Raw samples (every few seconds) are **not stored**. They are averaged into the current bucket, and the bucket is closed when its time is over.

---

## 🧾 Bucket Contents

| Field | Description |
|---|---|
| Start time | Bucket start (uptime, plus UTC when available) |
| CO₂ average, minimum, maximum | In ppm |
| Temperature average | In °C |
| Humidity average | In % RH |
| Pressure average | In hPa |
| Valid sample count | How many valid samples the bucket contains |

A bucket with no valid samples is stored as a **gap**, so missing data is never drawn as zero.

---

## 💾 Memory Estimate

Each bucket is a small fixed record. With the proposed depths (1,440 short buckets and 672 long buckets), the history needs **roughly 20 to 30 KB of RAM**, depending on the final record layout.

> 📝 This is an estimate to be confirmed when the record layout is final.

---

## 🕒 Gaps and Time

- Buckets use **uptime** as the base, so they are valid without a network.
- When UTC becomes available, bucket times can be mapped to UTC.
- A reboot starts a new continuous sequence. Gaps are marked, not interpolated.

---

## 🧱 Persistence

| Option | Notes |
|---|---|
| RAM only | Simple, history is lost on reboot |
| Periodic snapshot to flash | Survives reboot, needs **wear-aware** write intervals |

> ❓ **Open decision:** whether v1 persists history, and with which storage mechanism. The default for v0.4 is **RAM only**.

---

## 🖥️ Where History Is Used

| Consumer | What it uses |
|---|---|
| OLED | Short buffer, as a trend view |
| MQTT | Optional history publish on request (planned, see [mqtt-topics.md](mqtt-topics.md)) |
| Dashboard | Live telemetry for its own trend view, history when available |
