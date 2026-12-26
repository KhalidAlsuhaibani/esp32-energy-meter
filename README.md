# ESP32 Smart Energy Meter

A single-phase energy meter built with an ESP32 that measures voltage, current, real power, power factor and energy (kWh) of household appliances. Built as a power engineering project: requirements first, design calculations, testing against a reference, and error analysis at every stage.

**Author:** Khaled Alsuhaibani, Electrical Engineering student, King Saud University

**Status:** Stage 1 (current measurement) is designed and simulated in MATLAB. The parts have arrived, and hardware testing is next. See the [Stage 1 page](stage1/README.md).

---

## 1. Requirements

| ID | Requirement |
|----|-------------|
| R1 | Measure current up to 10 A (RMS) |
| R2 | Measure voltage up to 250 V (RMS) |
| R3 | Error under 5% compared with a reference meter |
| R4 | Calculate real power (W), apparent power (VA), power factor and energy (kWh) |
| R5 | Display readings (Serial Monitor first, then LCD and/or WiFi dashboard) |
| R6 | Total cost of about SAR 156.96 (the Amazon order total; kit parts cost nothing extra) |
| R7 | Safety: isolated sensors only; no direct connection of the microcontroller to mains |

## 2. Bill of materials

| Part | Why this part | Source | Store | Price (SAR) |
|------|---------------|--------|-------|-------------|
| ESP32 dev board | 3.3 V, 12-bit ADC, built-in WiFi | Already owned | n/a | n/a |
| SCT-013-000 clamp CT (100 A / 50 mA), bundled with ADS1115 board, audio cable and jumper wires | Current-output type, so the burden resistor is designed by me | Buy | Amazon.sa (ships from Amazon Germany) | 97.96 (import charges included) |
| ZMPT101B voltage sensor module | Isolated voltage sensing (stage 2) | Buy | Amazon.sa | 37.00 |
| 100 uF / 35 V electrolytic capacitor (pack of 2) | Bias stabilizer; second one is a spare | Buy | Amazon.sa | 22.00 (10 + 12 delivery) |
| ADS1115 16-bit ADC board (in the sensor bundle) | Optional upgrade experiment; pins need soldering | Included in bundle | n/a | n/a |
| 100 ohm resistor | Burden resistor (see section 4) | Arduino kit | n/a | n/a |
| 2 x 10 kohm resistors | Bias divider (1.65 V midpoint) | Arduino kit | n/a | n/a |
| 16x2 LCD | Local readout | Arduino kit | n/a | n/a |
| Breadboard and jumper wires | Prototyping | Arduino kit | n/a | n/a |
| AC clamp meter / multimeter | Reference for calibration and error measurement | Borrow / buy | | |
| **Total (checkout total)** | | | | **156.96** |

*Prices are the checkout prices; update them if the final amounts differ.*

## 3. System overview

- **Mains side:** the appliance plugs in through a splitter cord. The clamp CT goes around one conductor, and the ZMPT101B connects across live and neutral.
- **Low-voltage side:** both sensors give small, safe signals to two ADC1 pins on the ESP32: current on GPIO34, voltage on GPIO35.
- **Software:** the ESP32 samples both signals many times per cycle and computes RMS values, real power, power factor and kWh.

## 4. Design calculations

### Burden resistor (ESP32, 3.3 V)

Sensor: SCT-013-000, 100 A : 50 mA, so the turns ratio is 2000 : 1.
ADC bias: 3.3 V / 2 = 1.65 V, so the signal can swing +/-1.65 V around the bias.

**General rule:** R_burden <= 1.65 V / (peak secondary current at maximum current)

**First attempt (sized for the sensor's full 100 A rating):**
- Peak primary current at 100 A RMS: 100 x 1.414 = 141 A
- Peak secondary current: 141 A / 2000 = 70.7 mA
- R = 1.65 V / 70.7 mA = 23.3 ohm, nearest standard value 22 ohm
- Problem: my requirement is only 10 A, so most of the ADC range would be wasted.

**Final design (sized for my 10 A requirement, with margin):**
- Maximum current with margin: 15 A RMS, so peak primary current = 15 x 1.414 = 21.2 A
- Peak secondary current: 21.2 A / 2000 = 10.6 mA
- R <= 1.65 V / 10.6 mA = 155 ohm
- Chosen: **100 ohm** (standard value, available in my kit)

**Check with R = 100 ohm:**
- At 10 A RMS: secondary peak = 14.14 A / 2000 = 7.07 mA, signal peak = 0.707 V (about 877 ADC steps)
- Headroom before clipping: 1.65 V / 100 ohm = 16.5 mA secondary peak = 33 A peak = about 23 A RMS
- Resolution gain over 22 ohm: 100 / 22 = about 4.5 times larger signal for the same current

### Bias divider

V_bias = 3.3 V x R2 / (R1 + R2) = 3.3 V x 10 k / 20 k = **1.65 V**. The divider draws about 3.3 V / 20 kohm = 165 uA. The 100 uF capacitor holds the bias point steady.

### Resolution at low current (known limitation)

| Load current (RMS) | Signal peak with 22 ohm | Signal peak with 100 ohm | ADC steps with 100 ohm (0.806 mV/step) |
|--------------------|-------------------------|--------------------------|----------------------------------------|
| 10 A | 155 mV | 707 mV | about 877 |
| 0.1 A | 1.6 mV | 7.1 mV | about 9 |

Small loads (a phone charger, an LED lamp) will still be noisy. Accepted limitation, to be measured in the error analysis.

### ESP32 ADC notes
- Use only ADC1 pins (GPIO 32 to 39); ADC2 does not work while WiFi is on.
- The ESP32 ADC is not perfectly linear near the ends of its range. Keep the signal near the middle and calibrate against a reference meter.

## 5. Stage 1 schematic (current measurement)

Drawn in KiCad before the parts arrived.

![Stage 1 schematic](stage1_schematic.png)

- R1 and R2 (10 kohm each) form the 1.65 V bias divider; C1 (100 uF) stabilizes it.
- J1 is the clamp sensor (SCT-013); R3 (100 ohm) is the burden resistor across its two wires.
- The sensor signal goes to GPIO34.
- J2 stands in for the ESP32 pins: 1 = 3V3, 2 = GND, 3 = GPIO34.

Files: `stage1_current_sensor.kicad_pro`, `stage1_current_sensor.kicad_sch`, `stage1_current_sensor.pdf`.

## 6. Safety plan

- Clamp the CT around **one** conductor only (never around live and neutral together)
- Use a purpose-made splitter cord; never strip live wiring
- Voltage sensing only through the isolated ZMPT101B module
- Keep the burden resistor connected whenever the clamp is closed on a load
- Check wiring with a supervisor before connecting to mains

## 7. Stages

- [x] Pre-stage: requirements, parts chosen and ordered, stage 1 schematic drawn, GitHub set up
- [ ] Parts delivered and photographed
- [ ] Stage 1: current measurement (RMS) and calibration
- [ ] Stage 2: voltage measurement and calibration
- [ ] Stage 3: real power, apparent power, power factor, kWh
- [ ] Stage 4: LCD and/or WiFi dashboard
- [ ] Stage 5: testing on real loads (resistive, inductive, electronic) and error analysis
- [ ] Optional: ADS1115 experiment (solder headers, compare against the ESP32 internal ADC)
- [ ] Optional: compare noise with and without the bias capacitor

## 8. Results

*(To be filled in as the project progresses.)*

| Load | Expected | Measured | Error (%) | PF |
|------|----------|----------|-----------|----|
| | | | | |

## 9. Decision log

| Date | Problem / question | Decision and reason |
|------|--------------------|---------------------|
| 2026-12-13 | Board choice: Arduino Uno or ESP32? | ESP32: finer 12-bit ADC, built-in WiFi, already owned. Cost: 3.3 V logic and a non-linear ADC that needs calibration. |
| 2026-12-13 | Burden resistor: 22 ohm or 100 ohm? | 100 ohm. The 22 ohm value was sized for the sensor's 100 A rating, but the requirement is 10 A. 100 ohm gives about 4.5x more signal and still has headroom up to about 23 A RMS. |
| 2026-12-13 | Which sensor listing? | Bundle with ADS1115: lower total cost and faster delivery than a two-sensor listing with separate shipping. ADS1115 arrives unsoldered, so it is kept for an optional experiment. |
| 2026-12-13 | Use the ADS1115 as the main ADC? | No. It reads one channel at a time, so voltage and current would not be sampled at the same instant, which adds phase error to the power factor. Use the ESP32 ADC for both channels first. |
| 2026-12-13 | Which bias capacitor? | 100 uF / 35 V pack of 2 from Amazon.sa (local delivery, about SAR 22 in total). Rejected a 4.7 uF / 400 V listing (below the 10-100 uF range, oversized voltage rating) and a 100 uF / 16 V listing (SAR 41.40 delivery, arrives after the sensor). Plan: compare noise with and without the capacitor. |
| 2026-12-13 | Voltage sensor choice | ZMPT101B module, local stock with next-day delivery. Its op-amp is a 5 V design, so on the ESP32's 3.3 V the output would clip. Plan: power it from 5 V and use a resistor divider on its output. Divider values to be decided after checking the real module's output. |
| 2026-12-13 | Draw the schematic before the parts arrive | Drew the stage 1 circuit in KiCad to check the design on paper first. |
| 2026-12-13 | KiCad electrical rules check shows 2 errors ("input power pin not driven") | Accepted. The ESP32 is drawn as a plain connector, so KiCad cannot see a power source on the 3.3 V and GND nets. Not a design error. |
