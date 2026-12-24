<div align="center">

# lux2screen

**Backlight hotkeys. Two-stage OLED sleep. Portable Direct2D UI.**

Control LG webOS TVs, DDC/CI monitors, and Windows laptop displays from one lightweight tray app.

[![Download Windows](https://img.shields.io/badge/Download_Windows-Coming_Soon-8bd5ca?style=for-the-badge)](https://github.com/elvaleto/lux2screen/releases) [![All Releases](https://img.shields.io/badge/All_Releases-30363d?style=for-the-badge)](https://github.com/elvaleto/lux2screen/releases) [![MCU Firmwares](https://img.shields.io/badge/MCU_Firmwares-Open_Source_(MIT)-5bc270?style=for-the-badge)](https://github.com/elvaleto/lux2screen-firmware)

![Windows x64](https://img.shields.io/badge/Windows-x64-3878c7?style=flat-square) ![LG webOS](https://img.shields.io/badge/LG-webOS-a50034?style=flat-square) ![DDC/CI & WMI](https://img.shields.io/badge/Displays-DDC/CI_%26_WMI-2c6e49?style=flat-square) ![Closed Source Freeware](https://img.shields.io/badge/Distribution-Portable_Binary-64748b?style=flat-square)

</div>

---

| Fast local control | Designed for OLED care |
| :--- | :--- |
| **Global backlight hotkeys and a compact tray slider**, with real-time sync when you change brightness using the TV remote, per-display presets, and optional on-screen brightness feedback. | **Two-stage idle automation:** turns off the OLED panel when Windows turns off your display, then transitions to standby after a configurable delay so background pixel cleaning can finish. Wakes via network or Wake-on-LAN. |

## Key Features

- **Multi-display support:** manage LG webOS TVs (SSAP / optional SSH), external DDC/CI monitors, and built-in Windows WMI laptop displays from a single lightweight process.
- **Global hotkeys:** 5 configurable brightness shortcuts (presets 1–3 and relative `±` step) targeting all displays, a specific display, or the monitor under the cursor.
- **Ambient light auto-brightness:** shared light sensor feeding per-display 1–10 step brightness curves with hysteresis, reaction delay, EMA smoothing, and automatic 60 s manual pause.
- **Portable mode:** keeps all settings and pairing data in `data\` beside `lux2screen.exe` when `portable.ini` is present (or `%LOCALAPPDATA%\lux2screen` when removed).
- **Distribution model:** `lux2screen` is published as **closed-source freeware** (verified portable Windows x64 `.zip` packages with `sha256.txt` in [GitHub Releases](https://github.com/elvaleto/lux2screen/releases)). First public release coming soon.

## Ambient Light Sensor & Standalone MCU Firmwares

Need an external **Wi-Fi / USB COM** ambient light sensor (`GY-2561 / TSL2561`) for `lux2screen` — or a standalone **PC-free LG webOS TV controller** on ESP8266?

All open-source microcontroller firmwares (**ESP8266 / Wemos D1 mini**, **RP2040**, **Arduino Nano**) and the **one-click browser Web Flasher** live in the companion repository:

- **Firmware repository (MIT):** [elvaleto/lux2screen-firmware](https://github.com/elvaleto/lux2screen-firmware)
- **ESP8266 Web Flasher (Chrome / Edge):** [https://elvaleto.github.io/lux2screen-firmware/](https://elvaleto.github.io/lux2screen-firmware/)
