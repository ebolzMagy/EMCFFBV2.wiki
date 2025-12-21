# Sensor Selection Guide

Choosing the right sensor is critical for achieving good performance, accuracy, and responsiveness in **Force Feedback (FFB)** systems.

This guide explains the **supported sensor types** in EMCFFBV2, along with their **advantages, limitations, and recommended use cases**.

---

## Overview

| Sensor Type | Interface | Absolute / Incremental | FFB Suitability |
|------------|----------|------------------------|-----------------|
| Potentiometer | ADC | Absolute | ❌ Not recommended |
| ABI Encoder | A/B | Incremental | ✅ **Recommended** |
| AS5600 | I2C | Absolute | ⚠️ Limited |
| MT6701 | I2C | Absolute | ⚠️ Limited |
| SPI Magnetic Encoder | SPI | Absolute | 🚧 Under Development |

---

## 1. Potentiometer (ADC Sensor)

![Potentiometer](https://github.com/user-attachments/assets/564507ff-d4e5-4534-bce1-32815441f769)

Potentiometers are simple analog sensors commonly used for non-FFB axes such as pedals, throttle, brake, or clutch.

### Pros
- Simple wiring
- Low cost
- Easy to configure

### Cons
- Mechanical wear over time
- Limited resolution
- Electrical noise
- **Not suitable for Force Feedback axis**

### Recommended Use
- Pedals
- Throttle / brake / clutch
- Non-FFB auxiliary axes

---

## 2. ABI Incremental Encoder (A/B)

![ABI Encoder](https://github.com/user-attachments/assets/ace395b7-fda4-4132-bd12-ceca0b085f17)

ABI encoders provide high-resolution incremental position feedback and are the **preferred sensor type for FFB applications**.

### Pros
- Very low latency
- High resolution
- Excellent noise immunity
- Best response for real-time FFB control

### Cons
- Requires homing or zero calibration
- More complex wiring than ADC
- Mechanical mounting must be precise

### Recommended Use
- FFB steering wheel axis
- High-performance control loops
- Direct drive systems

> ✅ **Strongly Recommended for EMCFFBV2 Force Feedback axis**

---

## 3. I2C Magnetic Encoders

I2C magnetic encoders provide absolute position feedback using a contactless magnet-based sensing method.

> ⚠️ **Important Note**  
> I2C sensors can **slow down the MCU** if read at high frequency.  
> For BLDC motors, magnet placement must be **perfectly centered** to avoid eccentric angle errors, which can severely affect FFB smoothness.

---

### AS5600

![AS5600](https://github.com/user-attachments/assets/2725c50c-6ba2-421e-92fd-83e926c7a823)

**Interface:** I2C  
**Resolution:** 12-bit (4096 steps)

#### Pros
- Absolute position sensing
- Easy to use
- Low cost

#### Cons
- Limited resolution
- I2C bus latency
- Sensitive to magnet alignment
- Not suitable for high-speed FFB loops

#### Recommended Use
- Low-speed axes
- Experimental builds
- Non-critical absolute position sensing

---

### MT6701

![MT6701](https://github.com/user-attachments/assets/2ace12a5-9e1c-4e92-ad03-cb80ae114c87)

**Interface:** I2C  
**Resolution:** 14-bit (16384 steps)

#### Pros
- Higher resolution than AS5600
- Absolute position output
- Contactless sensing

#### Cons
- Still limited by I2C bandwidth
- Highly sensitive to magnet eccentricity
- Not ideal for high-performance FFB

#### Recommended Use
- Medium-resolution absolute axes
- When higher resolution than AS5600 is required
- Applications where ABI encoder is not possible

---

## 4. SPI Magnetic Encoders

SPI magnetic encoders offer fast and deterministic communication, making them ideal for real-time motor control and FFB systems.

> 🚧 **Under Development**  
> SPI encoder support is currently under development and not yet available in EMCFFBV2 firmware.

### Expected Pros
- Very low latency
- High update rate
- Excellent noise immunity
- Suitable for high-performance FFB

### Expected Cons
- More complex wiring
- Requires dedicated SPI bus
- Firmware support still in progress

---

## Sensor Recommendation Summary

| Application | Recommended Sensor |
|------------|-------------------|
| FFB Steering Wheel | ABI Encoder |
| Pedals / Throttle | Potentiometer |
| Absolute Low-Speed Axis | AS5600 |
| Higher Resolution Absolute Axis | MT6701 |
| Future High-End FFB | SPI Magnetic Encoder |

---

## Final Recommendation

For **best Force Feedback performance**, use:
- **ABI Incremental Encoder** for the main FFB axis
- Avoid I2C sensors for high-speed or high-torque FFB systems
- Use potentiometers only for non-FFB axes

---

## **Next Steps**

➡️ Continue to [Motor & Driver Support Guide](Motor-&-Driver-Support-Guide)

## **Need Help?**
If you have any questions or need assistance, feel free to visit the [Discussions](https://github.com/ebolzMagy/EMCFFBV2/discussions) section. We're here to help!

---

**Happy building!** 🚀