# MicroMate_Electrical_README.md

This document explains the **electrical architecture and wiring of the MicroMate** (microwave subsystem) and how it interfaces with the **MakiMate Body**:

* How the **battery pack** powers the Raspberry Pi Pico and peripheral 5 V bus
* How the **door alarm system** (contact plates, RC filter, MOSFET, LED, and piezo buzzer) is wired
* How the **cooling fan**, **timer camera**, and **relay module** connect to the Pico
* How the **MakiMate Body** subsystem (buck converter, speakers, Food ID stepper motor) is wired to communicate with MicroMate

All of this assumes:
* **Raspberry Pi Pico** (3.3 V GPIO logic, 5 V `VBUS` output) as the MicroMate controller
* **Raspberry Pi 5** in the MakiMate Body communicating via **Bluetooth**

---

## 1. Power Distribution (MicroMate)

The MicroMate operates independently on top of the microwave housing using a rechargeable battery supply.

### 1.1 Power Specifications
* **Power Source:** 5 V, 5 A rechargeable battery pack (25 W / 10 Ah capacity) mounted on top of the housing.
* **Logic Supply:** Feeds the **Raspberry Pi Pico** directly.
  * *Normal operating draw:* Up to **340 mW** max (measured ~333.8 mW peak during active switching) and **150 mA** max (~101.1 mA peak in transient testing).
* **Peripheral Power Bus:** The Pico’s **5 V `VBUS` pin** distributes 5 V power to the alarm modules, fan, and timer camera.

---

## 2. Door Alarm Subsystem Wiring

The door alarm monitors the microwave door state and triggers local visual/audio alerts when left open.

### 2.1 Door Contact Switch & Debounce Filter
* **Contact Switch:** Two conducting plates mounted on the microwave frame act as a mechanical contact switch. A bundle of copper is attached to the door to ensure reliable electrical contact.
  * **Door Closed:** Plates touch, shorting the circuit and cutting off trigger current to the alarm MOSFET.
  * **Door Open:** Plates separate, opening the circuit and supplying trigger current.
* **Low-Pass RC Filter (Debouncing & Noise Filtering):**
  * **Resistor:** `10 kΩ`
  * **Capacitor:** `1 µF`
  * Wired in an RC low-pass configuration between the contact switch and the Pico/MOSFET trigger input to debounce mechanical chatter and filter AC noise. *(Note: At $R = 10\text{ k}\Omega$ and $C = 1\text{ }\mu\text{F}$, the actual $f_c = \frac{1}{2\pi RC} \approx 15.9\text{ Hz}$, which filters out high-frequency noise—including 2.4 GHz microwave interference—rather than passing it).*

### 2.2 Alarm Output Stage (LED & Piezo Buzzer)
* **Switching Element:** Dual high-power **MOSFET**.
* **Trigger / Gate Wiring:**
  * Controlled by an **active-low 3.3 V GPIO** pin from the Pico.
  * A **`10 kΩ` current-limiting resistor** is wired in series to protect the Pico’s GPIO pin and limit current into the MOSFET trigger.
* **Load Wiring (5 V Bus):**
  * Power is supplied from the Pico’s **5 V `VBUS`** pin through the MOSFET to the **Piezo Buzzer module** and **Indicator LED**.
  * A **`120 Ω` current-limiting resistor** is wired in series with the LED.

---

## 3. Cooling Fan, Camera & Relay Wiring

### 3.1 Cooling Fan Circuit
* **Switching Element:** Second dual high-power **MOSFET**.
* **Load Power:** Driven by the Pico’s **5 V `VBUS`** pin through the MOSFET.
* **Gate / Trigger Wiring:**
  * Driven by a **3.3 V GPIO** pin held **HIGH** during operation.
  * **Gate Resistors:** Wired using a **`330 Ω` series resistor** into the MOSFET trigger pin and a **`10 kΩ` pull-down resistor** to ground.

### 3.2 Microwave Timer Camera
* **Power:** Connected directly to the Pico’s **5 V `VBUS`** pin and ground.
* **Noise Filtering:** A **`10 µF` bypass capacitor** is wired across the 5 V supply and ground near the camera to filter AC ripple/noise.
* **Signal:** Data/control lines route directly to the Raspberry Pi Pico.

### 3.3 Microwave Relay Control
* **Control:** Triggered directly by a **3.3 V GPIO** pin on the Pico (remains off until actively signaled).

---

## 4. Wireless Communication (MicroMate ↔ MakiMate Body)

* **Protocol:** **Bluetooth** (primary link between the MicroMate's Raspberry Pi Pico and the Body's Raspberry Pi 5).
* **Transmitted Signals:**
  * Door state (open/closed)
  * Time input (from the timer camera/interface)
  * Relay state
