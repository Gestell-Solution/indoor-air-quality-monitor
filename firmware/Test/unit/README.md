# 🔬 Unit Tests

Unity tests that run on a PC.

[⬅ Back to main README](../../../README.md) · [⬅ Test](../README.md)

---

## 📌 Scope

| Module | Test file (planned) | Test IDs |
|---|---|---|
| `app_measurement` | test for warm-up, staleness, source selection, cross-check | UT-01 to UT-04 |
| `app_air_quality` | test for level mapping, hysteresis, Unknown | UT-05 to UT-07 |
| `app_alert` | test for duration, hysteresis, no repeats, snooze, invalid values | UT-08 to UT-12 |
| `app_history` | test for averaging, roll-up, wrap, gaps | UT-13 to UT-16 |
| `app_telemetry` | test for payload fields and omission of invalid values | UT-17, UT-18 |

## 📝 Notes

- Each test uses mocks from [../mocks/](../mocks/README.md) for HAL components, including a controllable clock.
- Tests must not need ESP-IDF, hardware or network.
- Build output is git-ignored.
