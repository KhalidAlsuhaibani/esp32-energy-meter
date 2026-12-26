# Stage 1: Measuring current

**Status: designed and simulated in MATLAB. Not yet tested on hardware.**

This is the first stage of my ESP32 smart energy meter. It measures the RMS current that a household appliance draws. In simulation, a 10 A load reads 9.996 A with a clean signal.

## How it works

Stage 1 measures the current in the wire that feeds the load. The ESP32 can only read voltages between 0 and 3.3 V, so the current has to be converted first.

1. **Wire:** the load current flows through the wire. In this example it is 10 A.
2. **Clamp:** the SCT-013 clamps around the wire and outputs a current 2000 times smaller, so 10 A becomes 5 mA.
3. **Burden resistor:** the 5 mA flows through 100 Ω and becomes a voltage of 0.5 V RMS.
4. **Bias:** this voltage is AC, so half of it is below 0 V. Two equal resistors lift the wave to 1.65 V, the middle of the ESP32's range.
5. **ESP32:** its analog-to-digital converter (ADC) turns the voltage into a number from 0 to 4095.
6. **Amps:** the code turns that number back into volts, removes the bias, finds the RMS value and multiplies by 20.

## Circuit

![Stage 1 schematic](images/stage1_schematic.png)

| Part | Value | Job |
|---|---|---|
| J1 | SCT-013-000 (100 A / 50 mA) | Senses the current without cutting the wire |
| R3 | 100 Ω | Burden: turns the clamp's current into a voltage |
| R1, R2 | 10 kΩ each | Divide 3.3 V in half to make the 1.65 V bias |
| C1 | 100 µF | Keeps the bias steady |
| J2 | ESP32, GPIO34 | Reads the signal |

- **V1** is the bias node, where R1 and R2 meet: 1.65 V DC.
- **V2** is the GPIO34 node: 1.65 V plus the AC signal across R3.

## Calculations

**From volts to amps**

```
Vrms = (Iload / 2000) × 100 Ω = Iload / 20
Iload = Vrms × 20
```

**Signal at 10 A**

```
Vrms  = 10 / 20 = 0.5 V
Vpeak = 0.5 × √2 = 0.707 V
V2 swings from 1.65 − 0.707 = 0.943 V to 1.65 + 0.707 = 2.357 V
```

**Maximum current**

```
Largest peak = 1.65 V
Largest Vrms = 1.65 / √2 = 1.167 V
Largest Iload = 1.167 × 20 = 23.3 A
```

23.3 A is the theoretical limit. The design limit is **15 A**: my 10 A requirement plus a 50% margin. At 15 A the signal stays between 0.59 and 2.71 V, away from 0 V and 3.3 V, where the ESP32's ADC is less accurate.

## Simulation results

I simulated the GPIO34 signal in MATLAB with a 60 Hz wave.

**10 A load:** the signal stays between 0.94 and 2.36 V, well inside the 0 to 3.3 V range.

![GPIO34 signal at 10 A](images/10A_load.png)

**23.3 A load:** the theoretical maximum. The signal just touches 0 V and 3.3 V.

![GPIO34 signal at 23.3 A](images/23A_load.png)

**100 A load (simulation only):** the signal would swing from −5.4 to 8.7 V, far outside the safe range. The clamp is rated for 100 A, but this circuit is not.

![GPIO34 signal at 100 A](images/100A_load.png)

### Accuracy at 10 A

| Signal | Reading |
|---|---|
| Clean | 9.9960 A |
| With noise | 10.0267 A |
| With noise and 12-bit ADC rounding | 10.0269 A |

- **Rounding hardly matters.** One ADC step is 3.3 V / 4095 = 0.806 mV, or about 0.016 A. Rounding changed the result by only 0.0002 A.
- **Noise matters more.** I added random noise of 0.05 V RMS. This is an example value I chose, not a measurement.

### Measuring over 1 cycle or 10 cycles

I ran the noise test five times with a 10 A load:

| Run | 1 cycle (A) | 10 cycles (A) |
|---|---|---|
| 1 | 10.0976 | 10.0806 |
| 2 | 9.8803 | 10.0328 |
| 3 | 10.0907 | 10.0717 |
| 4 | 10.0870 | 10.1084 |
| 5 | 10.0998 | 10.0573 |
| **Average** | **10.051** | **10.070** |
| **Spread (max − min)** | **0.220** | **0.076** |

Using 10 cycles made the readings about 2.9 times steadier. Both averages are slightly above 10 A because noise adds to the RMS value, and averaging over more cycles does not remove that.

## Design decisions

- **100 Ω burden instead of 50 Ω:** 50 Ω would double the range to about 46.7 A, but halve the signal, so each ADC step would be worth 0.032 A instead of 0.016 A. I chose the stronger signal because the design limit is only 15 A, so the extra range is not needed.
- **10-cycle window:** 10 cycles at 60 Hz take about 0.167 s. That is long enough to average out noise and short enough to catch a load switching on or off.
- **Removing the bias before RMS:** if the 1.65 V stays in, a 10 A load reads about 34.5 A, and no load at all reads 33 A.
- **GPIO34:** it belongs to ADC1, which still works when Wi-Fi is on. ADC2 pins can conflict with Wi-Fi.

## Limits so far

- All results are simulated. The clamp and ESP32 have not taken a real reading yet.
- The simulated ADC is ideal. The real one is not perfectly linear.
- Noise sets a minimum reading. With 0.05 V of noise, the meter would show about 1 A with nothing connected. I need to measure the real noise.
- The ×20 factor comes from the design values. Calibration against a reference meter comes later.

## Open problem

My Mac does not detect the ESP32 board (NodeMCU ESP-32S) over USB. I suspect the cable only carries power, so the next step is to try a data cable.

## Next steps

1. Connect the ESP32 with a data cable.
2. Read V1 with no clamp signal. It should be about 1650 mV.
3. Measure the noise with no load.
4. Measure a real load and calibrate against a reference meter.
5. Start Stage 2: measuring voltage with the ZMPT101B.

## Safety

- The clamp goes around **one** insulated conductor, not the whole cable. With both conductors inside, the two currents cancel and it reads zero.
- The burden resistor must be connected before the clamp goes on a live wire. Without it, the clamp's output voltage can become high.
