# ODrive Mini & VESC Wiring

This page provides specific wiring instructions and hardware characteristics for **ODrive Mini** and **FLIPSKY VESC 4.2** (STM32F405). 

Unlike the general-purpose BlackPill or ESP32 boards, these boards use a **fixed hardware design** optimized specifically for high-power FFB steering wheels.

---

## ⚙️ Mandatory First Setup

Before connecting any motors or encoders, you **must** configure the motor parameters correctly in the **EMCFFBV2 Utility**. Incorrect settings can lead to unstable behavior, reverse rotation, or hardware damage.

1. Go to **Settings → Hardware → Motor Configuration**.
2. Set the **PWM Mode** to **`6PWM`**.
3. Ensure your **Encoder CPR** and **Motor Pole Pairs** match your physical hardware.
4. Click **Hold to Save & Reboot** to apply the settings.

> ⚠️ **Important:** Always power off the board before making physical wiring changes.

---

## 🔌 Wiring Diagrams

### ODrive Mini — External Encoder
![ODRIVE Wiring Diagram Encoder](https://github.com/user-attachments/assets/3eb18fac-566c-4136-9e95-a092b92367e4)

Use this configuration if you are using an **external encoder** (e.g., quadrature optical encoder) and flashing the firmware:
`EMCFFBV2_ODRIVE_MINI_ENCODER.hex`

Connect:
- Motor phases (A, B, C)
- Encoder signals (A, B, Z/Index)
- Power supply
- Brake resistor (optional)

---

### ODrive Mini — Internal AS5047 Sensor
![OdriveAS5047](https://github.com/user-attachments/assets/84e69d2e-ba6e-40c7-afd3-71b18f948123)

Use this configuration if you are using the **integrated AS5047 magnetic sensor** on the board and flashing the firmware:
`EMCFFBV2_ODRIVE_MINI_AS5047.hex`

**Installation Notes for AS5047:**
- The **magnet must be placed exactly on the center of the motor shaft**.
- The **AS5047 chip must be perfectly aligned** with the magnet.
- Incorrect alignment will cause position jitter, encoder errors, and unstable FFB.

---

### FLIPSKY VESC 4.2 Wiring
![VESC-Wiring](https://github.com/user-attachments/assets/51fd6494-1d12-4e28-a0a0-3b130cae79a6)

Use this configuration for the VESC board and firmware:
`EMCFFBV2_FLIPSKY_VESC42.hex`

Connect:
- Motor phases
- Encoder/sensor signals
- Power supply
- Optional brake resistor

> ⚠️ **Wiring Notes:** 
> - Always double-check the **motor phase order**.
> - Never plug or unplug motor/encoder connectors while the board is powered.

---

## 📊 Design Characteristics (Pros & Cons)

Choosing ODrive Mini or VESC offers a streamlined and reliable FFB platform. However, the fixed hardware design introduces specific limitations.

### ✅ Advantages
- **Fixed Hardware Design:** GPIO mapping is hardware-defined and not configurable. This eliminates pin-mapping errors and makes it a **plug-and-play FFB solution**.
- **Optimized FOC Implementation:** Uses **6PWM Field-Oriented Control (FOC)** by default, with integrated low-side current sensing. Supports both Torque (Current) and Voltage Control.
- **Stable and Predictable Performance:** Consistent behavior across different builds, suitable for long-term use.

### ⚠️ Limitations
- **Limited GPIO Expansion:** Custom GPIO assignment is **not supported**. You cannot directly connect external buttons, shifters, or handbrakes.
- **Limited Additional Axes:** Only supports **Y, Z, RX**, and **RY** (VESC only) as additional inputs. These are **ADC-based sensors only** (potentiometers/analog hall sensors for throttle/brake).
- **License Binding:** FFB license activation is **bound to the MCU/board**. If the board is permanently damaged, a new license is required for the replacement board. *(Note: Non-FFB features remain free).*

---
## 🚀 Next Steps

➡️ Continue to **[Hardware & Wiring](Hardware-Wiring)** for general components (buttons, encoders, etc).  
➡️ Continue to **[License Activation](licenseActivation)** to enable Force Feedback features.