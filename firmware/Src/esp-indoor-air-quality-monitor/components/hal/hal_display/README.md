# 🧩 `hal_display`

SSD1306 OLED driver with text and simple graphics.

[⬅ Back to main README](../../../../README.md) · [⬅ Components](../README.md)

---

| Item | Value |
|---|---|
| Layer | HAL |
| Allowed dependencies | `mcal_i2c`, `config` |
| Built on | `mcal_i2c`. |
| Status | 📝 Planned |

## 🔌 Interface (described, not yet defined)

- Initialize and clear the display
- Draw text at a position and size
- Draw lines and simple chart primitives
- Flush the frame buffer

## 📝 Notes

Knows nothing about air quality. It only draws what it is told.
