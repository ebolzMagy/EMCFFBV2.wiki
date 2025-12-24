# Buttons Configuration

<img width="1285" alt="Buttons Overview" src="https://github.com/user-attachments/assets/b3f7ef4c-dec5-43bf-8c80-389dea9872ed" />

The **Buttons Configuration** page allows you to monitor and configure all button-related inputs, LED behavior, and analog shifter functionality.

This page consists of **three main tabs**:

1. **Buttons** – Displays the real-time state of all button inputs  
2. **Button Config** – Configures button behavior, LED settings, and debounce  
3. **Shifter Analog** – Configures analog shifter and analog button inputs  

---

## **1. Buttons Tab**

<img width="1285" alt="Buttons State" src="https://github.com/user-attachments/assets/a97a1ba1-832a-49fc-94bf-55c5f492be39" />

This tab provides a **real-time view** of all button inputs, allowing you to:
- Verify correct wiring
- Confirm button states (pressed / released)
- Debug button-related issues quickly

---

## **2. Button Config Tab**

<img width="1285" alt="Button Configuration" src="https://github.com/user-attachments/assets/7c312f10-1fe2-4ae8-be71-ed253befb85d" />

This tab allows you to configure the **behavior, timing, and LED appearance** of each button  
(from **Button 1** up to **Button 128**).

### **Global Settings**
These settings apply to **all buttons**:

- **LED Brightness**  
  Sets the global brightness of the RGB LEDs  
  *(Range: 0 – 255)*

- **Interval (ms)**  
  Sets the LED update interval in milliseconds

- **Debounce (ms)**  
  Defines the debounce time for button inputs to prevent false triggering

### **Per-Button Configuration**
Each button can be configured individually with the following options:

- **Disable**  
  Disables the selected button

- **Invert**  
  Inverts the button logic (e.g. active-low to active-high)

- **LED On Color**  
  RGB color displayed when the button is **active**

- **LED Off Color**  
  RGB color displayed when the button is **inactive**

- **Mode**  
  Defines how the button behaves:
  - **Normal** – Standard momentary button
  - **Toggle** – Toggles between ON and OFF on each press
  - **Toggle Switch** – Acts as a latching switch
  - **Toggle Switch On** – Turns ON when pressed and remains ON until another button is pressed
  - **Toggle Switch Off** – Turns OFF when pressed and remains OFF until another button is pressed

- **Delay (ms)**  
  Delay before the button action is triggered

- **On Timer (ms)**  
  Duration the button remains active after being pressed

---

## **3. Shifter Analog Tab**

<img width="1285" alt="Analog Shifter" src="https://github.com/user-attachments/assets/53b5f81d-e60f-4ba9-9f0f-020914f606b2" />

This tab is used to configure **analog shifter modes** and **analog button inputs**.

### **Shifter Mode**
Select the desired shifter behavior:

- **Off**  
  Disables shifter functionality

- **Sequential**  
  Enables sequential shifter mode (2 Buttons)
  *Available only if the **Analog Y Shifter** pin mode is configured*

- **G29 Shifter**  
  Enables Logitech G29-style shifter mode  (7 Buttons)
  *Available only if both **Analog X Shifter** and **Analog Y Shifter** and **XY Shifter Rev* pin modes are configured*

- **XYShifter**  
  Enables generic XY shifter mode  (8 Buttons)
  *Available only if both **Analog X Shifter** and **Analog Y Shifter** pin modes are configured*

### **Shifter Range Configuration**
- Use the triangular sliders to define the **X** and **Y** axis range limits
- Click **Reset** to restore default range values

---

## **Analog Button Configuration**

If the **Analog Button** pin mode is configured in the GPIO settings, this section allows you to create  
up to **five virtual buttons** from a single analog input.

### **How It Works**
- The analog input range is divided into multiple segments
- Each segment represents a **virtual button**
- When the analog value falls within a defined range, the corresponding button is activated

---

## Button Order & Priority (Firmware Mapping)

The EMCFFBV2 firmware reads and maps button inputs in a **fixed and deterministic order**.  
Understanding this order is important to avoid confusion when mixing shifter modes, physical buttons, analog buttons, and wireless inputs.

Buttons are filled sequentially into the internal buffer starting from **Button 1**.

---

## 1️⃣ Shifter Buttons (Highest Priority)

Shifter buttons are always processed **first**, depending on the selected **Shifter Mode**.

### **Shifter Mode Mapping**

| Shifter Mode | Buttons Used | Description |
|--------------|-------------|-------------|
| **Sequential** | Button **1 – 2** | Up / Down |
| **G29 Shifter** | Button **1 – 7** | G29-style gear positions |
| **XY Shifter** | Button **1 – 8** | 2D analog shifter mapped to buttons |
| **Off** | ❌ None | No shifter buttons are reserved |

> ⚠️ When a shifter mode is enabled, these button indices are **reserved** and **not available** for other button sources.

---

## 2️⃣ Button GND Inputs

If **Shifter Mode = OFF**, the first buttons are assigned from **Button GND pins**.

**Order:**
- Buttons are assigned **exactly in the order they appear** in the GPIO configuration list.
- Logic is **active LOW** (pressed = GND).

**Example:**
Button 1 → Button Gnd #1
Button 2 → Button Gnd #2
Button 3 → Button Gnd #3

---

## 3️⃣ Button VCC Inputs

After all GND buttons are mapped, **VCC buttons** are added next.

**Characteristics:**
- Logic is **active HIGH**
- Order follows the GPIO configuration list

**Example:**
Button N+1 → Button Vcc Pin #4
Button N+2 → Button Vcc #5

---

## 4️⃣ Matrix Buttons (Row × Column)

After standalone buttons, **matrix buttons** are scanned.

**Scan order:**
1. Row pin (LOW)
2. Read all column pins
3. Row pin (HIGH)
4. Move to next row

**Mapping order:**
Row 1 × Col 1 → Next Button
Row 1 × Col 2 → Next Button
...
Row 2 × Col 1 → Next Button
...

> ⚠️ Matrix buttons follow **row-major order**, exactly as defined in firmware.

---

## 5️⃣ Analog Buttons (Analog → Virtual Buttons)

Each **Analog Button pin** generates **5 virtual buttons**.

**Per analog pin:**
- ADC value is read
- Mapped to range **0 – 255**
- Compared against 4 configurable threshold points

**Button mapping per analog input:**

| Virtual Button | Condition |
|----------------|----------|
| Button +0 | `< Point[0]` |
| Button +1 | `Point[0] – Point[1]` |
| Button +2 | `Point[1] – Point[2]` |
| Button +3 | `Point[2] – Point[3]` |
| Button +4 | `> Point[3]` |

**Example:**
Analog Button #1 → Buttons 21–25
Analog Button #2 → Buttons 26–30


---

## 6️⃣ Wireless Buttons (ESP-NOW)

If **Wireless Buttons** are enabled:

- 16 bytes × 8 bits = **128 wireless buttons**
- Appended **last**, after all physical and analog buttons
- Order is fixed and sequential

**Mapping:**
Wireless Button 1 → Byte 0 Bit 0
Wireless Button 2 → Byte 0 Bit 1
...
Wireless Button 128 → Byte 15 Bit 7

---

## 📌 Final Button Order Summary
[ Shifter Buttons (if enabled) ]
→ Button GND
→ Button VCC
→ Button Matrix
→ Analog Buttons (5 per analog pin)
→ Wireless Buttons (optional)

---

## ⚠️ Important Notes

- Button numbering **changes dynamically** depending on:
  - Shifter mode
  - Number of configured GPIO pins
  - Enabled analog and wireless buttons
- Always verify button order using the **Buttons Tab** in the Utility.

---

## ✅ Best Practice

- Decide **Shifter Mode first**
- Configure **physical buttons second**
- Add **analog buttons last**
- Use the **live button monitor** to confirm mapping

This ensures predictable and conflict-free button behavior.
---

## **Next Steps**

➡️ Continue to **[Motor Configuration](motor)** to set up motor parameters.

---

## **Need Help?**
If you encounter any issues or have questions, visit the  
[Discussions](https://github.com/ebolzMagy/EMCFFBV2/discussions) section on GitHub.

---

**Happy building!** 🚀
