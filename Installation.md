# Installation

This guide covers **everything you need to get EMCFFBV2 running**:

1. **Flash the firmware** onto your board (ESP32-S3 or STM32F4)
2. **Activate your license** (PRO users)

> ⚠️ **Board support status:** see [Home → Supported Boards](Home#-supported-boards).  
> The **ESP32-S2 (LOLIN S2 Mini)** is discontinued and no longer supported.

---

## 📋 Firmware Files

All firmware files are located in the extracted utility package (e.g., `Documents/EMCFFBV2Utility/firmware/`):

| Board | Firmware File |
| :--- | :--- |
| **ESP32-S3** | `ESP32/EMCFFBV2_ESP32S3_xxx.hex` |
| **Black F407VE** | `STM32/EMCFFBV2_BLACK_F407VE_xxx.hex` |
| **BlackPill F401** | `STM32/EMCFFBV2_F401CCU6_xxx.hex` |
| **BlackPill F411** | `STM32/EMCFFBV2_F411CEU6_xxx.hex` |
| **ODrive Mini (Encoder)** | `STM32/EMCFFBV2_ODRIVE_MINI_ENCODER_xxx.hex` |
| **ODrive Mini (AS5047)** | `STM32/EMCFFBV2_ODRIVE_MINI_AS5047_xxx.hex` |



> ℹ️ Firmware selection is automatic in **EMCFFBV2 Utility** — it lists only files compatible with the detected MCU.

---

# Part 1 — ESP32-S3 Installation

**Supported board:** ESP32-S3 DevKit C1

## Step 1 — Prepare the Board

1. Connect the board to your PC using the USB port marked **`USB`** (the DevKit C1 has two ports — use the one labeled `USB`, not `UART`).
2. Put the board into **bootloader mode**:
   - Hold **BOOT**
   - Press and release **RESET**
   - Release **BOOT**

![BootloaderBtn](images/ESP32BOOT.png)

---

## Step 2 — Download EMCFFBV2 Utility

1. Go to the [Releases page](https://github.com/ebolzMagy/EMCFFBV2/releases).
2. Download the latest package and extract it.
3. Inside the extracted folder, open the **`Documents/EMCFFB2Utility/firwmare`** directory.

---

## Step 3 — Flash the Firmware

1. Open **EMCFFBV2Utility.exe** and wait until the **Install Firmware** button appears.

    ![Flash1](images/FWinstall1.png)

2. Select the **COM PORT** — make sure it is the **ESP32 bootloader port** (check Device Manager if unsure).
3. Select the firmware:
   - **`EMCFFBV2_ESP32S3_xxx.hex`** for **ESP32-S3 DevKit C1**

    ![Flash2](images/FWinstall2.png)

4. Click **Flash** and wait until flashing completes.
    ![Flash3](images/FWinstall3.png)

5. When flashing is done, an **error will appear** — this is normal because the board is still in bootloader/download mode.
   - Press the **RESET** button on the board, **or** unplug and replug the USB cable.
   - Wait until **EMCFFBV2 Utility** detects the device.

    ![Flash4](images/FWinstallDone.png)

---

## Step 4 — Verify

Flashing is successful if:

- ✅ **`joy.cpl`** detects **EMCFFBV2**
- ✅ **EMCFFBV2 Utility** shows the **firmware version** and **chip type**

    ![JoyCpl](images/Joycpl.JPG)

> 💡 **Subsequent flashes:** For future firmware updates, you do **not** need to enter bootloader mode again — flash directly to the **EMCFFBV2 port**.

---

## ⚠️ ESP32-S3 — License Re-entry Required After Every Flash

On **ESP32-S3**, the license key is **not persisted across firmware flashes**.

This means:

- 🔁 **Every firmware flash or update requires re-entering your license key.**
- Make sure you have your license key saved before flashing.

> ℹ️ This behavior is specific to the ESP32 platform (flash encryption / partition layout). STM32 boards do **not** have this limitation — see below.

---

# Part 2 — STM32F4 Installation

**Supported boards:** ODrive Mini (F405), WeAct BlackPill F401 / F411, Black F407VE (not fully tested), FLIPSKY VESC 4.2 (F405)

Two flashing methods are available:

- **Method 1 — DFU (USB bootloader)** — no extra hardware needed
- **Method 2 — ST-LINK (recommended)** — most reliable for all STM32 boards

> ⚠️ **BlackPill warning:** Many BlackPill boards ship with **clone MCUs (GD32 / CS32 / etc.)**. DFU mode may be **unstable or not work at all** on these. If DFU fails, use **ST-LINK** instead.

---

## Prerequisites

1. Install **STM32CubeProgrammer** (including drivers)  
   👉 https://www.st.com/en/development-tools/stm32cubeprog.html
2. Download the latest **EMCFFBV2 Utility**  
   👉 https://github.com/ebolzMagy/EMCFFBV2/releases

---

## Method 1 — DFU (STM32 USB Bootloader)

### Enter DFU Mode

**ODrive Mini (F405):**
1. Connect USB Type-C to the board.
2. Hold **BOOT**.
3. Power the board via PSU.
4. Release **BOOT**.

Device should appear as **STM32 BOOTLOADER** in Device Manager.
    ![DFU Mode](https://github.com/user-attachments/assets/33b86909-f0c6-4efb-bd9c-ef8715d8f3d8)

**WeAct BlackPill F401 / F411:**
1. Hold **BOOT0**.
2. Press and release **RESET**.
3. Release **BOOT0**.

Device should appear as **STM32 BOOTLOADER** in Device Manager.
    ![F401 DFU Mode](https://github.com/user-attachments/assets/cd3d155f-55bc-4169-9899-787d12a6fd82)

#### Important Note (Blackpill Boards)

Many Blackpill boards use **STM32 clone MCUs (GD32 / CS32 / other variants)**.

Because of this:

- **DFU mode may not work reliably**
- The device may **fail to appear as STM32 BOOTLOADER**
- Sometimes DFU works **only intermittently**

If DFU mode is unstable or not detected, it is **strongly recommended to use ST-LINK flashing instead**.

**Black F407VE:**  
Unlike the BlackPill, this board usually does not have a dedicated BOOT0 button. To enter DFU mode:
1. Locate the **BT0** (BOOT0) jumper pins on the board.
2. Connect the **BT0** jumper to **3.3V**.
3. Press and release the **RST** button. *(If the board is unpowered, simply plug in the USB cable after moving the jumper).*
4. The device should now appear as **STM32 BOOTLOADER** in Device Manager.
5. ⚠️ **Important:** After flashing is complete, **remove the jumper from 3.3V and connect it back to GND** (or remove it entirely if your board has a built-in pull-down resistor). If left at 3.3V, the board will boot into bootloader mode every time it is powered on.

**FLIPSKY VESC 4.2:**  
*(🚧 Coming Soon — Support and wiring guide for the VESC 4.2 will be added in a future update).*



### Flash via STM32CubeProgrammer

1. Open **STM32CubeProgrammer**
2. Select **USB** → click **Connect**

![DFU Connect](https://github.com/user-attachments/assets/bd78c4e3-29ab-4f33-8311-c5301fa73613)

3. Click **Full Chip Erase**

![Erase Device](https://github.com/user-attachments/assets/ac08f0fd-1c66-49a0-bdab-727b2150b772)

4. Click **Open File** → select firmware from `EMCFFBV2Utility/firmwareFiles/STM32`

![Select Firmware](https://github.com/user-attachments/assets/9700ad66-97fa-48bb-90d0-9ed71619dc30)

5. Click **Download** and wait for completion

![Flashing](https://github.com/user-attachments/assets/cf28ccd8-18b8-48b9-910c-0f080a77f248)

6. Wait **10 seconds**, power cycle the board if needed.
   The device should appear as **EMCFFBV2** in `joy.cpl`.

![Flash Complete](https://github.com/user-attachments/assets/5e04cc0c-a203-463c-95ed-fd9237c405ca)

---

## Method 2 — ST-LINK (Recommended)

ST-LINK provides the **most reliable flashing method** for all STM32 boards.

### Wiring

**WeAct BlackPill F401 / F411 / Black F407VE:**

| ST-LINK | Board |
|---|---|
| SWDIO | DIO |
| SWCLK | SCK |
| GND | GND |
| 3.3V | 3.3V |

![STLINK1](https://github.com/user-attachments/assets/e30cba71-1a9a-4d50-a517-ff513c241037)

**ODrive Mini:**  
Connect ST-LINK to the **SWD header** on the board.  
⚠️ **Do NOT connect PSU or USB Type-C during flashing.**

![STLINK2](https://github.com/user-attachments/assets/85f091f6-8a5c-4358-ac25-f4076c859767)

### Flash Procedure

1. Open **STM32CubeProgrammer**
2. Select **ST-LINK** → click **Connect**
3. **Full Chip Erase**
4. **Open File** → select firmware
5. Click **Download**

![STLINK Connect](https://github.com/user-attachments/assets/bcec994d-eca6-4298-a255-651ba36554b3)

---

## ⚠️ STM32 — Clean Flash Required for v0.1.3 (One-Time Only)

To fix the license persistence issue, **STM32 users must do a clean flash** when upgrading to **v0.1.3**:

1. In STM32CubeProgrammer, click **Full Chip Erase** *before* downloading the firmware.
2. Flash **v0.1.3** (`EMCFFBV2_STM32F4xx.hex`).
3. Activate your license key once.

After this clean flash, the **updated bootloader** is installed, and **you will NOT need to re-enter your license key on future flashes or firmware updates**.

> ✅ **One-time migration only.** After flashing v0.1.3 with Full Chip Erase, future updates preserve your license automatically.

---

# Part 3 — Firmware Updates via EMCFFBV2 Utility Flasher

## STM32 Boards

Starting from **v0.1.0**, EMCFFBV2 includes an integrated **EMC HID Bootloader** on STM32.  
This means **DFU / ST-LINK flashing is only needed for the initial installation** — future updates go through the Utility.

> 💡 **Why this matters:** The HID bootloader preserves your **license key** across firmware updates. After the initial clean flash to v0.1.3 (see [Part 2](#part-2--stm32f4-installation)), you will **not** need to re-enter your license on future updates.

### Update Procedure

1. Open **EMCFFBV2 Utility** → **Settings → Flasher**

   ![STM32Flasher1](images/STM32Flasher1.png)

2. Click **Enter Bootloader**  
   - The bootloader has a **10-second timeout**. If no flashing starts within 10 s, the board exits bootloader mode and reboots into the main firmware.

3. Select the firmware file → click **Flash** → wait for completion.

   ![STM32Flasher2](images/STM32Flasher2.png)

> 🚫 **Do not disconnect the device during flashing.**

### ⚠️ Semi-Brick Recovery

If flashing is interrupted (USB unplugged, power loss, system crash), the board may enter a **semi-bricked state** (main firmware won't start).

**Recovery:** Re-flash using a low-level method — **DFU** or **ST-LINK** — to restore the firmware.

---

## ESP32-S3 Boards

The ESP32-S3 does **not** use the EMC HID Bootloader.  
Firmware updates on ESP32 are done **the same way as the initial installation** — via bootloader mode and the Utility's flash process.

➡️ Follow the steps in **[Part 1 — ESP32-S3 Installation](#part-1--esp32-s3-installation)**.

> ⚠️ **Reminder:** On ESP32-S3, the license key is **not preserved** across flashes. You must **re-enter your license key after every firmware update**.

---

# Troubleshooting

### Board Not Detected
- **ESP32:** Confirm bootloader mode + correct COM port in Device Manager.
- **STM32 DFU:** Confirm **STM32 BOOTLOADER** appears in Device Manager. Try another USB cable.
- **STM32 ST-LINK:** Verify SWD wiring, install ST-LINK drivers, check power.

### Flashing Failed
- Confirm you selected the **correct firmware file** for your MCU.
- Perform **Full Chip Erase** before flashing (STM32).
- Try another USB port or cable.
- On BlackPill: **use ST-LINK instead of DFU** if DFU is unstable.

### Device Not Appearing in `joy.cpl`
- Wait **30–60 seconds** after flashing for initialization.
- Power cycle the board and reconnect.
- Restart your computer.

---

# Next Steps

- ➡️ Continue to **[Hardware & Wiring](Hardware-Wiring)** for pinout and wiring.  
- ➡️ Continue to **[Utility Guide](Utility-Guide)** to configure your device.  
- 🔑 **PRO users:** **[Activate your License](licenseActivation)** to unlock full FFB features.