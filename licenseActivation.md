# License Activation

EMCFFBV2 uses a **modular licensing model**:

- ✅ **LITE** — free, no license required (limited features)
- 🔒 **PRO** — license required to unlock the full feature set (all FFB effects, unlimited axes/buttons, XY shifter, custom pinout, no current limit)

> ℹ️ **FFB is available in LITE too** — but with filters disabled and hardware limits. See [Home → LITE vs PRO](Home#-licensing--lite-vs-pro) for the full comparison.

**Each board requires its own license.** If you have 3 boards and want PRO on all of them, you need 3 licenses.

> ⚠️ **EMCFFBV1 licenses are NOT compatible** with EMCFFBV2 — different projects, different licensing systems.

---

## 🔑 How to Activate a PRO License

1. Open **EMCFFBV2 Utility** and click the **Account icon** at the bottom of the left navbar.

   ![UtilityLicense](images/UtilityLicense.PNG)

2. Fill in the following (both optional — only used for display and license delivery):
   - **Name** — shown in the top-left corner of the Utility
   - **Email** — used to send your license key

3. Copy the **ChipID** shown in the Utility. This uniquely identifies your board.

4. Send a minimum donation of **10 USD** using one of the payment methods below.  
   **Include your ChipID and email** in the payment note / message.

5. Send your **payment confirmation** (proof of payment, ChipID, and email) to **one of the contacts below**.

6. You will receive your **License Key** via email.

7. Paste the **License Key** into the box in the Utility and confirm.

8. If the license is valid, the board will restart and **all PRO features will be unlocked**.

---

## 💳 Payment Methods

### PayPal (10 USD minimum)
👉 [paypal.me/ebolzmagy](https://paypal.me/ebolzmagy)

### Crypto — USDT (10 USDT minimum)

| | |
|---|---|
| **Network** | TRON (TRC20) |
| **Address** | `TP8wkEfvLid4JUjcouhjYUpGywRXJxVSan` |

![TRX QR](images/USDT_TRX_QR.png)

> ⚠️ **Use TRC20 only.** Sending on any other network (ERC20, BEP20, etc.) will result in **permanent loss of funds**.  
> 💡 **Tip:** Copy the address above — or scan the QR code — and double-check both the **network** and the **full address** before confirming the transaction. TRC20 transfers are irreversible.

---

## 📬 Send Your Payment Confirmation

After payment, send the following to **either contact below**:

- Your **ChipID**
- Your **email address**
- **Proof of payment** (PayPal receipt screenshot, or **TXID** for crypto)

### Contacts

| Platform | Link |
|---|---|
| 📧 **Email** | [ebolz.magy@gmail.com](mailto:ebolz.magy@gmail.com) |
| 📘 **Facebook** | [facebook.com/EMCDeveloper](https://facebook.com/EMCDeveloper) |

> 💡 **Tip:** Email is usually the fastest way to reach us. Include all required info in a single message to speed up processing.

---

## ⚠️ Important Notes

### License is tied to the board
Each license key is bound to the **ChipID** of a specific board. It cannot be transferred to another board.

### ESP32-S3 — License must be re-entered after every flash
On **ESP32-S3**, the license key is **not persisted across firmware flashes**.  
➡️ You must re-enter your license key **after every firmware update or reflash**.

### STM32 — License persists after v0.1.3 clean flash
If you performed the **one-time clean flash to v0.1.3** (see [Installation → Part 2](Installation#part-2--stm32f4-installation)), your license is **preserved across future updates**.

### Save your license key
Store your license key somewhere safe — you will need it to reactivate PRO after reflashing (especially on ESP32).

---

## 🆓 When You Don't Need a License

If your project **does not require PRO features**, no license is needed. LITE is fully functional for:

- Basic FFB (spring, endstop, and other effects — filters disabled)
- Up to 3 axes (1 FFB + 2 regular)
- Up to 2 buttons
- Fixed pinout
- Motor current limited to 5 A

See [Home → LITE vs PRO](Home#-licensing--lite-vs-pro) for the full feature table.

---

## 💬 Need Help?

Questions about licensing, payments, or activation?
👉 [GitHub Discussions](https://github.com/ebolzMagy/EMCFFBV2/discussions)

---

**Thank you for supporting the EMCFFBV2 project!** 🚀