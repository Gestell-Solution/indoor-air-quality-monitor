# 📦 Src — ESP-IDF Project

The firmware project root.

[⬅ Back to main README](../../README.md) · [⬅ Firmware](../README.md)

---

## 📑 Table of Contents

- [Contents](#-contents)
- [Build Notes](#-build-notes)

---

## 🗂️ Contents

| Item | Purpose |
|---|---|
| `main/` | Composition root: startup, RTOS tasks, calls into APP |
| `components/` | All layered components (config, MCAL, HAL, APP) |

Top-level project files (project CMake file, partition table, default configuration) are added when implementation starts.

---

## 🛠️ Build Notes

- Components are discovered from `components/`, using flat names with a layer prefix (`mcal_`, `hal_`, `app_`), so the layer is visible in every include.
- Each component declares its allowed dependencies in its own build file.
- Generated files (`build/`, `sdkconfig`) are git-ignored.

Component overview: [components/README.md](components/README.md)
