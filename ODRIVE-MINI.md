# Firmware Installation

This guide explains how to flash the EMCFFBV2 firmware onto an **ODRIVE MINI (STM32F4)** board using either **DFU Bootloader** or **ST-LINK**.

---

## Step 1: Prepare Your Hardware

1. Ensure you are using an **ODRIVE MINI** board.

   <img width="452" height="432" alt="ODRIVE MINI" src="https://github.com/user-attachments/assets/e3c12dbf-1d42-4dc3-a556-c3f1962bad47" />

2. Download and install **STM32CubeProgrammer** (including required drivers):  
   👉 https://www.st.com/en/development-tools/stm32cubeprog.html

3. Download the latest **EMCFFBV2 Utility** from the Releases page:  
   👉 https://github.com/ebolzMagy/EMCFFBV2/releases  

   Extract the package to a convenient location on your computer.

---

## Step 2: Flashing the Firmware

You can flash the firmware using one of the following methods:

---

### Method 1: DFU (STM32 USB Bootloader)

1. Put the ODRIVE MINI into **DFU mode**:
   - Connect a **USB Type-C cable** between the board and your computer.
   - Hold the **BOOT** button.
   - Power on the board (turn on the PSU).
   - Release the BOOT button.

   The device should appear as **STM32 BOOTLOADER** in Device Manager.

   <img width="1280" alt="DFU Mode" src="https://github.com/user-attachments/assets/33b86909-f0c6-4efb-bd9c-ef8715d8f3d8" />

2. Open `STM32CubeProgrammer.exe`  
   (usually located at `C:\Program Files\STM32CubeProgrammer\bin`).

   - Select **USB**
   - Click **Connect**

   <img width="1280" alt="DFU Connect" src="https://github.com/user-attachments/assets/bd78c4e3-29ab-4f33-8311-c5301fa73613" />

3. **Erase the device memory**

   <img width="1280" alt="Erase Device" src="https://github.com/user-attachments/assets/ac08f0fd-1c66-49a0-bdab-727b2150b772" />

4. Click **Open File** and select the correct firmware file located in:  
   `EMCFFBV2Utility/firmwareFiles/STM32`

   <img width="1280" alt="Select Firmware" src="https://github.com/user-attachments/assets/9700ad66-97fa-48bb-90d0-9ed71619dc30" />

5. Click **Download** and wait until the flashing process is completed.

   <img width="1280" alt="Flashing" src="https://github.com/user-attachments/assets/cf28ccd8-18b8-48b9-910c-0f080a77f248" />

6. After flashing is complete:
   - Wait about **10 seconds**
   - Power-cycle the board if needed

   The device should now appear as **EMCFFBV2** in `joy.cpl`.

   <img width="1280" alt="Flash Complete" src="https://github.com/user-attachments/assets/5e04cc0c-a203-463c-95ed-fd9237c405ca" />

---

### Method 2: ST-LINK (Recommended)

1. Connect the **ST-LINK V2** to the ODRIVE MINI. **Do not connect the power PSU and usb type C**

   <img width="1280" alt="STLINK Connection" src="https://github.com/user-attachments/assets/85f091f6-8a5c-4358-ac25-f4076c859767" />

2. Open **STM32CubeProgrammer**:
   - Select **ST-LINK**
   - Click **Connect**

   <img width="1280" alt="STLINK Connect" src="https://github.com/user-attachments/assets/bcec994d-eca6-4298-a255-651ba36554b3" />

3. Repeat **Erase** and **Download** steps as described in **Method 1**.

---

## Flashing Verification

Flashing is considered successful if:

- The device appears as **EMCFFBV2** in `joy.cpl`
- The **EMCFFBV2 Utility** detects the device correctly
- Firmware version and MCU information are displayed in the utility

---

## Troubleshooting

### Board Not Detected

- **DFU Mode**
  - Ensure the board is in bootloader mode
  - Confirm **STM32 BOOTLOADER** appears in Device Manager

- **ST-LINK**
  - Verify wiring connections
  - Ensure the ST-LINK drivers are installed correctly

### Flashing Failed

- Make sure the correct firmware file is selected
- Try a different USB cable or USB port
- Retry the erase process before flashing

### Device Not Appearing in `joy.cpl`

- Wait **30–60 seconds** after flashing
- Power-cycle the board
- Restart your computer if necessary

---

## FIRST SETUP

<img width="1280" alt="enterMotor" src="https://github.com/user-attachments/assets/60af9578-615b-411e-b328-5267e003f78d" />

<img width="400" alt="First Setup – ODrive Mini" src="https://github.com/user-attachments/assets/3788795a-82e5-4418-9ed2-4bfe6f50422d" />

Before connecting the motor and encoder, **basic motor parameters must be configured correctly**.  
This step is **mandatory** to prevent incorrect rotation, unstable behavior, or potential hardware damage.

### Initial Configuration Steps

1. **Set Encoder CPR**
   - Configure the correct **Counts Per Revolution (CPR)** according to your encoder specification.
   - An incorrect CPR value will result in:
     - Wrong motor position
     - Unstable Force Feedback
     - Calibration failure

2. **Set PWM Frequency**
   - Select an appropriate **PWM frequency** for your motor driver.
   - Recommended values: **20–40 kHz**
   - Higher frequency reduces audible noise but increases switching losses.

3. **Set Motor Pole Pairs**
   - Enter the correct **pole pairs** value for your motor.
   - This is critical for BLDC motors using FOC.
   - Using the wrong pole pair count will cause:
     - Low torque
     - Overheating
     - Unstable or jerky motion

4. **Reinitialize the Motor**
   - Click **Reinit Motor and Reboot** to apply all parameter changes and reboot the board.

6. **Power Off the Board**
   - Turn off power **before proceeding to wiring**.
   - This prevents accidental short circuits or driver damage.

---

## WIRING

<img width="1280" alt="ODRIVE Wiring Diagram" src="https://github.com/user-attachments/assets/3eb18fac-566c-4136-9e95-a092b92367e4" />

After completing the **First Setup**, you can safely connect:

- Motor phases
- Encoder signals
- Power supply
- Brake Resistor

### Important Wiring Notes
- Always double-check motor phase order.
- Ensure encoder wiring.
- Never plug or unplug motor or encoder connectors while the board is powered.

---

## ODrive Mini – Design Characteristics (Pros & Cons)

Using **ODrive Mini (STM32F405)** with EMCFFBV2 offers a streamlined and reliable Force Feedback platform.  
However, its fixed hardware design also introduces several limitations that should be considered before building your system.

---

### ✅ Advantages

#### Fixed Hardware Design
- GPIO mapping is **hardware-defined and not configurable**.
- This eliminates pin-mapping errors and significantly simplifies setup.
- Ideal for users who want a **plug-and-play FFB solution** with minimal configuration.

#### Optimized FOC Implementation
- Uses **6PWM Field-Oriented Control (FOC)** by default.
- **Low-side current sensing** is integrated and pre-configured.
- Supports **Torque (Current) Control** and **Voltage Control**.
- When using **Voltage Control**, EMCFFBV2 can approximate torque behavior by utilizing motor parameters such as:
  - KV
  - Phase resistance
  - Phase inductance
- When these parameters are correctly configured in the **EMCFFBV2 Utility**, voltage output is dynamically adjusted to closely match the expected torque response.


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
- Exposed pins are intentionally limited to maintain system stability.

#### Limited Additional Axis Support
- Only **Y, Z, and RX axes** are available as additional inputs.
- These axes support **ADC-based sensors only**, such as:
  - Potentiometers
  - Analog hall sensors
- Suitable for:
  - Throttle
  - Brake
  - Clutch pedals

#### License Binding to Hardware
- FFB license activation is **bound to the MCU / board**.
- If the MCU or board is permanently damaged:
  - A **new FFB license is required** for a replacement board.
- This does not affect users who operate EMCFFBV2 **without FFB**, as non-FFB features remain free.

---

### Summary

ODrive Mini provides a **clean, reliable, and simplified FFB platform**, especially well-suited for users who want **high-quality torque control without complex hardware configuration**.  
If your project requires extensive I/O flexibility or modular expansion, a more general-purpose board (ESP32) may be a better choice.

---


## Next Steps

➡️ Proceed to **[License Activation](licenseActivation)** to enable Force Feedback features.
