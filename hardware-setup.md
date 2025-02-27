# Hardware Setup

The **EMCFFBV2** firmware allows for manual configuration of GPIO pins, enabling support for a wide range of sensors, motor drivers, and other peripherals. This flexibility allows you to create a custom hardware setup tailored to your specific needs.

---

## **Supported Boards and Pin Mapping**
EMCFFBV2 supports the following development boards:

### **LOLIN ESP32-S2 Mini**
| Pin | ADC | PWM | IO |
|------|------|------|------|
| 1 - 18 | ✅ | ✅ | ✅ |
| 21+ | ❌ | ✅ | ✅ |

### **ESP32-S3 DevKit C1**
| Pin | ADC | PWM | IO |
|------|------|------|------|
| 1 - 18 | ✅ | ✅ | ✅ |
| 21+ | ❌ | ✅ | ✅ |

---

Go to **Settings** by clicking the gear icon in the top-right corner.![Settings Icon](images/UtilityGearIcon.JPG)
    ![Settings](images/UtilityHW.JPG)

## **Selecting a Simulation Mode**
Before configuring GPIO pins, select the appropriate **Simulation Mode** based on your use case:

- **Gamepad Mode**: For a gamepad without force feedback (FFB) axes.
- **Driving Mode**: For a driving simulator setup with one FFB axis on **Axis X**.
- **Flight Mode**: For a flight simulator joystick setup with two FFB axes on **Axis X and Y**.

---

## **GPIO Pin Configuration**
EMCFFBV2 allows you to assign functions to GPIO pins using the firmware’s pin mode settings:

### **Pin Modes**
| Pin Mode        | Description |
|----------------|-------------|
| `NO_SET`       | No function assigned |
| `BUTTON_GND`   | Button input with ground pull-down |
| `BUTTON_VCC`   | Button input with VCC pull-up |
| `BUTTON_ROW`   | Matrix button row |
| `BUTTON_COLUMN`| Matrix button column |
| `ANALOG_AXIS`  | Analog input for joystick axes |
| `ANALOG_TO_BUTTON` | Converts analog input to button presses |
| `ANALOG_X_SHIFTER` | X-axis shifter input |
| `ANALOG_Y_SHIFTER` | Y-axis shifter input |
| `VSENSE`       | Voltage sensing input |
| `BRAKE_RESISTOR` | Brake resistor control |
| `ENCODER1_A`   | Encoder 1 channel A |
| `ENCODER1_B`   | Encoder 1 channel B |
| `ENCODER1_I`   | Encoder 1 index |
| `ENCODER2_A`   | Encoder 2 channel A |
| `ENCODER2_B`   | Encoder 2 channel B |
| `ENCODER2_I`   | Encoder 2 index |
| `DRV1_PWM_A`   | Motor driver 1, PWM A (Axis X) |
| `DRV1_PWM_B`   | Motor driver 1, PWM B |
| `DRV1_PWM_C`   | Motor driver 1, PWM C |
| `DRV1_PWM_D`   | Motor driver 1, PWM D |
| `DRV1_CSENSE_A` | Current sense input A |
| `DRV1_CSENSE_B` | Current sense input B |
| `DRV1_CSENSE_C` | Current sense input C |
| `DRV1_EN`      | Motor driver 1 enable |
| `DRV2_PWM_A`   | Motor driver 2, PWM A (Axis Y) |
| `DRV2_PWM_B`   | Motor driver 2, PWM B |
| `DRV2_PWM_C`   | Motor driver 2, PWM C |
| `DRV2_PWM_D`   | Motor driver 2, PWM D |
| `DRV2_CSENSE_A` | Current sense input A |
| `DRV2_CSENSE_B` | Current sense input B |
| `DRV2_CSENSE_C` | Current sense input C |
| `DRV2_EN`      | Motor driver 2 enable |
| `SPI_SCK`      | SPI clock |
| `SPI_MOSI`     | SPI data out |
| `SPI_MISO`     | SPI data in |
| `SPI_CS_1`     | SPI chip select 1 |
| `SPI_CS_2`     | SPI chip select 2 |
| `I2C1_SCL`     | I2C bus 1 clock |
| `I2C1_SDA`     | I2C bus 1 data |
| `I2C2_SCL`     | I2C bus 2 clock |
| `I2C2_SDA`     | I2C bus 2 data |
| `LED_NEOPIXEL` | RGB LED control |

### **Description of Pin Modes**
- **LED_NEOPIXEL**: Controls RGB LEDs on buttons.
- **I2C1_SCL / I2C1_SDA**: First I2C bus.
- **DRV1_PWM_A-D**: Primary PWM signal for motor control on **Axis X**.
- **DRV1_CSENSE_A-C**: Current sensing for motor control on **Axis X**.
- **DRV2_PWM_A-D**: Primary PWM signal for motor control on **Axis Y**.
- **DRV2_CSENSE_A-C**: Current sensing for motor control on **Axis Y**.
- **ENCODER1_A / ENCODER1_B**: Quadrature encoder input for motor positioning.

### **Axis Sensor Configuration**
- If **ENCODER1_A** and **ENCODER1_B** are assigned to any pins, the **ENCODER1** option will be available for all axes.
- ADC-based sensors like **potentiometers** can only be used if the axis is **not an FFB axis**.

### **Motor Driver Configuration**
The **Driver Mode** options depend on which PWM pins are assigned:
- **RC PWM**: Requires at least **DRV1_PWM_A**.
- **CENTER PWM**: Requires **DRV1_PWM_A** and **DRV1_PWM_B**.
- **PWM DIR**: Requires **DRV1_PWM_A** and **DRV1_PWM_B**.
- **DUAL PWM**: Requires **DRV1_PWM_A** and **DRV1_PWM_B**.
- **EMC BLDC**: Requires **DRV1_PWM_A, DRV1_PWM_B, and DRV1_PWM_C**.

### **Additional Motor Parameters**
- **Poles**: Defines the number of poles in the motor (not critical unless using **EMC BLDC** mode).
- **Current Sense**: The **mV/A ratio** of the Hall current sensor.

By configuring these settings, you can fully customize the behavior of your hardware setup to suit your specific requirements.

---

## **Troubleshooting**
If you encounter any issues during the hardware setup, here are some common solutions:

### **GPIO Pins Not Working**
- Ensure the pins are correctly assigned in the **EMCFFBV2 Utility**.
- Check if the pins are not being used by other peripherals.

### **Motor Not Responding**
- Verify the motor driver configuration and wiring.
- Ensure the motor driver is properly powered.

### **Sensor Not Detected**
- Check the sensor wiring and connections.
- Ensure the correct pin mode is selected in the **EMCFFBV2 Utility**.

---

## **Next Steps**

➡️ Continue to [Axis](axis) for Axis configuration.

---

### **Need Help?**
If you have any questions or encounter issues, visit the [Discussions](https://github.com/ebolzMagy/EMCFFBV2/discussions) section or check the [FAQ](faq) for more information.

---

**Happy building!** 🚀