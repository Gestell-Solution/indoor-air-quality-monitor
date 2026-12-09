# 🧪 Test

Firmware test layout.

[⬅ Back to main README](../../README.md) · [⬅ Firmware](../README.md)

---

## 📑 Table of Contents

- [Layout](#-layout)
- [Approach](#-approach)

---

## 🗂️ Layout

| Folder | Runs on | Purpose |
|---|---|---|
| [unit/](unit/README.md) | PC | Unity tests for APP modules |
| [mocks/](mocks/README.md) | PC | Replacement HAL components for the unit tests |
| [on_target/](on_target/README.md) | ESP32 | Hardware, sensor and connectivity tests |

---

## 🧭 Approach

- APP modules are compiled on the PC against **mocks of the HAL layer**. This works because APP never includes ESP-IDF headers.
- Sensor behavior is verified on the board against reference instruments.
- Test cases and status: [docs/testing-plan.md](../../docs/testing-plan.md)
