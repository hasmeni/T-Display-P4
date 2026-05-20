# MeshCore Multi-Tool Firmware - Project Context

## Overview

This repository is being developed as a unified multi-function firmware for the LilyGo T-Display-P4.
The project plan is documented in detail at #[[file:docs/PROJECT_PLAN.md]].

## Project Name

**MeshCore Multi-Tool** — a modular app-launcher firmware combining 8 application modules on the ESP32-P4 platform.

## Key Architecture Decisions

- **Framework:** ESP-IDF v5.4.x with LVGL 9.3.0 for UI
- **Language:** C++ (matching existing cpp_bus_driver patterns)
- **Mesh Protocol:** MeshCore (https://github.com/meshcore-dev/MeshCore) — NOT Meshtastic
- **Radio Library:** RadioLib (already a component in this repo)
- **App System:** Modular app launcher with app lifecycle (UNLOADED → LOADING → ACTIVE → SUSPENDED)
- **Background Services:** MeshCore, GPS, battery, and audio run as persistent FreeRTOS tasks
- **Radio Sharing:** Time-division multiplexing via a RadioManager service; MeshCore gets priority

## Hardware Target

- **Board:** LilyGo T-Display-P4 (ESP32-P4 + ESP32-C6 companion)
- **Display:** HI8561 (540x1168 TFT) or RM69A10 (568x1232 AMOLED), both MIPI DSI
- **Radios:** SX1262 (LoRa), CC1101 (sub-GHz), NRF24L01 (2.4GHz), ST25R3916 (NFC) — last 3 require keyboard expansion
- **Audio:** ES8311 DAC + NS4150B amp + electret mic
- **Camera:** OV2710/SC2336/OV5645 via MIPI CSI
- **Other:** ICM20948 IMU, L76K GPS, PCF8563 RTC, BQ27220 battery gauge, AW86224 haptics

## The 8 App Modules

1. **MeshCore Communications** — Off-grid encrypted mesh messaging (Phase 1, Critical)
2. **Security/Pen-test Tools** — Multi-radio RF analysis (Phase 3)
3. **Weather Station** — Environmental monitoring + mesh reporting (Phase 4)
4. **Camera Surveillance** — Motion detection + LoRa alerts (Phase 2)
5. **Music Player** — WAV playback, FFT visualizer, BLE streaming (Phase 2)
6. **Smart Home Controller** — MQTT/REST/LoRa device dashboard (Phase 4)
7. **Game Console** — LVGL-based 2D games with touch/IMU/keyboard input (Phase 5)
8. **Radio Scanner** — Multi-band spectrum analyzer (Phase 3)

## Implementation Phases

- **Phase 1 (Weeks 1-4):** Core app shell + MeshCore integration + chat UI
- **Phase 2 (Weeks 5-8):** Camera surveillance + Music player
- **Phase 3 (Weeks 9-12):** Radio scanner + Security tools
- **Phase 4 (Weeks 13-16):** Weather station + Smart home
- **Phase 5 (Weeks 17-20):** Game console + polish

## Coding Conventions (from existing codebase)

- Use `cpp_bus_driver` library patterns for hardware access
- Board config in `components/private_library/t_display_p4_config.h`
- Kconfig for compile-time feature selection
- LVGL UI classes follow the `Lvgl_Ui::System` pattern from the factory firmware
- Error handling via `esp_err_t` return codes and `ESP_LOG` macros
- FreeRTOS tasks for concurrent operations with mutex protection for LVGL

## Important Notes

- MeshCore already supports ESP32 + SX1262 via RadioLib — same RadioLib component already in this repo
- The existing factory firmware (`main/examples/lvgl_9_ui/`) is a reference for display init, touch, camera, audio, and radio patterns
- Pin definitions are in `components/private_library/t_display_p4_config.h`
- Keyboard variant pins in `components/private_library/t_display_p4_keyboard_config.h`
- WiFi/BLE goes through ESP32-C6 via SDIO (esp_hosted or AT commands)
