# Motor & Driver Support Guide

## Supported Motors

EMCFFBV2 is designed to work with a wide range of motors commonly used in **Force Feedback (FFB)** and **direct drive motion control systems**.

The specifications listed below are **typical / estimated values** intended as reference for configuration and tuning.  
Actual motor parameters may vary depending on manufacturer and model.

---

### AC Servo Motor (60ST – 140ST Series)

![AC Servo](https://github.com/user-attachments/assets/98852da9-ce2f-4538-8f12-767a15355e91)

Industrial AC servo motors are commonly used in **high-torque direct drive steering wheels**.

#### Typical Specifications
- **Motor Type**: PMSM / AC Servo
- **Pole Pairs**: 4 – 5
- **Phase Resistance**: 0.5 – 2.0 Ω
- **Phase Inductance**: 1 – 6 mH
- **KV Rating**: 20 – 60 KV
- **Nominal Voltage**: 24 – 220 V (driver dependent)
- **Torque Range**: 5 – 20 Nm+

#### Notes
- Excellent torque density and smoothness
- Ideal for **high-end Direct Drive FFB systems**

---

### Hoverboard Motor (BLDC Outrunner)

![Hoverboard Motor](https://github.com/user-attachments/assets/cfaa258c-c25f-407f-a0fa-f413a29caa11)

Hoverboard motors are large-diameter BLDC outrunner motors, widely used in DIY FFB wheels due to their high torque capability.

#### Typical Specifications
- **Motor Type**: BLDC Outrunner
- **Pole Pairs**: 15
- **Phase Resistance**: 50 – 150 mΩ
- **Phase Inductance**: 100 – 300 µH
- **KV Rating**: 20 – 35 KV
- **Nominal Voltage**: 36 – 48 V
- **Torque Capability**: High (low-speed optimized)

#### Notes
- Very high torque at low RPM
- Requires **FOC control** for smooth operation
- Sensor alignment (encoder / magnetic) is critical
- Popular choice for **DIY Direct Drive steering wheels**

---

### Generic BLDC Motor

Generic BLDC motors include inrunners and outrunners used in robotics, CNC, and motion control.

#### Typical Specifications
- **Motor Type**: BLDC
- **Pole Pairs**: 4 – 14
- **Phase Resistance**: 100 mΩ – 2 Ω
- **Phase Inductance**: 50 µH – 5 mH
- **KV Rating**: 50 – 1000 KV
- **Nominal Voltage**: 12 – 48 V

#### Notes
- Torque quality depends on KV and pole count
- Encoder-based feedback strongly recommended

---

### Generic Brushed DC Motor

![DC Motor](https://github.com/user-attachments/assets/37a2a598-79ea-4bab-adc0-0061e566ee78)

Brushed DC motors are supported for entry-level or experimental FFB systems.

#### Typical Specifications
- **Motor Type**: Brushed DC
- **Pole Pairs**: N/A
- **Resistance**: 0.5 – 5 Ω
- **Inductance**: 100 µH – 5 mH
- **KV Rating**: 100 – 1000 KV
- **Nominal Voltage**: 12 – 48 V

#### Notes
- Simple control and wiring
- No torque-based control
- Limited realism for FFB
- Suitable for **budget builds only**

---

## Motor Selection Summary

| Motor Type | Control Mode | FFB Quality | Recommended Use |
|-----------|-------------|------------|-----------------|
| AC Servo | 3PWM FOC | ⭐⭐⭐⭐⭐ | DIY Direct Drive |
| Hoverboard BLDC | 3PWM FOC | ⭐⭐⭐⭐☆ | DIY Direct Drive |
| Generic BLDC | 3PWM FOC | ⭐⭐⭐☆ | Mid-range FFB |
| Brushed DC | PWM / DIR | ⭐⭐☆☆ | Entry-level / testing |

---

> ⚠️ **Important**  
> For realistic Force Feedback:
> - Current Sensing
> - Low KV
> - Encoder-based feedback  
> are more important than raw motor power.

--- 


EMCFFBV2 supports multiple **motor driver topologies** for both **brushed DC motors** and **brushless DC (BLDC) motors**, allowing flexibility across different Force Feedback (FFB) hardware designs.

This page explains each supported motor control mode, compatible drivers, limitations, and recommended use cases.

---
## Overview

| Control Mode | Motor Type | FFB Suitability | Current Sensing |
|-------------|-----------|-----------------|-----------------|
| 1PWM / 1DIR | Brushed DC | ⚠️ Limited | ❌ Not Supported |
| 1PWM / 2DIR | Brushed DC | ⚠️ Limited | ❌ Not Supported |
| 2PWM | Brushed DC | ⚠️ Limited | ❌ Not Supported |
| 3PWM (FOC) | BLDC | ✅ **Recommended** | ✅ Supported |

---

## 1PWM / 1DIR (Brushed DC Motor)

**1PWM / 1DIR** uses one PWM signal for speed control and one direction pin to control motor rotation.

### Characteristics
- Simple wiring
- Widely supported by DC motor drivers
- Suitable for low to medium torque applications

### Limitations
- No current feedback
- Limited torque control accuracy
- Reduced FFB fidelity compared to FOC systems

### Current Sensing
❌ **Not supported in EMCFFBV2**

---

### Compatible Driver Example  
**CYTRON MD20A**

![CYTRON MD20A](https://github.com/user-attachments/assets/711e43c1-37e8-4b5f-a8ce-dd4c0e3cf557)

**Notes**
- Reliable and easy to use
- Good for experimental FFB or low-cost builds
- Not recommended for high-end steering wheels

---

## 1PWM / 2DIR (Brushed DC Motor)

This mode uses one PWM signal and two direction pins, typically controlling a full H-bridge.

### Characteristics
- Better direction control
- Common in automotive-grade drivers
- Simple implementation

### Limitations
- No torque-based control
- No current feedback
- Less smooth FFB response

### Current Sensing
❌ **Not supported in EMCFFBV2**

---

### Compatible Driver Example  
**VNHSP30**

![VNHSP30](https://github.com/user-attachments/assets/20480cb5-26dc-41ce-b928-400aa38466ac)

**Notes**
- Integrated protection features
- Suitable for medium-power DC motors
- Still limited for high-quality FFB

---

## 2PWM (Brushed DC Motor)

**2PWM** mode controls motor direction and power using two PWM signals.

### Characteristics
- Improved control over direction
- Can achieve smoother output than 1PWM modes
- Widely used in high-current DC motor drivers

### Limitations
- No current or torque control
- PWM dead-time handling required
- Still limited for realistic FFB

### Current Sensing
❌ **Not supported in EMCFFBV2**

---

### Compatible Driver Example  
**BTS7960B**

![BTS7960B](https://github.com/user-attachments/assets/2926d4fb-107d-4a17-9351-fa28d80e7e5a)

**Notes**
- High current capability
- Popular in DIY projects
- Suitable for entry-level FFB wheels

---

## 3PWM (BLDC Motor – FOC)

**3PWM** mode enables **Field-Oriented Control (FOC)** for BLDC motors, offering precise torque control and smooth force feedback.

> ✅ **This is the recommended motor control method for EMCFFBV2**

### Characteristics
- True torque control
- Smooth and responsive FFB
- High efficiency
- Suitable for **Direct Drive** systems

### Requirements
- BLDC motor
- Position sensor (ABI encoder or magnetic encoder)
- Dedicated FOC-capable driver

### Current Sensing
✅ **Supported and recommended**

---

### Compatible Driver Examples

#### MKS SimpleFOC Shield

![MKS SimpleFOC Shield](https://github.com/user-attachments/assets/a19d4529-e6e8-4250-866c-93b8173d21e7)

**Notes**
- Designed for SimpleFOC ecosystem
- Suitable for single BLDC motor
- Good choice for prototyping

---

#### MKS Dual FOC Driver

![MKS Dual FOC](https://github.com/user-attachments/assets/1608bf49-64f6-477f-b252-d5ea6ae7a85c)

**Notes**
- Dual motor support
- High current capability
- Ideal for advanced FFB systems

---

## Motor & Driver Recommendation Summary

| Application | Recommended Motor | Driver Mode |
|------------|------------------|-------------|
| Entry-level FFB | Brushed DC | 2PWM |
| Budget DIY Wheel | Brushed DC | 1PWM / 2DIR |
| High-quality FFB | BLDC | 3PWM (FOC) |
| Direct Drive Wheel | BLDC | 3PWM (FOC) |

---

## Important Notes

- **Brushed DC modes do not support current sensing**, limiting torque accuracy.
- High-quality Force Feedback requires:
  - Torque-based control
  - Fast sensor feedback
  - Low-latency control loops
- **BLDC + FOC + Encoder** is the preferred architecture for realistic FFB.

---

## Future Development

- Advanced current sensing improvements
- More FOC driver support
- Expanded BLDC motor compatibility

## **Next Steps**

➡️ Continue to [Firmware Installation](Firmware-Installation)

---

### **Need Help?**
If you have any questions or encounter issues, visit the [Discussions](https://github.com/ebolzMagy/EMCFFBV2/discussions) section or check the [FAQ](faq) for more information.

