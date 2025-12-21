# Supported Boards

EMCFFBV2 firmware is designed to run on selected **ESP32** and **STM32** microcontroller boards that provide **native USB support**, sufficient processing power, and real-time performance required for **USB HID Force Feedback (FFB)** applications.

This page lists all **officially supported boards** along with their key specifications and recommended use cases.

---

## Overview

| Board | MCU | Native USB | Status |
|------|-----|------------|--------|
| LOLIN S2 Mini | ESP32-S2 | Yes | ✅ Supported |
| ESP32-S3 DevKit C1 | ESP32-S3 | Yes | ✅ Supported |
| ODRIVE MINI | STM32F405RGT6 | Yes | ✅ Supported |

---

## LOLIN S2 Mini

![LOLIN S2 Mini](images/LOLIN_S2_MINI.jpg)

The **LOLIN S2 Mini** is a compact and cost-effective ESP32-S2 board, suitable for basic FFB devices and experimental builds.

### Specifications
- **MCU**: ESP32-S2
- **CPU**: Xtensa LX7 (Single Core)
- **Clock Speed**: Up to 240 MHz
- **Flash**: 4 MB
- **SRAM**: 320 KB
- **USB**: Native USB 1.1 (Full Speed)
- **GPIO**: ~27
- **ADC**: 13-bit SAR ADC
- **PWM**: LEDC (up to 8 channels)
- **Operating Voltage**: 3.3 V

### EMCFFBV2 Notes
- Suitable for **single-axis FFB**
- Limited real-time performance
- Recommended for **entry-level builds**

---

## ESP32-S3 DevKit C1

![ESP32-S3 DevKit C1](images/EPS32_S3_DEVKIT_CLONE.jpg)

The **ESP32-S3 DevKit C1** offers higher performance and dual-core processing, making it ideal for advanced FFB applications.

### Specifications
- **MCU**: ESP32-S3
- **CPU**: Xtensa LX7 (Dual Core)
- **Clock Speed**: Up to 240 MHz
- **Flash**: 8–16 MB (depends on module)
- **SRAM**: 512 KB + optional PSRAM
- **USB**: Native USB OTG (Full Speed)
- **GPIO**: ~45
- **ADC**: 13-bit SAR ADC
- **PWM**: LEDC + MCPWM
- **Operating Voltage**: 3.3 V

### EMCFFBV2 Notes
- Recommended for **high-performance FFB**
- Better USB stability under heavy HID traffic
- Suitable for **future multi-axis FFB support**

---

## ODRIVE MINI (STM32F405RGT6)

![ODRIVE MINI](https://github.com/user-attachments/assets/0a8c915f-be0b-4e4d-9568-a8dfdc8b42d0)

The **ODRIVE MINI** is an STM32-based motor control board optimized for real-time motor control and low-latency applications.

### Specifications
- **MCU**: STM32F405RGT6
- **CPU**: ARM Cortex-M4F
- **Clock Speed**: Up to 168 MHz
- **Flash**: 1 MB
- **SRAM**: 192 KB
- **USB**: USB 2.0 Full Speed (Device)
- **Timers**: Advanced timers (PWM / FOC ready)
- **ADC**: 12-bit ADC (multiple channels)
- **Motor Control**: External or onboard driver (board dependent)
- **Operating Voltage**: 3.3 V logic

### EMCFFBV2 Notes
- Best choice for **low-latency Force Feedback**
- Excellent real-time performance
- Ideal for **direct-drive steering wheel systems**

---

## Board Selection Guide

| Application | Recommended Board |
|-----------|------------------|
| Entry-level FFB wheel | LOLIN S2 Mini |
| Advanced FFB wheel | ESP32-S3 DevKit C1 |
| Direct Drive / High Torque | ODRIVE MINI (STM32F405) |

---

## Notes & Limitations

- Only boards with **native USB** are supported.
- USB-to-UART based boards are **not compatible**.
- Final FFB performance depends on:
  - Sensor type
  - Motor driver
  - Control loop frequency

---

## Future Support

Additional boards may be supported in future releases, provided they meet:
- Native USB HID capability
- Stable USB stack for DirectInput FFB
- Sufficient real-time motor control performance

---

## **Next Steps**

➡️ Continue to [Sensor Selection Guide](Sensor-Selection-Guide)

## **Need Help?**
If you have any questions or need assistance, feel free to visit the [Discussions](https://github.com/ebolzMagy/EMCFFBV2/discussions) section. We're here to help!

---

**Happy building!** 🚀