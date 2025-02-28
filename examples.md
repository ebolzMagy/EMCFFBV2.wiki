# Examples

The **EMCFFBV2** firmware comes with pre-configured examples to help you quickly set up various types of gaming controllers without needing to manually configure the hardware. These examples are designed to work out-of-the-box, so you can focus on building and enjoying your project.

---

## **Available Examples**
Here are the pre-configured examples included with EMCFFBV2:

<!-- ### **1. Button Box**
- **Description**: A simple button box with up to 128 buttons and 4 POV hats.
- **Configuration File**: `ButtonBox.json`
- **Use Case**: Ideal for sim racing, flight simulators, or any application requiring multiple buttons.

### **2. Gamepad**
- **Description**: A standard gamepad with analog sticks, buttons, and triggers.
- **Configuration File**: `Gamepad.json`
- **Use Case**: Perfect for general gaming or retro gaming setups.

### **3. Driving Simulator Steering Wheel**
- **Description**: A steering wheel setup with force feedback (FFB) support.
- **Configuration File**: `Driving-sim().json`
- **Use Case**: Designed for racing simulators like Assetto Corsa, iRacing, or F1.

### **4. Flight Sim Joystick**
- **Description**: A joystick setup with analog axes and buttons.
- **Configuration File**: `Flight-sim().json`
- **Use Case**: Ideal for flight simulators like Microsoft Flight Simulator or DCS World. -->

| **Example Name**         | **Description** | **ESP32-S2 Config**         | **ESP32-S3 Config**         | **Use Case** |
|-------------------------|----------------|-----------------------------|-----------------------------|--------------|
| **Button Box**          | Simple button panel with 128 buttons and 4 POV hats | `ButtonBox.json` | `ButtonBox.json` | Sim racing, flight sims |
| **Gamepad**             | Standard game controller with analog sticks | `Gamepad.json` | `Gamepad.json` | General gaming |
| **Driving Simulator**   | Steering wheel with force feedback | `Driving_S2_ABI_CS.json` | `Driving_S3_ABI_CS.json` | Racing games like Assetto Corsa, iRacing, etc. |
<!-- | **Flight Sim Joystick** | Flight joystick with force feedback | `Flight_S2_SPI_CS.json` | `Flight_S3_SPI_CS.json` | Microsoft Flight Simulator or DCS World  | -->

---

## **How to Load an Example**
To load one of the pre-configured examples, follow these steps:

1. Open the **EMCFFBV2 Utility**.
2. Go to **Settings** by clicking the gear icon in the top-right corner.![Settings Icon](images/UtilityGearIcon.JPG)
3. Select the **System** tab.
   ![System Tab](images/UtilitySystem.JPG)
4. Click **Load From File**.
5. Choose the configuration file you want to load. Here are some examples:
   - **`ButtonBox.json`**: For a simple button box setup.
    ![ButtonBox](images/ESP32S2ButtonBox.png)

   - **`Gamepad.json`**: For a standard gamepad configuration.
    ![Gamepad](images/ESP32S2Gamepad.png)

   - **`Driving_S2_ABI_CS.json`**: For a driving simulator setup with:
     - **1 FFB axis** on **Axis X**.
     - **ESP32-S2** chip type (`S2`).
     - **ABI encoder** for position feedback.
     - **Current sensing (CS)** for motor control.

     ![Driving](images/ESP32S2Driving_ABI_CS.png)

   <!-- - **`Flight_S3_SPI_CS.json`**: For a flight simulator joystick setup with:
     - **ESP32-S3** chip type (`S3`).
     - **SPI magnetic encoder** for precise position tracking.
     - **Current sensing (CS)** for motor control. -->
6. Once the file is loaded, your device will automatically be configured according to the selected example. **The device will restart to apply the new configuration**.

---

## **Next Steps**
After loading an example, you can proceed to test your device or customize it further using the **EMCFFBV2 Utility**.

➡️ Continue to [Hardware Setup](hardware-setup) for instructions on connecting your hardware.

---

### **Need Help?**
If you have any questions or need assistance, visit the [Discussions](https://github.com/ebolzMagy/EMCFFBV2/discussions) section.

---

**Happy building!** 🚀