# Hardware & Wiring

This page provides the universal wiring reference for EMCFFBV2. All connections are based on the **Pin Mode** you assign in the Utility (Settings → Hardware).

> ℹ️ **PRO vs LITE:** If you are using the **LITE** version, your pinout is fixed. You only need to wire **1 FFB Axis, 2 Analog Axes, and 2 Buttons**. If you are using **PRO**, you can map any pin to any function.

---

## 🗺️ Master Wiring Diagram

Below is the complete universal wiring reference. Click the image to view it in full resolution.

[![EMCFFBV2 Master Wiring Diagram](images/EMCFFBV2Wiring.svg)](images/EMCFFBV2Wiring.svg)

> 💡 **Download:** Right-click the image and select "Save Image As..." to download the **SVG** version (scalable, lossless) for your personal documentation.

---

## 🔌 Component Wiring Examples

Based on the master diagram above, here is how to wire specific components:

### 1. Buttons & Matrix
- **Standard Buttons to GND (`BUTTON_GND`):** Connect one side of the button to the assigned pin (e.g., `PB14`), and the other side to **GND**. *(Uses internal pull-up).*
- **Standard Buttons to VCC (`BUTTON_VCC`):** Connect one side of the button to the assigned pin, and the other side to **VCC (3.3V)**. *(Uses internal pull-down. Useful if your button is wired to a positive voltage).*
- **Matrix Buttons:** Connect Rows to `BUTTON_ROW` pins and Columns to `BUTTON_COLUMN` pins. Use diodes (1N4148) on the columns to prevent ghosting.
- **Analog to Button (`ANALOG_TO_BUTTON`):** Connect a potentiometer or Hall sensor wiper to this pin. You can configure up to 5 virtual buttons based on different voltage thresholds in the Utility.

### 2. Analog Sensors (Pedals/Throttle)
- **Potentiometer / Hall Sensor:** Connect `VCC` (3.3V), `GND`, and the wiper (middle pin) to the assigned `ANALOG_AXIS` pin.

### 3. Encoders
- **Quadrature Encoder:** Connect `VCC`, `GND`, `A`, and `B`. If using an external pull-up (e.g., 5V encoder), check **Encoder External Pullup** in the Utility.
- **SPI Encoder (e.g., AS5047):** Connect `SCK`, `MOSI`, `MISO`, and `CS` to the assigned SPI pins. *(Recommended for high-precision FFB axes).*
- **Magnetic Encoder (AS5600) via I2C:** ~~Connect via I2C (`SCL`, `SDA`).~~ *(⚠️ Note: AS5600 I2C reading is deprecated and will be removed in a future release because it slows down the MCU.)*
  > 💡 **Alternative:** You can still use the AS5600 as a standard **Analog Axis** sensor! Simply connect its analog output (OUT) pin to an `ANALOG_AXIS` pin, as shown in the wiring example above.

### 4. Motor Drivers
- **BDC (Brushed) - `1PWM + 1DIR`:** Connect the PWM pin to the driver's PWM input, and the DIR pin to the driver's direction input (e.g., BTS7960).
- **BDC (Brushed) - `1PWM + 2DIR`:** Connect one PWM pin and two DIR pins (usually IN1 and IN2 on the driver).
- **BDC (Brushed) - `2PWM`:** Connect two PWM pins directly to the driver's inputs (e.g., IN1 and IN2) to control speed and direction simultaneously.
- **BLDC (Brushless) - `3PWM` or `6PWM`:** Connect the 3 (or 6) phase outputs from the driver to the motor. Ensure the `EN` and `FAULT` pins are connected if your driver supports them.

### 5. Voltage Sensing (VSENSE)
- You **must** use a voltage divider (R1 and R2). Connect R1 to PSU Positive (+), R2 to GND, and the middle point to the `VSENSE` pin. Calculate R1 and R2 using the formula in the Utility.

### 6. Temperature Sensors (NTC)
- Connect a 10k NTC thermistor between `3.3V` and the `DRV_TEMP` or `BRK_TEMP` pin, with a 10k pull-down resistor to GND.

---

## ⚠️ Important Safety Rules

1. **Common Ground:** Always connect the GND of your PSU, Motor Driver, and MCU together.
2. **Voltage Limits:** Never send more than **3.3V** into any MCU signal pin.
3. **Power Isolation:** Do not connect USB and the external PSU at the same time (unless your board has a power-path circuit) to avoid backfeeding.

---

## 📢 Note for Beginners

This wiring guide is designed to be as universal as possible, but hardware setups in the DIY community can vary wildly. You might notice some pin modes or components are not yet fully detailed here. 

Don't worry — **EMCFFBV2 is actually very easy to wire!** We are continuously updating this page with more wiring examples, diagrams, and beginner-friendly explanations in every release. 

If you are unsure how to wire a specific sensor, motor driver, or button matrix, or if your hardware isn't listed here, **please ask in our [GitHub Discussions](https://github.com/ebolzMagy/EMCFFBV2/discussions)**. The community and the developers are always happy to help you get your build working!