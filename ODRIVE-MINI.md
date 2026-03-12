# Firmware Installation

This guide explains how to flash the **EMCFFBV2 firmware** onto supported **STM32 boards** using either:

- **DFU Bootloader (USB)**
- **ST-LINK Programmer**

Supported STM32 boards in this guide:

- **ODRIVE MINI (STM32F405)**
- **Blackpill STM32F401CCU6**
- **Blackpill STM32F411CEU6**
- **FLIPSKY VESC 4.2 (STM32F405)**

---

# Step 1: Prepare Your Hardware

1. Ensure you are using a **supported board**.

### ODRIVE MINI

<img width="452" height="432" alt="ODRIVE MINI" src="https://github.com/user-attachments/assets/e3c12dbf-1d42-4dc3-a556-c3f1962bad47" />

### Blackpill STM32

<img width="320" height="720" alt="F401Board" src="https://github.com/user-attachments/assets/4651c218-40a1-4678-bbd0-985cc5f5c4a2" />

### FLIPSKY VESC 4.2

<img width="320" height="491" alt="FlipskyVesc" src="https://github.com/user-attachments/assets/81c652d8-e478-4b46-a1fa-bf0dca22fd73" />


---

2. Download and install **STM32CubeProgrammer** (including drivers)

👉 https://www.st.com/en/development-tools/stm32cubeprog.html

---

3. Download the latest **EMCFFBV2 Utility**

👉 https://github.com/ebolzMagy/EMCFFBV2/releases

Extract the package to a convenient location.

---

# Step 2: Flashing the Firmware

Firmware can be flashed using one of the following methods.

---

# Method 1 — DFU (STM32 USB Bootloader)

This method uses the **built-in STM32 USB bootloader**.

---

## Enter DFU Mode

### ODRIVE MINI

1. Connect **USB Type-C** to the board.
2. Hold the **BOOT** button.
3. Power the board using the PSU.
4. Release the **BOOT** button.

The device should appear as **STM32 BOOTLOADER** in Device Manager.

<img width="1280" alt="DFU Mode" src="https://github.com/user-attachments/assets/33b86909-f0c6-4efb-bd9c-ef8715d8f3d8" />

---

### Blackpill STM32 (F401 / F411)

<img width="1280"  alt="F401-DFU" src="https://github.com/user-attachments/assets/cd3d155f-55bc-4169-9899-787d12a6fd82" />

1. Hold the **BOOT0 button**.
2. Press the **RESET button**.
3. Release **RESET**.
4. Release **BOOT0**.

The board should appear as **STM32 BOOTLOADER** in Device Manager.

#### Important Note (Blackpill Boards)

Many Blackpill boards use **STM32 clone MCUs (GD32 / CS32 / other variants)**.

Because of this:

- **DFU mode may not work reliably**
- The device may **fail to appear as STM32 BOOTLOADER**
- Sometimes DFU works **only intermittently**

If DFU mode is unstable or not detected, it is **strongly recommended to use ST-LINK flashing instead**.

---

## Flash Using STM32CubeProgrammer

1. Open:

```
C:\Program Files\STM32CubeProgrammer\bin\STM32CubeProgrammer.exe
```

2. Select **USB**
3. Click **Connect**

<img width="1280" alt="DFU Connect" src="https://github.com/user-attachments/assets/bd78c4e3-29ab-4f33-8311-c5301fa73613" />

---

### Erase Device Memory

Click **Full Chip Erase**

<img width="1280" alt="Erase Device" src="https://github.com/user-attachments/assets/ac08f0fd-1c66-49a0-bdab-727b2150b772" />

---

### Load Firmware

Click **Open File** and select the firmware from:

```
EMCFFBV2Utility/firmwareFiles/STM32
```

<img width="1280" alt="Select Firmware" src="https://github.com/user-attachments/assets/9700ad66-97fa-48bb-90d0-9ed71619dc30" />

---

### Flash Firmware

Click **Download** and wait until flashing is completed.

<img width="1280" alt="Flashing" src="https://github.com/user-attachments/assets/cf28ccd8-18b8-48b9-910c-0f080a77f248" />

---

### After Flashing

1. Wait **10 seconds**
2. Power cycle the board if necessary

The device should now appear as **EMCFFBV2** in `joy.cpl`.

<img width="1280" alt="Flash Complete" src="https://github.com/user-attachments/assets/5e04cc0c-a203-463c-95ed-fd9237c405ca" />

---

# Method 2 — ST-LINK (Recommended)

ST-LINK provides the **most reliable flashing method** for all supported STM32 boards.

---

## ODRIVE MINI ST-LINK Connection

1. Connect **ST-LINK V2** to the SWD pins.
2. **Do NOT connect PSU or USB Type-C during flashing.**

<img width="1280" alt="STLINK Connection" src="https://github.com/user-attachments/assets/85f091f6-8a5c-4358-ac25-f4076c859767" />

---

## Blackpill ST-LINK Connection

Connect:

| ST-LINK | Blackpill |
|-------|---------|
| SWDIO | DIO|
| SWCLK | SCK|
| GND | GND |
| 3.3V | 3.3V |

<img width="1280" alt="F401-Stlink" src="https://github.com/user-attachments/assets/e30cba71-1a9a-4d50-a517-ff513c241037" />

---

## VESC 4.2 ST-LINK Connection

Connect ST-LINK to the **SWD header** on the VESC board.

<img width="1280" alt="VESC-Stlink" src="https://github.com/user-attachments/assets/76b4e2c9-9d79-4d3b-a150-cc54e1eb28de" />

---

## Flashing Procedure

1. Open **STM32CubeProgrammer**
2. Select **ST-LINK**
3. Click **Connect**

<img width="1280" alt="STLINK Connect" src="https://github.com/user-attachments/assets/bcec994d-eca6-4298-a255-651ba36554b3" />

---

### Erase and Flash

Repeat the same steps as DFU method:

1. **Full Chip Erase**
2. **Open Firmware File**
3. **Download**

---

# Flashing Verification

Flashing is successful if:

- Device appears as **EMCFFBV2** in `joy.cpl`
- **EMCFFBV2 Utility** detects the device
- Firmware version and MCU type are displayed correctly

---

# Troubleshooting

## Board Not Detected

### DFU Mode

- Ensure BOOT procedure is correct
- Check **STM32 BOOTLOADER** appears in Device Manager
- Use another USB cable

### ST-LINK

- Verify SWD wiring
- Install ST-LINK drivers
- Check power connection

---

## Flashing Failed

- Confirm correct firmware file
- Perform **Full Chip Erase**
- Try another USB port
- Use **ST-LINK instead of DFU**

---

## Device Not Appearing in joy.cpl

- Wait **30–60 seconds**
- Power cycle the board
- Restart the computer

---

# Next Steps

➡️ Proceed to **[First Setup](First-Setup)** to configure motor parameters before connecting hardware.