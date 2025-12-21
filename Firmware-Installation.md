# Firmware Installation

EMCFFBV2 supports multiple hardware platforms.  
**This page applies ONLY to ESP32-based boards.**

> ⚠️ **ODRIVE MINI users:**  
> The installation process for **ODRIVE MINI (STM32F405)** is different.  
> Please follow the dedicated guide here:  
> 👉 [ODRIVE MINI (STM32F405) Installation](ODRIVE-MINI)

---

## Supported Platforms (This Page)
- **LOLIN S2 Mini** (ESP32-S2)
- **ESP32-S3 DevKit C1** (ESP32-S3)

---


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

1. Open **EMCFFBV2Utility.exe**,wait until the install firmware button appears

![Flash1](https://github.com/user-attachments/assets/6319fbbd-0015-48ea-84b6-4261c8ef7660)

2. Select COM PORT, make sure COM PORT is the ESP32 bootloader PORT, click erase to delete the previous firmware, wait until the Erase process is complete.
    
![Flash2](https://github.com/user-attachments/assets/cc2b4af3-d079-40a7-8ca4-6db008e7437c)
![Flash3](https://github.com/user-attachments/assets/c52f8e46-e94b-4473-9eac-e741527b9081)
![Flash4](https://github.com/user-attachments/assets/a5e8a42b-d3fa-466b-9edd-a20061f90697)

3. Select the correct firmware:
   - **`EMCFFBV2_ESP32S2.hex`** for **LOLIN S2 Mini**.
   - **`EMCFFBV2_ESP32S3.hex`** for **ESP32-S3 DevKit C1**.
   Click **Flash**, wait until the flashing process is complete.

![Flash5](https://github.com/user-attachments/assets/05a57b69-ffd8-4193-86c7-aa404b80a2f1)

5. When the flashing process is complete, an error will appear because the board is in bootloader/download mode. Try a manual reset by pressing the reset            button on the ESP32 board, or unplug the USB cable and plug it back in. Wait until the EMCFFBV2Utility detects the EMCFFBV2 device.
    
![Flash6](https://github.com/user-attachments/assets/3eba3b80-f84f-4357-a0ab-832bbfc5f46a)

6. If joy.cpl can detect EMCFFBV2 and the utility detects EMCFFBV2 device, such as firmware version, chip type, it means flashing is successful, for the next firmware installation there is no need to enter the bootloader, just flash it directly to the EMCFFBV2 port.

<!-- 
>### **Method 2: Using EMCFFBV2 Utility (Still under development, skip it for now)**
>1. Download **EMCFFBV2 Utility** from the [Releases page](https://github.com/ebolzMagy/EMCFFBV2/releases).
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
