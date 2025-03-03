# Firmware Installation

## **Step 1: Prepare Your Hardware**
1. Ensure you have one of the supported development boards:
   - **LOLIN S2 Mini** (ESP32-S2)
   - **ESP32-S3 DevKit C1** (ESP32-S3)
2. Connect your board to your computer using a USB cable, on the ESP32S3 which has 2 ports select the port marked 'usb'
3. Put the board into **bootloader mode**:
   - Hold the **BOOT** button while pressing **RESET**, then release **RESET**, and finally release **BOOT**.
   ![BootloaderBtn](images/BootloaderBtn.jpg)

---

## **Step 2: Download EMCFFBV2Utility**
1. If you haven't downloaded the EMCFFBV2Utility yet, go to the [Releases page](https://github.com/ebolzMagy/EMCFFBV2/releases).
2. Download the latest package and extract it.
3. Inside the extracted folder, open the **`firmwareFiles`** directory.

---

## **Step 3: Flashing the Firmware**

### **Method 1: Using Adafruit WebESP Tool**
1. Open the [Adafruit WebESP Tool](https://adafruit.github.io/Adafruit_WebSerial_ESPTool/).
2. Select the correct **COM Port** where your board is connected.
    ![WebEsptool1](images/WebEsptool1.JPG)
3. Click **Erase Flash** to clear any previous firmware.
    ![WebEsptool2](images/WebEsptool2.JPG)
4. Click **Choose a File**, then select the correct firmware:
   - **`EMCFFV2_ESP32S2.bin`** for **LOLIN S2 Mini**.
   - **`EMCFFBV2_ESP32S3.bin`** for **ESP32-S3 DevKit C1**.
    ![WebEsptool3](images/WebEsptool3.JPG)
5. Click **Program** and wait for the process to complete.
    ![WebEsptool4](images/WebEsptool4.JPG)
6. Once finished, restart your board.
    ![WebEsptool5](images/WebEsptool5.JPG)

>### **Method 2: Using EMCFFBV2 Utility (Still under development, skip it for now)**
<!-- >1. Download **EMCFFBV2 Utility** from the [Releases page](https://github.com/ebolzMagy/EMCFFBV2/releases).
>2. Open the application and select your board’s COM port.
>    ![UtilityEsptool1](images/UtilityEsptool1.JPG)
>3. Select the correct firmware:
>    - **`EMCFFV2_ESP32S2.bin`** for **LOLIN S2 Mini**.
>    - **`EMCFFBV2_ESP32S3.bin`** for **ESP32-S3 DevKit C1**.
>    ![UtilityEsptool2](images/UtilityEsptool2.JPG)
>4. Click **Flash Firmware** and wait until the process is complete.
>5. Restart your board after flashing.
>    ![UtilityEsptool3](images/UtilityEsptool3.JPG)
>7. Open **joy.cpl** and wait for **EMCFFV2** to appear.
>8. If **EMCFFV2** appears, wait for **EMCFFBV2 Utility** to return to the main page (this may take 30-60 seconds).
>    ![EMCFFBV2Gamepad](images/EMCFFBV2Gamepad.PNG) -->

---

## **Troubleshooting**
If you encounter any issues during the installation process, here are some common solutions:

### **Board Not Detected**
- Ensure the board is in **bootloader mode** and the **COM PORT** bootloader is detected in device manager

### **Flashing Failed**
- Ensure you selected the correct firmware file for your board.
- Try using a different USB cable or port.

### **Device Not Appearing in joy.cpl**
- Wait for 30-60 seconds after flashing for the device to initialize.
- Restart your computer and reconnect the board.

---

## **Next Steps**
Once the firmware is installed, you can proceed to setting up and testing your device.  

➡️ Continue to [Examples](examples) to see how to use EMCFFBV2 with examples. <br>
➡️ Continue to [License Activation](licenseActivation) to activate the license.  
