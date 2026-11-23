# EMCFFBV2 Utility Guide

The **EMCFFBV2 Utility** is the official Windows host application used to configure, monitor, and update your EMCFFBV2 device. 

The interface is divided into several specialized pages, accessible via the **left navigation bar**. 

> ℹ️ **LITE vs PRO UI:** This guide demonstrates the Utility in **PRO mode** (full features unlocked). If you are using the **LITE** version, several UI elements — such as the **Shifter** page, **Buttons** page, advanced **FFB filters**, and custom **Hardware pin mapping** — will be **locked** and cannot be interacted with. To unlock everything, see **[License Activation](licenseActivation)**.

---

## 🗺️ Interface Overview

![Dashboard UI](images/DashboardUI.png)

### 1. Top Bar
The top bar provides quick access to global controls:
- **User Profile** — Displays your name (if set) and your current license tier (**LITE** or **PRO**).
- **UI Theme** — Toggle between **DARK** (🌙) and **LIGHT** (☀️) mode for the application interface.
- **Window Controls** — Standard Windows controls: **Minimize**, **Maximize/Restore**, and **Close**.

### 2. Left Navigation Bar
Use the sidebar to switch between the Utility's pages:
- 🏠 **Dashboard** — main overview, FFB tuning, and live wheel visualization.
- ⚙️ **Motor** — motor configuration and current limits.
- 📐 **Axis** — steering, throttle, brake, and other axis calibration.
- 🕹️ **Shifter** — XY shifter configuration *(PRO only)*.
- 🔲 **Button** — button mapping info and configuration.
- 📈 **FFB Monitor** — real-time force feedback telemetry.
- ⚙️ **Settings** — Hardware Settings, UI app preferences, UI logs, and firmware flasher.
- 👤 **Account** — license activation and user profile *(bottom of the navbar)*.

### 3. Status Bar
Located at the bottom of the window, the status bar provides real-time telemetry and quick device actions:

**Live Information:**
- 🔌 **Connection Status** — e.g., `Connected`
- 🏷️ **Firmware Version** — e.g., `FW: 2.0.1.3`
- 🧠 **MCU Type** — e.g., `BLACKPILL F401`
- 💾 **RAM Usage** — e.g., `RAM: 33%`
- 🌡️ **Device Temperature** — e.g., `40°C` (turns orange/red if overheating)
- 📊 **HID Rates** — Input and Output polling rates (e.g., `490Hz | 0Hz`)

**Action Buttons (Right Side):**
- **Save to Flash** — permanently saves your current configuration to the device.
- **Clear Flash (Factory Reset)** — erases all settings and restores factory defaults.
- **Reboot** — restarts the device without unplugging it.
- **Hardware Log** — Opens a dialog showing internal device logs for debugging. See [Hardware Log Dialog](#-hardware-log-dialog) for details.
- **Facebook** — opens the official EMC Developer Facebook page.
- **GitHub** — opens the EMCFFBV2 GitHub repository.

## 🚨 Hardware Log Dialog

![Hardware Log UI](images/HWLogUI.png)

The **Hardware Log** dialog (accessible via the bell icon in the bottom-right status bar) displays internal telemetry, system events, and hardware errors. The bell icon will display a red badge with the total number of unread logs.

### Severity Levels

Logs are categorized by severity:

| Severity | Description | Can be cleared? |
|---|---|---|
| 🟢 **INFO** | Normal system events (e.g., pins not configured, encoders initialized). | ✅ Yes |
| 🟡 **WARNING** | Non-fatal issues. The device will continue to operate normally. | ✅ Yes |
| 🔴 **ERROR** | A specific hardware component failed to initialize. | ❌ No |
| 🚨 **CRITICAL** | Severe hardware fault. | ❌ No |

---

### Understanding ERROR vs. CRITICAL

**🔴 ERROR:** 
The firmware is still running. Basic functions like steering and reading axes will work, but the specific hardware component that triggered the error (e.g., a motor, a specific sensor, or a fan) will likely **not function**.

**🚨 CRITICAL:** 
This indicates a potentially dangerous state that could **damage your hardware**. When a CRITICAL error occurs, the firmware immediately enters **Safety Mode**:
- All motor outputs and hardware inputs are **completely disabled**.
- The device will not function until the issue is resolved.
- **You must physically inspect your hardware**, fix the root cause (e.g., overheating MCU, motor driver, brake resistor, PSU overvoltage), and **reboot the device**. 

---

### Log Management

- **Clear All** — Wipes all INFO and WARNING logs from the list. *(ERROR and CRITICAL logs cannot be cleared).*
- **Acknowledge (Ack)** — Clicking acknowledge (either on a single log or via "Acknowledge All") **does not delete** the log. It simply marks the log as **acknowledged**, meaning you have seen it and chosen to leave it in the list.
---

## 📄 Utility Pages

Below is an overview of each page in the Utility.

---

## 🏠 Dashboard

![Dashboard UI](images/DashboardUI.png)

The **Dashboard** is the central hub for tuning Force Feedback (FFB), managing profiles, and monitoring your wheel's live position and torque output.

---

### 🎛️ Force Feedback Settings
...

The Force Feedback panel is divided into two tabs: **Physics** and **Game**. These tabs control how the firmware generates its own effects versus how it processes effects sent by the game.

### Tab: Physics
The **Physics** tab controls the physical characteristics and output limits of your steering wheel. The effects here are synthetic — meaning they are generated directly by the EMCFFBV2 firmware, not by the game.

- **Strength** — The absolute total torque limit that the firmware is allowed to send to the motor. This acts as a safety ceiling to prevent the motor from overpowering or damaging itself.
- **Spring** — A simulated spring effect that is **only active on the desktop** (when no game is running). As soon as a game starts sending FFB signals, this spring effect automatically disables.
- **Damper, Friction, Inertia** — Synthetic effects generated by the firmware. Their behavior depends entirely on the **Effect Priority** setting:
  - **Game:** The firmware's damper, friction, and inertia are **completely ignored**. The wheel only reacts to game signals.
  - **Mix:** If the game sends one of these effects (e.g., Damper), the game's value is **added** to the firmware's synthetic value.
  - **Axis:** The wheel uses **only** the firmware's synthetic effects, ignoring game signals for these three specific effects.

### Tab: Game
The **Game** tab controls how the firmware handles the FFB PID (Physical Interface Device) effects sent by the game.

![Dashboard UI](images/GameTabUI.png)

- **Effect Gains** — Adjust the strength (gain) for each FFB effect received from the game, such as Spring, Friction, Sine, Constant Q, Friction Q, and Damper Q.
- **Filters** — Software filters applied to the game's FFB signals to improve steering feel (e.g., reducing signal spikes or smoothing out harsh movements). 
  > ⚠️ **LITE users:** Filters are **locked (greyed out)** in the LITE version and cannot be adjusted.

---

### 💾 FFB Profile
...

The **FFB Profile** dropdown allows you to quickly save, load, and manage your tuning setups. A profile stores the parameters from both the **Physics** and **Game** tabs, as well as the **Wheel Angle**.

![Dashboard UI](images/ProfileUI.png)

- **Board Config** — This is the default profile that always appears when you first open the Utility. It represents the parameters **currently running inside the board's RAM**. 
  > ⚠️ **Note:** Changes made here are temporary unless you click **Save to Flash** in the status bar. If you reboot without saving, the board reverts to the last saved configuration.
  
- **Adding a Profile:**
  1. Adjust the parameters (Physics, Game, Angle) to your liking.
  2. Click the **three-dot icon (⋮)** next to the profile dropdown.
  3. Select **Add Profile** and enter a name in the dialog that appears.
  
> 💡 **Where are profiles saved?** Profiles are saved on your **host PC**, not inside the board. This allows you to create multiple profiles for different games and load them instantly without using up the board's flash memory.

---

### ⭕ Torque Output & Live Monitoring
...

- **Torque Output Gauge** — Displays the **total actual torque** currently being sent to the motor. 
  > 💡 The gauge will always display live data (e.g., `0%`, `31%`) even if a physical motor is **not** connected. This is extremely useful for troubleshooting to confirm whether a game is actually sending torque signals.
- **Torque History** — An 8-second rolling graph of your torque output.
- **Auxiliary Axes** — Live monitoring for up to 6 additional axes (Y, Z, RX, RY, RZ, SX, SY).
- **Wheel Visualizer** — A real-time 3D representation of your wheel's current angle. You can set the maximum rotation angle (e.g., 360°) and toggle **Enable** / **Invert**.

---

## ⚙️ Motor

![Motor UI](images/MotorUI.png)
---

The **Motor** page is used to configure your motor, set safety limits, and monitor real-time electrical telemetry. 

The page is divided into two main sections: the **Configuration Panel** (left) and the **Live Telemetry Dashboard** (right).

---

## 📊 Live Telemetry Dashboard

The right side of the screen provides real-time data visualization:

- **Telemetry Cards** — Displays live **Voltage**, **Current** (and estimated power draw), **Driver Temp**, and **Brake Temp**.
  > ℹ️ **Power Draw:** The power draw value is a firmware estimate calculated from the motor's phase current. It is **not 100% accurate**, as EMCFFBV2 does not use a dedicated DC bus current sensor.
- **Motor Target** — A live gauge and 1.6-second history graph showing the actual current target being sent to the motor.
- **Brake Resistor** — Shows the current PWM duty cycle (%) of the brake resistor and its recent history.
- **Current Sense** — A live graph showing the phase currents (A, B, C) of the motor. 
  > ℹ️ **Note:** This telemetry is only active and visible if **Enable Current Control** is checked in the configuration panel.

---

## ⚙️ Motor Configuration

### Motor Control Modes
Before adjusting limits, you must understand how EMCFFBV2 handles motor control. There are three distinct modes depending on your hardware capabilities:

1. **Voltage Mode** — Used if you do **not** have any hardware current sensing. The firmware controls the motor by adjusting voltage (PWM duty cycle).
2. **Estimated Current Control** — Used if you do **not** have hardware current sensing, but you **do** input the motor's `Phase Resistance`. By knowing the voltage and the phase resistance, the firmware can *estimate* the current. 
   > 💡 **Note:** This is an estimation and not as accurate as true hardware current sensing, but it is **highly recommended** over simple Voltage Mode.
3. **True Torque Control** — Used if you have **hardware current sensing** installed (and **Enable Current Control** is checked).

---

### Parameters (Left Panel)

#### Basic Parameters
- **Invert Motor Direction** — Reverses the motor's rotation direction. *(Applies to BDC motors only; BLDC direction is handled automatically).*
- **Phase Resistance** (Ω) — The internal resistance of the motor coils. Used for *Estimated Current Control*.
- **Phase Inductance** (H) — Used for advanced BLDC motor tuning.
- **KV** (Rpm/V) — The velocity constant of the motor. *(Applies to BLDC motors only).*

#### Limit Settings
- **Current Limit** (A) — The maximum current allowed. 
  > ⚠️ **Note:** This limit only applies if you have enabled Current Control or set a Phase Resistance > 0. It is also scaled by the **Strength** slider on the Dashboard. *Example: If Strength is 50% and Current Limit is 5A, the maximum output current will be limited to 2.5A.*
- **Regen Current** (A) — The maximum allowable regenerative braking current.
- **Min / Max DC Current** (A) — The maximum allowable DC bus current. *Ideal when using hardware current sensing.*
- **Under Voltage** (V) — Triggers an **ERROR** if the PSU voltage drops below this value. *(Requires VSENSE connection).*
- **Over Voltage** (V) — Triggers a **CRITICAL** fault if the PSU voltage exceeds this value to protect the hardware. *(Requires VSENSE connection).*
- **PSU Calibration Factor** (0.0 - 1.0) — Used to calibrate the voltage reading. 
  > 🧮 **Formula:** `Factor = Actual Voltage (multimeter) ÷ Voltage Displayed in Utility`

#### Torque / Current Control
- **Enable Current Control** — Check this if your hardware has a real current sensor (True Torque Control). 
  > ⚠️ **Note:** When enabled, Phase Resistance, Inductance, and KV parameters are ignored.
- **P, I, Filter** — PI controller tuning parameters. These only function when **Enable Current Control** is active.

#### Temperature & Safety
- **Over Temperature (Driver)** — Triggers a fault if the motor driver exceeds this temperature. *(Requires `DRVx_TEMP` enabled in Hardware Settings).*
- **Driver Fault Logic** — Configures the behavior of the driver's fault pin (Low or High). *(Requires `DRVx_FAULT` enabled in Hardware Settings).*
- **Over Temperature (Brake Resistor)** — Triggers a fault if the brake resistor exceeds this temperature. *(Requires `BRK_TEMP` enabled in Hardware Settings).*

---

## 📐 Axis

![Axis UI](images/AxisUI.png)
---

The **Axis** page is used to calibrate sensor inputs, configure rotation limits, and tune the response curve for each axis.

At the top of the page, you can select which axis to configure using the tabs:
**Axis X (FF)** | **Axis Y** | **Axis Z** | **Axis RX** | **Axis RY** | **Axis RZ** | **Axis SX** | **Axis SY**

> ℹ️ **Axis X (FF)** is the steering axis (Force Feedback). It has an **FF** badge and will automatically save its Center calibration data from the Dashboard (see Offset below). Other axes (Y, Z, RX, etc.) are standard auxiliary axes.

---

## ⚙️ Sensor Calibration & Limits

The left panel allows you to define the physical range and behavior of your sensor.

- **Min / Center / Max** — Defines the raw sensor values for the minimum, center, and maximum positions.
  > 💡 **Recommended for Axis X (FF):** For Force Feedback steering wheels using high-resolution sensors (Encoders, SPI), it is highly recommended to leave these values at their **default** settings and let the firmware handle the resolution.
  > 💡 **Analog Calibration Tip (Pedals/Throttle):** For analog sensors (potentiometers/Hall), calibrate by finding the physical limits:
  > 1. **Min:** Fully release the pedal, then press it *slightly* and click **`< Set Min`**.
  > 2. **Max:** Fully press the pedal, then release it *slightly* and click **`Set Max >`**.
  > *(This ensures the sensor reaches 100% before hitting the physical end-stop, preventing dead zones).*
  
- **Offset** — A read-only value representing the sensor's center calibration offset. 
  > ℹ️ **How it works:** This field cannot be edited manually. It automatically populates when you click the **Center Wheel** button on the Dashboard. If you are using a quadrature encoder with a **Z/Index** channel, or an SPI sensor, the firmware will use this offset for automatic calibration. *(Note: This does not apply to standard analog sensors).*
  
- **Ratio** — A multiplier for the sensor input. Useful if your sensor has a mechanical gear ratio or reduction.
- **Enabled / Inverted** — Toggles the axis on/off, or reverses its direction (e.g., if pressing the throttle reads 100% when it should be 0%).

---

## 📈 Response Curve (PRO)

The right panel controls how the physical sensor movement is translated into in-game inputs. This is useful for making pedals feel more realistic or less linear.

- **Curve Presets** — Select from the dropdown:
  - **Linear** — 1:1 movement (default).
  - **Exponential** — Less sensitive near the center, more sensitive at the edges.
  - **Center Deadzone** — Ignores slight movements near the center.
  - **Soft** — Smooth, gradual response.
  - **Aggressive** — Faster response with less physical movement.
  - **Custom** — Allows you to manually drag the nodes on the graph to create your own curve.
- **Reset Button (🔄)** — Reverts the curve back to the default **Linear** setting.
- **Angle Slider** — Defines the maximum rotation angle (e.g., 360°) for FFB axes.

---

## 🕹️ Shifter

![Shifter UI](images/ShifterUI.png)
---

The **Shifter** page allows you to configure analog shifters and use analog inputs to trigger virtual buttons. This page is part of the **PRO** feature set; it is locked in LITE mode.

The page is divided into two main panels: **Analog Shifter** (left) and **Analog to Buttons** (right).

---

## 🕹️ Analog Shifter

This panel is used to map an analog joystick or potentiometer to a gear shifter mechanism.

### Shifter Mode
The available modes in the dropdown depend on how your hardware pins are configured in the **Hardware Settings**. If a required pin is missing, the mode will not be selectable.

- **Sequential** — Available if the `ANALOG Y SHIFTER` pin is mapped. Moves up and down through gears sequentially.
- **G29 Style** — Available if `ANALOG Y SHIFTER`, `ANALOG X SHIFTER`, and `XY SHIFTER REV` pins are mapped. Simulates the Logitech G29 H-pattern shifter behavior.
- **Generic XY** — Available if only `ANALOG Y SHIFTER` and `ANALOG X SHIFTER` pins are mapped. A standard 2-axis H-pattern shifter.

### Calibration
Calibrate the mechanical limits to ensure the firmware reads the gear slots accurately:
1. Move the shifter to its extreme physical limits.
2. Click **X MIN**, **X MAX**, **Y MIN**, and **Y MAX** to lock in the sensor values.
3. Adjust the purple **X and Y grid lines** (by dragging the nodes on the graph) so they align perfectly with the mechanical gates of your shifter. The live crosshair (e.g., `1617`, `1305`) shows your current shifter position.

- **Shifter Debounce** — Adjusts the delay (in milliseconds) to prevent double-shifting or ghost inputs when the metal shifter clanks through the gate.

---

## 🔲 Analog to Buttons

This panel allows you to convert a single analog input (like a potentiometer or analog paddle) into multiple virtual buttons.

> ℹ️ **Auto-detected:** This panel appears automatically if you have configured pins with the `ANALOG TO BUTTON` mode in the Hardware Settings.

- **How it works:** Each analog channel (e.g., `PA5`, `PB0`, `PB1`) can be divided into up to **5 virtual buttons**.
- **Thresholds:** The sliders represent the trigger points. You can drag these nodes left or right to set exactly where the analog signal crosses the threshold to register a button press.
- **Live Value:** The number on the far right (e.g., `91`, `142`, `170`) shows the current live reading of that analog pin.
- **Reset Button** — Resets the thresholds back to their default evenly-spaced positions.

---

## 🔲 Button

![Button UI](images/ButtonUI.png)
---

The **Button** page is where you map physical inputs to HID outputs, configure button behaviors (like toggles or POV hats), and monitor live button states. 

> ℹ️ **PRO Feature:** Advanced button modes (everything except **Normal**), shift modifiers, and custom timers are **locked in the LITE version**. LITE users are restricted to standard Normal buttons only.

---

## 🗺️ Button Mapping Info

![Button Mapping Info](images/ButtonUI2Map.png)

Because EMCFFBV2 supports various hardware configurations (matrices, analog-to-buttons, shifters, etc.), the physical button order is determined dynamically by your **Hardware Settings**.

Click the **Info (i) icon** in the top right to open the **Button Mapping Info** dialog. This shows exactly which physical inputs are assigned to which logical buttons in the Utility:
- **Shifter Pins** — Mapped first (e.g., `Button 1` to `Button 8` for an XY Shifter).
- **GND Pins** — Direct-wired buttons to GND (e.g., `Button 9` on `PB14`).
- **VCC Pins** — Direct-wired buttons to VCC.
- **Matrix Pins** — Row/Column grid inputs.
- **Analog to Button Pins** — Each analog pin takes up **5 logical button slots**, based on the thresholds set on the [Shifter page](Shifter#-analog-to-buttons).
- **Wireless Buttons** *(ESP32 only)* — If wireless button input is enabled, these are mapped last.

---

## ⚙️ Button Settings

The right panel lists all available logical buttons (up to 128). You can use the **Search** bar to find specific buttons.

For each button, you can configure:

- **Invert** — Reverses the input logic (useful if your wiring is active-low instead of active-high).
- **Disable** — Temporarily disables this button.
- **LED Color Picker** — The two colored circles (e.g., green/red) are color pickers. They allow you to set custom colors for RGB LED buttons (e.g., pressed/unpressed states), provided a pin is mapped to `LED NEOPIXEL` in the Hardware Settings.
- **Type** — The logical behavior of the button. (See modes below).
- **On / Off Timers** — Adjusts how long a button press or release is held (in milliseconds).

### Button Modes

You can assign one of the following modes to each button:

- **Normal** — Standard press-and-hold button.
- **Toggle** — Pressing the button toggles the state (press once for ON, press again for OFF).
- **Toggle Switch** — Specifically designed for physical toggle switches.
- **Dual Toggle** — Sends a quick pulse on both press and release.
- **POV1 / POV2 / POV3 / POV4 (Up, Down, Left, Right, Center)** — Maps the button to a directional Hat (D-Pad) instead of a standard button. (POV3 and POV4 are hidden in the dropdown scroll but available).
- **Encoder A / Encoder B** — Used to simulate a rotary encoder using two standard buttons. You must assign one button as `Encoder A` and another as `Encoder B`. The firmware will read the pulses to determine rotation direction.
- **Sequential Button / Sequential Toggle** — *(🚧 Under Development)* Used for rotary switches. Only one button in the sequence can be active at a time.
- **Radio Button** — *(🚧 Under Development)* Grouped behavior (like a car radio). Selecting one button automatically deselects the others in the same group.

---

## 📊 Button & POV Output (Left Panel)

The left panel provides real-time visual feedback of your HID output:

- **Button Output** — Displays the live state of all active logical buttons. 
  - The header shows a summary of your hardware configuration (e.g., `17 BUTTONS`, `8 Shifter`, `2 GND`, `15 Analog`).
  - `1` to `17` are lit up in the screenshot, indicating the assigned buttons based on the active hardware pins.
- **POV Output** — Displays the live state of your 4 available POV hats (POV1 to POV4). It visually highlights which direction is currently being triggered.

---

## 🌐 Wireless Buttons (ESP32 Only)

If you are using an **ESP32-S3** with `enableWireless` active, the firmware can receive button inputs from an external wireless module (ESP-NOW). 
These buttons are mapped automatically at the end of the list and appear in the Button Mapping Info dialog.

---

## 📈 FFB Monitor

![FFB Monitor UI](images/FFBMonitorUI.png)
---

The **FFB Monitor** page is a real-time diagnostic tool that displays the exact Force Feedback effects being sent by the game to the device at any given moment.

> ℹ️ **Monitoring Only:** This page is strictly for debugging and monitoring. Because the host PC continuously polls the firmware for this data, leaving this page open continuously adds unnecessary USB traffic. Use it to verify your FFB setup, then switch back to other pages.

---

## 🎛️ Supported FFB Effects

The grid of cards displays the live telemetry for each FFB effect. The EMCFFBV2 firmware supports the following PID (Physical Interface Device) effects:

- **Constant** — A steady, continuous force pushing in a single direction.
- **Spring** — Simulates a spring pulling the wheel back to the center position.
- **Sine** — A smooth, oscillating wave force (often used for engine vibration or road texture).
- **Damper** — Creates resistance based on the speed of rotation (feels like steering through thick mud).
- **Friction** — Creates constant resistance regardless of rotation speed.
- **Inertia** — Simulates the physical weight and momentum of the steering wheel.
- **Square, Ramp, Triangle** — Various geometric wave patterns used for specific textures or vibrations.
- **Sawtooth Up / Sawtooth Down** — Asymmetric wave patterns for unique force sensations.
- **Custom** — User-defined force profiles generated by specific game engines.

### Active vs. Inactive States
- **Active (Highlighted):** When a game sends an effect, the card lights up (e.g., purple border), shows the current percentage (e.g., `60%`), and displays the raw force value.
- **Inactive (Greyed out):** If the game is not currently sending that specific effect, the card dims and displays `Inactive`.

> 💡 **Game Implementation Notes:** Not all games use all these effects. Some games might only send a single **Constant** force, or a combination of **Constant + Damper**. Other games simulate complex forces (like sine or spring) by rapidly layering or stacking multiple Constant forces. The monitor shows exactly how the game is programmed.

---

## 🎯 Total Force

At the top of the monitor, you will see the **Total Force** cards for **Axis X** (Steering) and **Axis Y** (Auxiliary/Joystick).

- This displays the final calculated force after all active game effects are combined.
- **Strength Limit Applied:** The percentage shown here is the **final output** after being clamped by the **Strength** slider on the [Dashboard](Dashboard). *Example: If the game commands 100% force, but your Dashboard Strength is set to 50%, the Total Force will show 50%.*
- **Axis Y FFB (Experimental):** Force Feedback on Axis Y is only available if the **Joystick mode** is enabled in the Hardware Settings. 
  > ⚠️ **Experimental Feature:** Y-axis FFB is currently in an experimental stage and has not been fully tested across all games and hardware configurations. Use with caution.

---

## 🛠️ EMCFFB Test & Diagnostics (Coming Soon)

The right panel is reserved for **EMCFFB Test & Diagnostics**. 

> 🚧 **Coming Soon:** This section will provide built-in automated tests to verify motor direction, sensor calibration, and hardware health without needing a third-party game.

---

## ⚙️ Settings

![Settings UI](images/HWSettingsUI.png)
---

The **Settings** page is the core of your hardware configuration. It is divided into three tabs: **Hardware**, **UI Settings**, **Log**, and **Flasher**.

> ℹ️ **PRO Feature:** Configuring **Pin Mode** (custom pin mapping) is strictly a **PRO** feature. LITE users are locked to the default hardware pin layout.

---

### 🔌 Tab: Hardware

### 1. Pin Mode (Left Panel)
![Pin Mode UI](images/HWPinModeUI.png)

This panel allows you to assign specific functions to every GPIO pin on your microcontroller.

- **STM32 Boards:** The available pins are auto-detected and restricted to the physical pins supported by your specific chip.
- **ESP32-S3 Boards:** You can freely map functions to almost any available GPIO pin.
- Use the **Search bar** to quickly find a specific pin (e.g., `PA5`, `GPIO23`).

**Available Pin Modes:**
- **Buttons & Shifter:** `BUTTON GND`, `BUTTON VCC`, `BUTTON ROW`, `BUTTON COLUMN`, `ANALOG TO BUTTON`, `ANALOG X SHIFTER`, `ANALOG Y SHIFTER`, `XY SHIFTER REV`.
- **Axes & Sensors:** `ANALOG AXIS`, `ENCODER1 A/B/I`, `ENCODER2 A/B/I`, `SPI`, `I2C`.
- **Motor Control (DRV1/DRV2):** `DRVx PWM_A/B/C`, `DRVx PWM_AL/BL/CL` (for 6-PWM BLDC), `DRVx EN`, `DRVx FAULT`, `DRVx CAL`, `DRVx_CSENSE A/B/C`, `DRVx TEMP`.
- **Power & Safety:** `VSENSE` (Voltage sense), `BRAKE RESISTOR`, `BRK TEMP`.
- **Misc:** `LED NEOPIXEL`, `FAN PWM`.

---

### 2. Hardware Configuration (Right Panel)
This panel dynamically changes based on the Pin Modes you have assigned.

#### FFB Axis
- **None / Wheel (X) / Joystick (X & Y)** — Selects the primary axis for Force Feedback. Choosing **Joystick** enables experimental FFB on both X and Y axes.

#### WiFi Configuration *(ESP32-S3 PRO Only)*
- **Enable WiFi** — Allows wireless connectivity. *(Not available on STM32).*
- **SSID / Password** — Credentials for your primary WiFi network.
- **Fallback SSID / Password** — The device will broadcast its own Access Point if it fails to connect to the primary network.

#### Axis Sensors
Map your inputs to logical axes: `Axis X`, `Axis Y`, `Axis Z`, `Axis RX`, `Axis RY`, `Axis RZ`, `Axis SX`, `Axis SY`. The dropdown choices are generated based on the pins you assigned in Pin Mode (e.g., `PA0`, `ENCODER1`).

#### Encoder Configuration
- **CPR (Counts Per Revolution)** — Set the resolution of your encoder. *Formula: `PPR × 4` (for quadrature).*
- **Encoder External Pullup** — Check this if you are using an encoder powered by 5V (or an external source) that requires a pull-up resistor.

#### Motor Configuration
- **Motor X / Motor Y** — Select which motor to configure.
- **PWM Mode** — The driver interface (e.g., `1PWM+1DIR`, `3PWM`, `6PWM`). The options depend on your Pin Mode setup.
- **Pole Pairs** — The number of pole pairs in your motor. *(BLDC motors only).*
- **Frequency** — The PWM switching frequency in Hz (e.g., `20000` Hz ).
- **Calibration Voltage** — Used for motor alignment/calibration. *(BLDC motors only).*

#### Current Sense
*Available only if `DRVx CSENSE_A/B/C` pins are assigned.*
- **Sense Sensor** — Choose **HALL EFFECT** (e.g., ACS712) or **OPAMP** (e.g., INA240, discrete shunt).
- **Ratio (mV/A)** — Sensitivity rating for Hall effect sensors.
- **Shunt (Ω) & Gain (V/V)** — Shunt resistor value and amplifier gain (used for OPAMP).

#### PSU Configuration
*Available only if `VSENSE` pin is assigned.*

- **PSU Voltage** — Set this to match the actual voltage of your power supply (e.g., 24V, 48V).
- **Divider R1 / Divider R2** — The resistor values used in your physical voltage divider circuit. 
  > 🧮 **Voltage Divider Formula:** 
  > If you are building your own VSENSE circuit, the voltage that reaches the MCU pin must not exceed its maximum ADC limit (usually 3.3V). The formula to calculate the output voltage (V_out) is:
  > `V_out = V_in × [ R2 / (R1 + R2) ]`
  > *Example:* If your PSU is `24V`, and you use `R1 = 18,000Ω` (18k) and `R2 = 1,000Ω` (1k), then `V_out = 24 × (1000 / 19000) = 1.26V`. This is a safe voltage for the MCU to read. The firmware will use these R1/R2 values to calculate the original `24V` back from the `1.26V` reading.

#### Brake Resistor Configuration
*Available only if `BRAKE RESISTOR` pin is assigned.*

A brake resistor is used to safely dissipate excess energy generated by the motor during **regenerative braking** (when the motor acts as a generator and pushes energy back into the system). If this energy is not dissipated, it can cause the PSU voltage to spike and trigger an **Overvoltage CRITICAL error** (potentially damaging the hardware).

- **Resistance (Ω) & Power (W)** — The specs of your physical brake resistor. Ensure the power rating is sufficient to handle the energy being dumped.
- **Brake Start (V) / Brake Max (V)** — Defines the voltage thresholds where the brake resistor engages:
  - **Brake Start:** When the PSU voltage exceeds this value, the firmware begins to pulse the brake resistor (PWM) to bleed off excess voltage.
  - **Brake Max:** If the voltage reaches this threshold, the brake resistor engages at **100% duty cycle** to dump energy as fast as possible.

> 💡 **How it relates to Regen Current:** The maximum amount of energy the motor can push back is limited by the **Regen Current** setting on the [Motor page](Motor). If the Regen Current is set too high and your PSU cannot absorb it, the brake resistor will work overtime. Make sure your brake resistor's power rating (W) can handle the maximum electrical load without overheating.

#### Fan Settings
*Available only if `FAN PWM` pin is assigned.*
- **Auto** — The fan speed automatically adjusts based on device temperature.
- **Fan Speed** — Manual speed control (0% to 100%) if Auto is disabled.

> ⚠️ **Important:** After changing any hardware settings, you must click **Hold to Save & Reboot** at the bottom of the page. The device will restart to apply the new configuration.

### Tab: UI Settings

![UI Settings UI](images/UISettings.png)

This tab allows you to customize the look and feel of the EMCFFBV2 Utility.

#### Appearance
- **Dark Mode** — Toggle between Light and Dark theme for the application interface.
- **Accent Color** — Choose a primary highlight color for the UI from the predefined palette, or pick a custom color using the color picker.

#### User
- **Username** — Enter your name. This will be displayed in the top-left corner of the application.
- **Email** — Enter your email address (used for license delivery if needed).

#### Performance
- **Input Rate** — Sets the UI refresh rate for live data (telemetry, wheel visualizer). Available options: `15 FPS`, `30 FPS`, `60 FPS`, and `120 FPS`. 
  > 💡 **Note:** Higher FPS provides smoother visuals but increases CPU usage on your host PC. `60 FPS` is the recommended default.
- **Enable Animations** — Toggles UI transition animations. *(🚧 Under Development)*

#### Torque Display
- **Unit** — Choose how torque is displayed on the Dashboard: `Percentage (%)` or `Newton-Meters (Nm)`.
- **Max Torque** — If `Nm` is selected, input the maximum torque rating of your motor here so the Utility can convert percentages into accurate physical values.

#### Wheel Image
- **Custom Steering Wheel** — The Utility uses a default wheel visualizer. You can click **Browse** to upload a custom image of your own steering wheel. Click **Reset** to revert to the default image.

#### Reset
- **Restore Default Settings** — Resets all UI Settings (theme, colors, input rate, etc.) back to their factory defaults. *(Does not affect Hardware Configuration).*

---

### Tab: Log

![Log UI](images/LogUI.png)

The **Log** tab contains the **Application Log Viewer**. It records the communication history and internal events between the Utility (Host PC) and the EMCFFBV2 device.

> ℹ️ **Note:** This log is strictly for the **Utility App**. For hardware/firmware errors (like overvoltage or over-temperature), use the **Hardware Log** (bell icon in the bottom right corner).

**What is recorded here:**
- Device connection/disconnection events.
- Firmware version checks.
- Configuration sending status (e.g., "All HW settings successfully sent").
- File loading errors or communication faults.

**Log Management:**
- **Clear All Errors** (🗑️ Trash Icon) — Clears the current log history.
- **Select All && Copy All** (📋 Copy Icon) — Copies the entire log to your clipboard (useful for reporting bugs).
---

### Tab: Flasher

The **Flasher** tab is used to update your device's firmware directly from the Utility, without needing external tools like ST-LINK or DFU mode.

The Utility will automatically detect your connected MCU and list only the compatible firmware files for your board. To enter bootloader mode and flash the new firmware, simply click **Enter Bootloader** and follow the on-screen steps.

> ⚠️ **ESP32-S3 Users:** Because the ESP32 does not retain the license key across flashes, you will need to re-enter your PRO license after flashing via this tab.

➡️ **For detailed step-by-step instructions on how to use the Flasher, please refer to the [Installation Guide — Part 3](Installation#part-3--firmware-updates-via-emcffbv2-utility-flasher).**

---

## 💬 Need Help?

- 🐛 **Bug reports & feature requests:** [GitHub Issues](https://github.com/ebolzMagy/EMCFFBV2/issues)
- 💡 **Questions & community:** [GitHub Discussions](https://github.com/ebolzMagy/EMCFFBV2/discussions)