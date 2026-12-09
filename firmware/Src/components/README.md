# 🧩 Components

All firmware components, grouped by layer.

[⬅ Back to main README](../../../README.md) · [⬅ Firmware](../../README.md) · [⬅ Src](../README.md)

---

## 📑 Table of Contents

- [Layer Overview](#-layer-overview)
- [Component Index](#-component-index)
- [Adding a Component](#-adding-a-component)

---

## 🧱 Layer Overview

```text
 APP    app_core ─► app_measurement, app_air_quality, app_alert,
                    app_history, app_telemetry, app_ui   (+ app_types)
         │
 HAL    hal_co2_sensor, hal_env_sensor, hal_display, hal_buzzer,
        hal_user_button, hal_wifi_manager, hal_mqtt_client,
        hal_clock, hal_storage
         │
 MCAL   mcal_i2c, mcal_gpio, mcal_wifi, mcal_mqtt, mcal_nvs, mcal_time
         │
 ESP-IDF drivers

 config  (used by every layer)
```

Rules and the full dependency table: [docs/architecture.md](../../../docs/architecture.md)

---

## 📇 Component Index

| Layer | Components |
|---|---|
| Config | [config](config/README.md) |
| MCAL | [mcal_i2c](mcal_i2c/README.md) · [mcal_gpio](mcal_gpio/README.md) · [mcal_wifi](mcal_wifi/README.md) · [mcal_mqtt](mcal_mqtt/README.md) · [mcal_nvs](mcal_nvs/README.md) · [mcal_time](mcal_time/README.md) |
| HAL | [hal_co2_sensor](hal_co2_sensor/README.md) · [hal_env_sensor](hal_env_sensor/README.md) · [hal_display](hal_display/README.md) · [hal_buzzer](hal_buzzer/README.md) · [hal_user_button](hal_user_button/README.md) · [hal_wifi_manager](hal_wifi_manager/README.md) · [hal_mqtt_client](hal_mqtt_client/README.md) · [hal_clock](hal_clock/README.md) · [hal_storage](hal_storage/README.md) |
| APP | [app_types](app_types/README.md) · [app_measurement](app_measurement/README.md) · [app_air_quality](app_air_quality/README.md) · [app_alert](app_alert/README.md) · [app_history](app_history/README.md) · [app_telemetry](app_telemetry/README.md) · [app_ui](app_ui/README.md) · [app_core](app_core/README.md) |

---

## ➕ Adding a Component

1. Pick the layer and use its prefix (`mcal_`, `hal_` or `app_`).
2. Declare the allowed dependencies from the table in the architecture document, and nothing more.
3. Add a README with purpose, dependencies and interface description.
4. Add unit tests (APP) or a mock (HAL) as needed.
5. Update the architecture document if the dependency table changes.
