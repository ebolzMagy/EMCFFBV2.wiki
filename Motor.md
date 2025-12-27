# Motor Configuration

<img width="1280" alt="enterMotor" src="https://github.com/user-attachments/assets/60911c41-29d0-4327-ba8b-17136f9bc216" />

<img width="1280" alt="motorMain" src="https://github.com/user-attachments/assets/8764a0be-95e1-44d6-a33e-fde0452df6eb" />

---

## Motor Status & Monitoring

This section displays **real-time motor status, telemetry, and plots**.

### Motor Header
- **Motor Type**: Displays the active motor type  
  - Example: `BLDC MOTOR`
- **Status**
  - 🟢 **READY** – Motor initialized correctly
  - 🔴 **ERROR/CALIBRATRION ERROR** – Motor fault detected

### Real-Time Information
- **Voltage (V)**: Measured PSU voltage
- **Current (A)**: Measured motor current
- **Power (W)**: Calculated motor power
- **Sensor Angle(SA)**:Current sensor angle
- **Velocity(VL)**: Current motor velocity
- **Electrical Angle(EL)**: Electrical / mechanical angle
- **Anti-Cogging Status**: ON / OFF
- **Cogging Compensation (CC)**: Cogging Compensation Map value
- **Q Current**: Torque-producing current component

---

## Encoder & PWM Configuration

### Encoder
- **CPR**: Encoder counts per revolution  
  Example: `4000`
- Required for:
  - BLDC motors
  - FOC / 3PWM mode
  - Anti-cogging

### PWM
- **PWM Frequency (Hz)**: Switching frequency for motor driver  
  Example: `20000 Hz`
- **Pole Pairs**: Number of motor pole pairs  
  ⚠️ Used only for BLDC / 3PWM mode

### Actions
- **Reinit Motor and Reboot**  
  Reinitializes motor parameters and restarts the controller.

---

## **Motor Parameters & Limits**

This section explains the **Params** and **Limit** tabs in the **Motor Configuration** page.  
These settings define the **electrical model**, **current limits**, and **safety boundaries** for the motor and power system.

---

## **Params Tab**
The **Params** tab defines the motor’s electrical characteristics and base current limit.  
These values are critical for accurate torque control and system stability.

<img width="330" alt="params" src="https://github.com/user-attachments/assets/d7d9cc99-77ea-4d4a-86df-ef7fd244eff1" />

### **Parameters**
- **Current Limit (A)**  
  Maximum allowable motor phase current.  
  This directly limits the maximum torque output of the motor.

- **Phase Resistance (Ω)**  
  Motor phase resistance.  
  Used by the controller to estimate voltage drop and current behavior.

- **Phase Inductance (H)**  
  Motor phase inductance.  
  Affects current response speed and FOC stability.

- **KV (RPM/V)**  
  Motor velocity constant.  
  Used for voltage and torque estimation, especially when using voltage-based control.

---

### 🔎 **Important Notes**
- **When using Current Sensing (INLINE or LOW-SIDE)**  
  - **Phase Resistance**, **Phase Inductance**, and **KV** are **NOT critical** and can be left at default values.  
  - The controller regulates torque based on **measured current**, not estimated current.

- **When NOT using Current Sensing**  
  - **Phase Resistance**, **Phase Inductance**, and **KV are REQUIRED**.  
  - The firmware estimates motor current from **voltage, motor model, and back-EMF**.
  - Incorrect values may cause:
    - Inaccurate torque output
    - Unstable motor behavior
    - Overcurrent or weak force feedback

---

### ⚠️ **Safety Warning – Read Carefully**
This warning applies **ONLY when using Voltage Mode or when Current Sensing is DISABLED**.

Incorrect motor parameters—**especially too LOW KV**—can cause **dangerous and unpredictable behavior**, including uncontrolled motor rotation and excessive force.

> When **Current Sensing is enabled**, torque is limited by measured current and this risk is significantly reduced.


- If **KV is set too LOW**:
  - The motor may **spin continuously or violently**
  - Sudden or aggressive force output
  - Potential mechanical damage or personal injury
  - This can be **dangerous for the user and hardware**
  - Pull strongly in one direction

---

### ✅ **Recommended Safe Procedure (No Current Sensing)**
1. **Start with a HIGH KV value** (safer, lower torque response)
2. Gently **push then release the steering wheel by hand**
3. If the wheel feels:
   - **Too heavy / aggressive or self-rotating** → **KV is TOO LOW**
   - **Light but feels damped / resistant** → **KV is TOO HIGH**
   - **Light, smooth, and responsive** → **KV is close to optimal**
4. **Reduce KV gradually** (small steps)
5. Repeat until:
   - The wheel feels **smooth and light**
   - No self-rotation or runaway behavior occurs

⚠️ **Never start with a very small KV value**
⚠️ **Never attempt to fight or hold the motor by force**
---

### 🚨 **If the Motor Spins Uncontrollably**
Immediately perform **ONE** of the following:
- Press the **Emergency Stop / Kill Switch**
- **Turn OFF the motor PSU**
- **Reboot the device** via **System → Hardware**
- Physically disconnect power if necessary



---

### 🧠 **Why This Matters**
- With **current sensing** → torque is controlled using **real current feedback** (high accuracy).  
- Without **current sensing** → torque is estimated from the motor’s electrical model, so accurate parameters are essential.

> ⚠️ **Recommendation**  
> - If **current sensing is enabled** → focus on **Current Limit** and PID tuning.  
> - If **current sensing is disabled** → always enter motor parameters based on:
>   - Motor datasheet, or  
>   - Direct measurement (**recommended for best performance**)


---

## **Limit Tab**
The **Limit** tab defines **electrical protection and safety limits** for the power system and motor.

<img width="330" alt="limit" src="https://github.com/user-attachments/assets/b19b4911-ce4f-4333-97ea-dbf72484c784" />

### **Voltage Limits**
> ⚠️ Requires GPIO pin mode: `VSENSE`

- **Under Voltage (V)**  
Minimum allowed DC bus voltage.  
If the voltage drops below this threshold, the motor will be **disabled** to protect the system.

- **Over Voltage (V)**  
Maximum allowed DC bus voltage.  
Persistent over-voltage will **disable the motor**.

---

### **Current Limits**
> ⚠️ Requires Current Sensing INLINE or LOWSIDE

- **Regen Current (A)**  
  Maximum regenerative current allowed when the motor is back-driving  
  (e.g., steering wheel returning force).

- **Min DC Current (A)**  
  Minimum DC current limit (negative direction).  
  Controls reverse or regenerative current flow.

- **Max DC Current (A)**  
  Maximum DC current limit (positive direction).  
  Protects PSU and motor driver from overcurrent conditions.

---

## ✅ **Best Practices**
- Set **Current Limit** conservatively during initial testing.
- Ensure **Over Voltage** matches PSU and motor driver capacitor ratings.
- Tune **Regen Current** carefully to avoid PSU over-voltage.
- Verify limits while monitoring:
  - DC voltage
  - Phase current
  - Brake resistor activity

### 🚨 **Critical Protection Behavior**
If **any** of the following conditions occur:
- Under Voltage
- Over Voltage
- DC current exceeds **Min** or **Max** limits
- Brake Resistor EMCERGENCY ON 

Then:
- ❌ The **motor output is immediately disabled**
- ❌ All motor inputs are blocked
- 🚨 A **CRITICAL ERROR** state is triggered

> ⚠️ **Important**
> - Clicking **Acknowledge** or **Clear Error** will **NOT** recover the system  
> - A **FULL MCU RESTART (power cycle or reset)** is **REQUIRED** to clear a critical error

This behavior is intentional and designed to protect:
- Motor driver
- Power supply
- MCU
- Mechanical system

---

Correct configuration of **Params** and **Limit** ensures:
- Stable torque response  
- Hardware protection  
- Longer motor and driver lifespan

---
### PID Control
Used for **current / torque control**.

<img width="308" alt="PID" src="https://github.com/user-attachments/assets/483bf1af-72ad-4c5b-a29e-22f74bceb207" />

| Parameter | Description |
|---------|-------------|
| **P** | Proportional gain |
| **I** | Integral gain |
| **D** | Derivative gain |
| **Filter** | Low-pass filter for PID output |
| **Ramp** | Output ramp rate |

> ⚠️ Incorrect PID values may cause oscillation or motor instability.

---

## Power Configuration

### **PSU & Voltage Sensing**

- **PSU Voltage**  
  Displays the configured DC bus voltage.  
  > ℹ️ If a **VSENSE** pin is configured, this value is **automatically detected and updated** based on the measured voltage.

- **Calibration Factor**  
  Voltage calibration multiplier used to align the measured voltage with the actual PSU voltage.

  **Calibration Formula**  
  Calibration Factor = Actual Voltage / Measured Voltage

- **Resistor Divider (R1 & R2)**  
Defines the resistor divider used for DC bus voltage sensing.

**Design Example**  
For a maximum input voltage of **60V** and an ADC reference voltage of **3.3V**:
R2 = (Vout × R1) / (Vin − Vout)

Where:
- **Vin** = 60V (maximum DC bus voltage)
- **Vout** = 3.3V (ADC reference voltage)
- **R1, R2** = resistor values in ohms

---

## Brake Resistor Configuration

Used to protect PSU from **regenerative voltage spikes**.

### Parameters
- **Brake Resistance (Ω)**: Value of the brake resistor
- **Brake Power (W)**: Maximum brake dissipation
- **Brake Start (V)**: Voltage where braking begins
- **Brake Max (V)**: Maximum allowed voltage

### Status Indicators
- **Brake Active**: ON / OFF
- **Emergency**: ON / OFF
- **Duty Cycle**: Brake PWM duty cycle (%)

> ⚠️ Requires GPIO pin mode:
> - `VSENSE`
> - `BRAKE_RESISTOR`

---

## Current Sensing

### Live Phase Current
Displays real-time current for each motor phase:
- **CsA**
- **CsB**
- **CsC**

> ℹ️ Current sensing is fully supported **only in 3PWM (BLDC) mode**.

---

## Anti-Cogging _(EXPERIMENTAL)_

- **Anti-Cogging Enable**
- Reduces torque ripple at low speed
- Requires:
  - Encoder
  - BLDC motor
  - 3PWM mode

---

## Real-Time Plots

### Voltage Plot
- Displays PSU voltage over time
- Useful for:
  - Brake resistor tuning
  - Detecting over-voltage events

### Current Plot
- Displays phase currents
- Helps identify:
  - Noise
  - Offset
  - Wiring issues

---

## Troubleshooting Motor Error

If motor status turns **RED**, check the following:

1. **Power Supply**
   - Motor PSU must be ON before MCU
2. **Encoder Wiring**
   - Incorrect or missing encoder causes init failure
3. **Motor Driver Pins**
   - PWM and Enable pins correctly assigned
4. **Pole Pairs**
   - Must match motor specification
5. **Current & Voltage**
   - Check plots for abnormal values
6. **Reboot Sequence**
   - PSU ON → MCU ON

---

## Next Steps

➡️ Continue to [Wiring](wiring) for wiring examples.

---

### Need Help?
Visit the [Discussions](https://github.com/ebolzMagy/EMCFFBV2/discussions) page for support.

---

**Happy building!** 🚀
