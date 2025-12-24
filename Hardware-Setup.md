# Hardware Setup

The **EMCFFBV2** firmware provides flexible GPIO configuration to support a wide range of sensors, motor drivers, and peripherals.  
This page explains how to perform the **initial hardware setup** using the **EMCFFBV2 Utility**.

> ⚠️ **Important**
> - This page is intended **ONLY for first-time hardware setup** or **when hardware/wiring changes**
> - If you only modify software parameters, use **Save to Flash** on System Hardware Tab
> - Use **Save then Reboot** **only** when GPIO or peripheral configuration changes

---

## Access Hardware Settings
Open **Settings** by clicking the gear icon in the top-right corner.

![Settings Icon](images/UtilityGearIcon.JPG)

<img width="1282" alt="FirstSetup" src="https://github.com/user-attachments/assets/cded1e43-8404-4554-a310-c7207ecd646d" />

---

## Supported Boards & Pin Mapping

### LOLIN ESP32-S2 Mini
| GPIO | ADC | PWM | IO |
|------|-----|-----|----|
| 1 – 18 | ✅ | ✅ | ✅ |
| 21+ | ❌ | ✅ | ✅ |

### ESP32-S3 DevKit C1
| GPIO | ADC | PWM | IO |
|------|-----|-----|----|
| 1 – 18 | ✅ | ✅ | ✅ |
| 21+ | ❌ | ✅ | ✅ |

---

## ESP32 ADC Groups

ESP32 platforms provide **two internal ADC groups**.  
Correct ADC grouping is **critical**, especially when using **LOW-SIDE current sensing**.

| ADC Group | GPIO Range | Recommended Use |
|----------|------------|-----------------|
| **ADC1** | GPIO 1 – 9 | Current sensing |
| **ADC2** | GPIO 10 – 18 | Analog sensors |

<img width="430" alt="ADC1_2" src="https://github.com/user-attachments/assets/a843eca8-468d-4b5c-9de6-d7de65ba1e5a" />

---

## WiFi Configuration (ESP32 Only)

> 📡 **WiFi is supported ONLY on ESP32-S2 and ESP32-S3**  
> ❌ **WiFi is NOT available on STM32F4 (ODRIVE MINI)**

### Enable WiFi
- Allows connection via EMCFFBV2 Utility
- Enables monitoring and network configuration

### WiFi Settings
- **SSID**: Your local router SSID
- **Password**: Router password

### Fallback Access Point
If the device fails to connect:
- EMCFFBV2 automatically creates a fallback AP  
- Default SSID: `EMCFFBV2 AP`
---

## Simulation Mode

Select the simulation mode **before configuring GPIO pins**:

- **Gamepad Mode**  
  Non-FFB HID devices

- **Driving Simulator Mode**  
  One FFB axis on **Axis X**

- **Flight Simulator Mode**  
  Two FFB axes on **Axis X and Axis Y**

---

## GPIO Pin Configuration

### Pin Modes
| Pin Mode | Description |
|--------|-------------|
| Not Set | No function assigned |
| Button Gnd / Vcc | Button input |
| Button Row / Column | Button matrix |
| Analog Axis | Analog input |
| Analog To Button | Analog → button |
| Analog X / Y Shifter | Shifter input |
| Vsense | Voltage sensing |
| Brake Resistor | Brake control |
| Encoder1 / Encoder2 A/B/I | Encoder inputs |
| Drv1 / Drv2 PWM A–D | Motor PWM |
| Drv1 / Drv2 Csense A–C | Current sensing |
| Drv1 / Drv2 En | Driver enable |
| SPI / I2C | Communication |
| Led Neopixel | RGB LED control |

---

## Motor Driver Configuration

### Driver Modes
| Driver Mode | Required Pins |
|------------|----------------|
| **1PWM 1DIR** | `DRV_PWM_A` + `DRV_PWM_B` |
| **1PWM 2DIR** | `DRV_PWM_A` + `DRV_PWM_B` + `DRV_PWM_C` |
| **2PWM** | `DRV_PWM_A` + `DRV_PWM_B` |
| **3PWM (BLDC)** | `DRV_PWM_A` + `DRV_PWM_B` + `DRV_PWM_C` |

---

### Current Sense
- **INLINE** or **LOWSIDE**
- ⚠️ **Supported ONLY for 3PWM (BLDC motor) mode**
- Ignored for:
  - 1PWM1DIR
  - 1PWM2DIR
  - 2PWM

### Motor Parameters
- **Poles**  
  Required only for **3PWM (BLDC)** mode
- **Frequency**  
  PWM switching frequency

### Current Sensor Type
- **OPAMP** – External shunt amplifier  
  Examples: `INA240`, `DRV8301`, `DRV8320`, `DRV8323`
- **HALL EFFECT** – Hall-based sensor  
  Examples: `ACS712`, `ACS758`, `ACS770`

| Parameter | Used When |
|---------|-----------|
| Ratio (mV/A) | HALL EFFECT only |
| Shunt (Ω) | OPAMP only |
| Gain (V/V) | OPAMP only |

---

## Examples (Developer Recommended)

### 1. Encoder + Motor Driver (FFB Axis)
<img width="1190" alt="SetEncoderDrv" src="https://github.com/user-attachments/assets/1ab38c5d-53fe-4f47-8aaf-e2d258b79c90" />

**Best Practices**
- Use **higher GPIO numbers** for PWM & encoder
- Avoid using ADC pins for PWM or encoder
- Reserve ADC pins for current sensing or analog inputs

---

### 2. Non-FFB Axis (Analog Only)
<img width="1244" alt="setAnalogAxis" src="https://github.com/user-attachments/assets/0755cd4c-2141-4f24-9277-8221357c6296" />

---

## ⚠️ ADC Rules for LOW-SIDE Current Sensing

<img width="1246" alt="setCsense" src="https://github.com/user-attachments/assets/5ab1dc23-5418-4fc4-8dd0-a3a84db31bd1" />
<img width="1145" alt="CsenseConflicts" src="https://github.com/user-attachments/assets/1c33c445-a785-4711-ab21-816d32ae2d7e" />

### LOW-SIDE Behavior
- Csense on **ADC1** → ADC1 dedicated to current sensing
- Csense on **ADC2** → ADC2 dedicated to current sensing

❌ NOT allowed on same ADC:
- Analog Axis
- Vsense
- Analog Shifter
- Analog To Button

✅ Allowed:
- Buttons
- PWM
- Encoder
- Driver Enable

### INLINE Mode
✅ No ADC restriction  
Analog inputs and current sensing can be freely mixed

---

## Recommended Configuration Order
1. Assign **current sensing pins first**
2. Ensure all Csense pins use the **same ADC group**
3. Reserve that ADC group for current sensing only
4. Assign remaining GPIOs for buttons, LEDs, SPI, I2C

---

## Save Configuration
After verifying all hardware settings:
- Click **Save then Reboot**
- Configuration is stored
- Firmware reinitializes hardware using saved settings

<img width="1276" alt="main" src="https://github.com/user-attachments/assets/b3514cbd-0915-4afc-a2bb-1f7be7c3f852" />

---

### ✅ Summary of Best Practices
- Assign **current sensing first**
- Avoid PWM & encoder on ADC pins
- Keep LOW-SIDE sensing isolated per ADC group
- Use INLINE sensing for maximum flexibility

---

### Accessing the Web Interface
After completing WiFi configuration:

1. Check the **IP address** displayed in the **EMCFFBV2 Utility**
2. Open a web browser on:
   - Your **computer**, or
   - Your **mobile phone**
3. Enter the IP address in the browser address bar

> ⚠️ **Important:**  
> The device and your browser **must be connected to the same network**.

Once connected, the **EMCFFBV2 Web Interface** will be available for monitoring and basic configuration.

<img width="499" height="968" alt="EMCWebUtility" src="https://github.com/user-attachments/assets/437c686c-3e65-44ba-93ca-da49233f3bfe" />
---


## Next Steps
➡️ Continue to [Axis Configuration](Axis-Configuration)

---

**Happy building! 🚀**
