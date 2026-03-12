# Supported Boards

EMCFFBV2 firmware is designed to run on selected **ESP32** and **STM32** microcontroller boards that provide:

- **Native USB support**
- **Sufficient processing performance**
- **Reliable real-time motor control capabilities**

These requirements are essential for implementing **USB HID Force Feedback (FFB)** devices with low latency and stable communication.

This page lists all **officially supported boards** along with their key specifications and recommended use cases.

---

# Overview

| Board | MCU | Native USB | Status |
|------|-----|------------|--------|
| LOLIN S2 Mini | ESP32-S2 | Yes | ✅ Supported |
| ESP32-S3 DevKit C1 | ESP32-S3 | Yes | ✅ Supported |
| Blackpill STM32F401CCU6 | STM32F401CCU6 | Yes | ✅ Supported |
| Blackpill STM32F411CEU6 | STM32F411CEU6 | Yes | ✅ Supported |
| ODRIVE MINI | STM32F405RGT6 | Yes | ✅ Supported |
| FLIPSKY VESC 4.2 | STM32F405RGT6 | Yes | ✅ Supported |

---

# LOLIN S2 Mini

![LOLIN S2 Mini](images/LOLIN_S2_MINI.jpg)

The **LOLIN S2 Mini** is a compact and cost-effective ESP32-S2 development board suitable for **entry-level Force Feedback projects** and experimental builds.

## Specifications

- **MCU:** ESP32-S2  
- **CPU:** Xtensa LX7 (Single Core)  
- **Clock Speed:** Up to 240 MHz  
- **Flash:** 4 MB  
- **SRAM:** 320 KB  
- **USB:** Native USB 1.1 (Full Speed)  
- **GPIO:** ~27  
- **ADC:** 13-bit SAR ADC  
- **PWM:** LEDC (up to 8 channels)  
- **Operating Voltage:** 3.3 V  

## EMCFFBV2 Notes

- Suitable for **single-axis FFB systems**
- Limited real-time performance compared to STM32 platforms
- Recommended for **entry-level builds or prototyping**

---

# ESP32-S3 DevKit C1

![ESP32-S3 DevKit C1](images/EPS32_S3_DEVKIT_CLONE.jpg)

The **ESP32-S3 DevKit C1** offers improved processing power and dual-core architecture, making it more suitable for **advanced FFB applications**.

## Specifications

- **MCU:** ESP32-S3  
- **CPU:** Xtensa LX7 (Dual Core)  
- **Clock Speed:** Up to 240 MHz  
- **Flash:** 8–16 MB (module dependent)  
- **SRAM:** 512 KB + optional PSRAM  
- **USB:** Native USB OTG (Full Speed)  
- **GPIO:** ~45  
- **ADC:** 13-bit SAR ADC  
- **PWM:** LEDC + MCPWM  
- **Operating Voltage:** 3.3 V  

## EMCFFBV2 Notes

- Recommended for **high-performance FFB**
- Better USB stability under heavy HID traffic
- Suitable for **future multi-axis FFB support**

---

# Blackpill STM32F401CCU6

<img width="279" height="720" alt="F401Board" src="https://github.com/user-attachments/assets/2ee4c7e0-e9ab-454c-b94f-602477162e89" />

The **Blackpill STM32F401CCU6** is a widely available STM32 development board that provides **native USB support and good real-time performance** for motor control applications.

## Specifications

- **MCU:** STM32F401CCU6  
- **CPU:** ARM Cortex-M4  
- **Clock Speed:** Up to 84 MHz  
- **Flash:** 256 KB  
- **SRAM:** 64 KB  
- **USB:** USB 2.0 Full Speed (Device)  
- **Timers:** Advanced timers suitable for PWM motor control  
- **ADC:** 12-bit ADC  
- **Operating Voltage:** 3.3 V  

## EMCFFBV2 Notes

- Good choice for **low-cost STM32 builds**
- Suitable for **basic to intermediate FFB systems**
- Limited RAM compared to STM32F4 high-end variants

---

# Blackpill STM32F411CEU6

<img width="279" height="720" alt="F401Board" src="https://github.com/user-attachments/assets/2ee4c7e0-e9ab-454c-b94f-602477162e89" />

The **Blackpill STM32F411CEU6** provides improved performance compared to the F401 variant while maintaining the same compact form factor.

## Specifications

- **MCU:** STM32F411CEU6  
- **CPU:** ARM Cortex-M4F  
- **Clock Speed:** Up to 100 MHz  
- **Flash:** 512 KB  
- **SRAM:** 128 KB  
- **USB:** USB 2.0 Full Speed (Device)  
- **Timers:** Advanced timers for motor control  
- **ADC:** 12-bit ADC  
- **Operating Voltage:** 3.3 V  

## EMCFFBV2 Notes

- Recommended **STM32 entry platform**
- More RAM and flash than STM32F401
- Good balance between **cost and performance**

---

# ODRIVE MINI (STM32F405RGT6)

![ODRIVE MINI](https://github.com/user-attachments/assets/0a8c915f-be0b-4e4d-9568-a8dfdc8b42d0)

The **ODRIVE MINI** is an STM32-based motor control board designed for **high-performance real-time control applications**.

## Specifications

- **MCU:** STM32F405RGT6  
- **CPU:** ARM Cortex-M4F  
- **Clock Speed:** Up to 168 MHz  
- **Flash:** 1 MB  
- **SRAM:** 192 KB  
- **USB:** USB 2.0 Full Speed (Device)  
- **Timers:** Advanced timers (FOC capable)  
- **ADC:** Multiple 12-bit ADC channels  
- **Motor Driver:** Onboard motor control circuitry  
- **Operating Voltage:** 3.3 V logic  

## EMCFFBV2 Notes

- Excellent **low-latency motor control**
- Suitable for **high-torque direct drive wheels**
- Recommended for **professional-grade FFB systems**

---

# FLIPSKY VESC 4.2 (STM32F405RGT6)

<img width="301" height="491" alt="FlipskyVesc" src="https://github.com/user-attachments/assets/be4a5762-38f6-4c3a-b130-a82f9f9bf9b9" />

The **FLIPSKY VESC 4.2** is a widely used open-source motor controller platform based on the **STM32F405** MCU.

## Specifications

- **MCU:** STM32F405RGT6  
- **CPU:** ARM Cortex-M4F  
- **Clock Speed:** Up to 168 MHz  
- **Flash:** 1 MB  
- **SRAM:** 192 KB  
- **USB:** USB 2.0 Full Speed  
- **Motor Driver:** Integrated high-power MOSFET stage  
- **Current Sensing:** Built-in current sensors  
- **Operating Voltage:** Board dependent  

## EMCFFBV2 Notes

- Designed for **high-power BLDC motor control**
- Excellent candidate for **direct drive FFB systems**
- Provides **integrated motor driver hardware**

---

# Board Selection Guide

| Application | Recommended Board |
|-----------|------------------|
| Entry-level FFB wheel | LOLIN S2 Mini |
| Advanced FFB wheel | ESP32-S3 DevKit C1 |
| Budget STM32 build | Blackpill STM32F401 |
| Budget STM32 build | Blackpill STM32F411 |
| Integrated Motor Driver  | ODRIVE MINI |
| Integrated Motor Driver | FLIPSKY VESC 4.2 |

---

# Notes & Limitations

- Only boards with **native USB support** are compatible.
- Boards that rely on **USB-to-UART bridges** cannot be used as HID FFB devices.
- Final FFB performance depends on several factors:

  - Motor driver hardware  
  - Sensor resolution and latency  
  - Control loop frequency  
  - Firmware configuration  

---

# Future Support

Additional boards may be supported in future releases if they meet the following requirements:

- Native **USB HID capability**
- Stable **USB stack for DirectInput Force Feedback**
- Sufficient **real-time motor control performance**

---

# Next Steps

➡️ Continue to **[Sensor Selection Guide](Sensor-Selection-Guide)**

---

# Need Help?

If you have any questions or need assistance, please visit the  
**[Discussions](https://github.com/ebolzMagy/EMCFFBV2/discussions)** section.

We are happy to help!

---

**Happy building! 🚀**