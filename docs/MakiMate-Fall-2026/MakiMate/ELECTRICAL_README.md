# Electrical_README.md

This document explains the **electrical additions and wiring changes implemented by the Fall 2026 group** for the **MakiMate Body**:

* How the **buck converter** distributes **12 V**, **5 V**, and **3.3 V** rails to the new Body peripherals
* How the **12 V audio amplifier**, **potentiometer volume limit**, and **dual surround speaker system** are wired (replacing the previous single 15 W speaker)
* How the **Food ID Subsystem** (5 V stepper motor, motor driver, and camera module) connects to the Raspberry Pi 5
* How the MakiMate Body communicates wirelessly with the **MicroMate** subsystem via **Bluetooth**

All of this assumes:
* **Raspberry Pi 5** (3.3 V GPIO logic) as the central Body controller
* **Multi-rail Buck Converter** providing **12 V**, **5 V**, and **3.3 V** outputs

---

## 1. Power Distribution (Buck Converter)

As part of the **Fall 2026** redesign, a multi-rail buck converter was added to the MakiMate Body to power the upgraded audio and Food ID hardware independently of the legacy head motor bus.

### 1.1 Power Rails
* **12 V Rail:** Powers the **12 V audio amplifier**.
* **5 V Rail:** Powers the **stepper motor**, **motor driver**, and **Food ID camera module**.
* **3.3 V Rail:** Provides auxiliary 3.3 V logic reference/power alongside the Raspberry Pi 5 GPIO pins.

---

## 2. Dual Surround Speaker System & 12 V Amplifier Wiring

The **Fall 2026** group redesigned the audio subsystem to lower power consumption while delivering surround sound.

### 2.1 Summary of Fall 2026 Changes
* Replaced the previous single internal **15 W** speaker with **two lower-power internal speakers** (`Speaker 1` and `Speaker 2`) driven by a **12 V audio amplifier** with an onboard **potentiometer** for manual gain/volume control.

### 2.2 Amplifier & Speaker Wiring
* **Power (`Vin` / `GND`):** Connected to the **12 V** output rail and ground on the buck converter.
* **Control (`Sig`):** Connected to a **3.3 V GPIO** pin on the Raspberry Pi 5 (using a current-limiting resistor sized per the Raspberry Pi 5 specifications sheet).
* **Speaker Loop (`Out`):** Wired in series across both drivers:
  ```text
  Audio Amp (Out) → Speaker 1 (1+) → Speaker 1 (1-) → Speaker 2 (1-) → Speaker 2 (1+) → GND
  ```

### 2.3 Potentiometer Volume Limit (Hardware Protection)
> ⚠️ **Speaker Protection:** Do **not** turn the amplifier’s volume potentiometer past the **halfway (50%) point**.

* Because the amplifier runs off the **12 V rail** while driving lower-wattage internal speakers, turning the potentiometer above the halfway mark delivers excessive output voltage/power that can clip the signal, distort audio, or permanently damage the speaker coils.
* Set the potentiometer at or below **50% travel** during assembly and secure it before closing the body housing; use software volume scaling on the Raspberry Pi 5 for any further level adjustments.

---

## 3. Food ID Subsystem Wiring

Added by the **Fall 2026** group, the Food ID Subsystem detects food items ready for preparation by rotating a turntable plate beneath a camera module.

### 3.1 Stepper Motor & Motor Driver
* **Hardware:** **5 V stepper motor** driven by a **5–12 V motor driver**.
* **Power (`VCC` / `GND`):**
  * Motor driver `VCC` and stepper motor common pin (`Pin 5`) connect to the **5 V** buck converter rail.
  * Motor driver `GND` connects to common ground.
* **Control & Coil Wiring:**
  * Four **3.3 V GPIO** pins from the Raspberry Pi 5 connect to the motor driver `I/O` inputs (with current-limiting resistors sized per the RPi 5 datasheet).
  * The motor driver outputs connect directly to stepper motor coils **1, 2, 3, and 4**.

### 3.2 Food ID Camera Module
* **Power (`VCC` / `GND`):**
  * `Pin 1 (VCC)` connects to the **5 V** buck converter rail.
  * `Pin 4 (GND)` connects to common ground.
* **Signal (`Vsig`):**
  * `Pin 2 (Vsig)` routes directly to a **3.3 V GPIO** input pin on the Raspberry Pi 5.

---

## 4. Wireless Interface (MakiMate Body ↔ MicroMate)

To integrate the Body with the **Fall 2026** MicroMate microwave unit, wireless communication was established between the two controllers:

* **Protocol:** **Bluetooth** connects the Body's **Raspberry Pi 5** to the MicroMate's **Raspberry Pi Pico**.
* **Signals Exchanged:**
  * Microwave **door state** (open/closed)
  * **Time input** (from the MicroMate timer camera)
  * **Relay state**
