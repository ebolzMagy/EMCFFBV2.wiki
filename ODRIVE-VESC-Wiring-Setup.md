## ODRIVE OR VESC FIRST SETUP

<img width="1280" alt="enterMotor" src="https://github.com/user-attachments/assets/60af9578-615b-411e-b328-5267e003f78d" />

<img width="400" alt="First Setup – ODrive Mini" src="https://github.com/user-attachments/assets/3788795a-82e5-4418-9ed2-4bfe6f50422d" />

Before connecting the motor and encoder, **basic motor parameters must be configured correctly**.

This step is **mandatory** to prevent incorrect rotation, unstable behavior, or potential hardware damage.

---

### Initial Configuration Steps

1. **Set Encoder CPR**

- Configure the correct **Counts Per Revolution (CPR)** according to your encoder specification.
- An incorrect CPR value will result in:

  - Wrong motor position  
  - Unstable Force Feedback  
  - Calibration failure  

---

2. **Set PWM Frequency**

- Select an appropriate **PWM frequency** for your motor driver.
- Recommended values: **20–40 kHz**
- Higher frequency reduces audible noise but increases switching losses.

---

3. **Set Motor Pole Pairs**

- Enter the correct **pole pairs** value for your motor.
- This is critical for BLDC motors using FOC.

Using the wrong pole pair count will cause:

- Low torque  
- Overheating  
- Unstable or jerky motion  

---

4. **Reinitialize the Motor**

Click **Reinit Motor and Reboot** to apply all parameter changes and reboot the board.

---

5. **Power Off the Board**

Turn off power **before proceeding to wiring**.

This prevents accidental short circuits or driver damage.

---

# WIRING

## ODrive Mini — External Encoder Wiring

<img width="1280" alt="ODRIVE Wiring Diagram Encoder" src="https://github.com/user-attachments/assets/3eb18fac-566c-4136-9e95-a092b92367e4" />

This wiring configuration is used when the firmware installed is:

```
EMCFFBV2_ODRIVE_MINI_ENCODER.hex
```

After completing the **First Setup**, you can safely connect:

- Motor phases  
- Encoder signals  
- Power supply  
- Brake resistor  

---

## ODrive Mini — Internal AS5047 Magnetic Sensor

<img width="1280" alt="OdriveAS5047" src="https://github.com/user-attachments/assets/84e69d2e-ba6e-40c7-afd3-71b18f948123" />

This configuration is used when flashing the firmware:

```
EMCFFBV2_ODRIVE_MINI_AS5047.hex
```

The **AS5047 magnetic encoder sensor** is already integrated on the board.

Important installation notes:

- The **magnet must be placed exactly on the motor shaft center**.
- The **AS5047 chip must be perfectly aligned with the magnet**.
- Incorrect alignment may cause:
  - Position jitter
  - Encoder errors
  - Unstable FFB behavior

Ensure the magnet is mounted securely and rotates concentrically with the motor shaft.

---

## FLIPSKY VESC 4.2 Wiring

<img width="1280" alt="VESC-Wiring" src="https://github.com/user-attachments/assets/51fd6494-1d12-4e28-a0a0-3b130cae79a6" />

This wiring diagram applies when using VESC BOARD with firmware files:

```
EMCFFBV2_FLIPSKY_VESC42.hex
```

Connect the following components:

- Motor phases  
- Encoder or sensor signals (depending on configuration)  
- Power supply  
- Optional brake resistor (if supported)

---

### Important Wiring Notes

- Always double-check **motor phase order**.
- Ensure **encoder wiring is correct**.
- Never plug or unplug **motor or encoder connectors while the board is powered**.

---

## ODrive Mini/ VESC – Design Characteristics (Pros & Cons)

Using **ODrive Mini/ VESC (STM32F405)** with EMCFFBV2 offers a streamlined and reliable Force Feedback platform.

However, its fixed hardware design also introduces several limitations that should be considered before building your system.

---

### ✅ Advantages

#### Fixed Hardware Design

- GPIO mapping is **hardware-defined and not configurable**.
- This eliminates pin-mapping errors and significantly simplifies setup.
- Ideal for users who want a **plug-and-play FFB solution** with minimal configuration.

---

#### Optimized FOC Implementation

- Uses **6PWM Field-Oriented Control (FOC)** by default.
- **Low-side current sensing** is integrated and pre-configured.
- Supports **Torque (Current) Control** and **Voltage Control**.

When using **Voltage Control**, EMCFFBV2 can approximate torque behavior by utilizing motor parameters such as:

- KV  
- Phase resistance  
- Phase inductance  

When these parameters are correctly configured in the **EMCFFBV2 Utility**, voltage output is dynamically adjusted to closely match the expected torque response.

---

#### Stable and Predictable Performance

- Fixed hardware and firmware configuration reduce variability.
- Ensures consistent behavior across different builds.
- Suitable for long-term use in steering wheel applications.

---

### ⚠️ Limitations

#### Limited GPIO Expansion

- Custom GPIO assignment is **not supported**.
- No direct support for:

  - Buttons  
  - Shifters  
  - Handbrakes  
  - External digital inputs  

Exposed pins are intentionally limited to maintain system stability.

---

#### Limited Additional Axis Support

Only **Y, Z, and RX axes and RY axes(VESC ONLY)** are available as additional inputs.

These axes support **ADC-based sensors only**, such as:

- Potentiometers  
- Analog hall sensors  

Suitable for:

- Throttle  
- Brake  
- Clutch pedals  

---

#### License Binding to Hardware

FFB license activation is **bound to the MCU / board**.

If the MCU or board is permanently damaged:

- A **new FFB license is required** for a replacement board.

This does not affect users who operate EMCFFBV2 **without FFB**, as non-FFB features remain free.

---

### Summary

ODrive Mini/VESC provides a **clean, reliable, and simplified FFB platform**, especially well-suited for users who want **high-quality torque control without complex hardware configuration**.

If your project requires extensive I/O flexibility or modular expansion, a more general-purpose board (ESP32) may be a better choice.

---

## Next Steps

➡️ Proceed to **[License Activation](licenseActivation)** to enable Force Feedback features.