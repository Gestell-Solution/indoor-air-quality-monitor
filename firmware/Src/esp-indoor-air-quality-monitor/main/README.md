# 🚀 main

The composition root of the firmware.

[⬅ Back to main README](../../../README.md) · [⬅ Firmware](../../README.md) · [⬅ Src](../README.md)

---

## 📌 Responsibilities

| Do | Do not |
|---|---|
| Start the system and initialize `app_core` | Contain application logic |
| Create RTOS tasks and call APP cyclic functions | Talk to hardware directly |
| Own RTOS queues for cross-task hand-off | Be included by any other component |

## 🔗 Allowed Dependencies

`app_core`, `config`, and the ESP-IDF RTOS support.

> 💡 **Note:** Keeping RTOS objects in `main` is what lets the APP layer stay OS-independent and testable on a PC.
