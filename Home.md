# EMCFFBV2 Wiki

**EMCFFBV2** is a USB HID firmware platform for DIY force feedback (FFB) steering wheels, joysticks, and custom input devices.  
It runs on **ESP32-S3** and **STM32F4** microcontrollers and exposes your device to the host PC as a standard USB game controller — no proprietary drivers required.

---

## ✨ Key Features

- **USB HID** — works out of the box with Windows `joy.cpl` and games (DirectInput / FFB)
- **Force Feedback engine** — configurable effects, filters, and control loops
- **Multi-axis support** — steering axis + throttle / brake / clutch / handbrake
- **Flexible sensor support** — quadrature encoders, potentiometers, Hall sensors, magnetic encoders
- **Current sensing support** — for motor current monitoring and protection
- **Broad motor driver support** — BDC (brushed) and BLDC (brushless) motor drivers
- **On-the-fly configuration** via **EMCFFBV2 Utility** (Windows host app)

---

## 🧩 Supported Boards

| Board | MCU | Status |
|---|---|---|
| **ESP32-S3 DevKit C1** | ESP32-S3 | ✅ Supported |
| **WeAct BlackPill F401** | STM32F401 | ✅ Supported |
| **WeAct BlackPill F411** | STM32F411 | ✅ Supported |
| **Black F407VE** | STM32F407 | 🟡 Supported — **not fully tested** |
| **ODrive Mini (F405)** | STM32F405 | ✅ Supported |
| ~~LOLIN S2 Mini (ESP32-S2)~~ | ESP32-S2 | ⚠️ **Discontinued** — poor ADC performance |

> ℹ️ **ESP32-S2 note:** The ESP32-S2 was supported in earlier releases but has been **completely discontinued** due to poor ADC performance. The old firmware is **no longer available for download**. New projects should use **ESP32-S3** or **STM32F4**.

> 🟡 **Black F407VE note:** The board is supported and functional, but has **not been fully tested** across all features. Feedback is welcome via [GitHub Discussions](https://github.com/ebolzMagy/EMCFFBV2/discussions).

---

## ⚙️ Supported Hardware

### Sensors
| Type | Interface | Notes |
|---|---|---|
| Potentiometer | Analog (ADC) | Simple, low cost |
| Hall sensor | Analog (ADC) | Non-contact, longer life |
| Quadrature encoder | Digital (A/B) | Incremental, high resolution |
| Magnetic encoder | SPI / I²C / Digital | High precision, non-contact (e.g. AS5600, MT6701, AS5047) |

### Motor Drivers
| Motor Type | Driver Interface | Examples |
|---|---|---|
| **BDC** (brushed) | **1PWM + 1DIR** | Cytron MD10C |
| **BDC** (brushed) | **1PWM + 2DIR** | DRV8871, BTS7960 |
| **BDC** (brushed) | **2PWM** | Custom 2HBRIDGE, DRV8871, L298N, BTS7960 |
| **BLDC** (brushless) | **3PWM** | Custom 3HBRIDGE, SimpleFOC-compatible drivers |
| **BLDC** (brushless) | **6PWM** | DRV8302, DRV8301, DRV8353|

### Current Sensing
Two sensing topologies are supported:

- **Inline (high-side / low-side) sensing** — shunt resistor with current-sense amplifier, or Hall-effect current sensor
  - Examples: **ACS712** (Hall), **INA240** (op-amp)
- **Low-side sensing with discrete op-amp** — shunt resistor on the low side, amplified by an external op-amp (e.g. **LM358**, **MCP6002**, **INA240** configured for low-side)

Used for motor current monitoring, over-current protection, and FFB torque limiting.

---

## 🔓 Licensing — LITE vs PRO

EMCFFBV2 uses a **modular licensing model**: the firmware is free to use with limited features, and a license key unlocks the full PRO feature set.

### LITE (Free)
| Feature | Limit |
|---|---|
| Force Feedback | ✅ Yes — **filters disabled** *(filters make only a marginal difference to FFB quality — LITE users are not missing much)* |
| Axes | Max **3** — 1 FFB axis + 2 regular axes |
| Buttons | Max **2** |
| XY Shifter | ❌ Not available |
| Hardware pin customization | ❌ Fixed pinout only |
| Motor current limit | Max **5 A** (current sensing enforced) |

### PRO (License Required)
- ✅ **Full FFB feature set** — filters, effect tuning, advanced control loops
- ✅ **Unlimited axes and buttons**
- ✅ **XY shifter support**
- ✅ **Custom hardware pin mapping**
- ✅ **Motor current limit unlocked** — no 5 A restriction
- ✅ Priority support & updates

> 🔑 **To unlock PRO features**, see the **[ License Activation guide](licenseActivation)**.
---

## 📚 Documentation

Everything you need is in **three guides** — no fluff, straight to the point:

| Guide | What's inside |
|---|---|
| **[1. Installation](Installation)** | Flash firmware (ESP32-S3 / STM32F4) + activate your PRO license |
| **[2. Hardware & Wiring](Hardware-Wiring)** | Default wiring diagrams, button/axis/motor connections, and configuration |
| **[3. Utility Guide](Utility-Guide)** | Using **EMCFFBV2 Utility** (Windows) to configure your device |

### Recommended reading order
Home → Installation → Hardware & Wiring → Utility Guide

---

## 🚀 Quick Start

1. **Pick your board** — ESP32-S3 DevKit C1 or an STM32F4 board
2. **Flash the firmware** → [Installation](Installation)
3. **Wire your hardware** → [Hardware & Wiring](Hardware-Wiring)
4. **Configure & test** → [Utility Guide](Utility-Guide)

---

## 💬 Need Help?

- 🐛 **Bug reports & feature requests:** [GitHub Issues](https://github.com/ebolzMagy/EMCFFBV2/issues)
- 💡 **Questions & community:** [GitHub Discussions](https://github.com/ebolzMagy/EMCFFBV2/discussions)
- ⬇️ **Downloads:** [Releases page](https://github.com/ebolzMagy/EMCFFBV2/releases)

---

**Happy building!** 🚀