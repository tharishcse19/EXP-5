# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** | THARISH K | **Reg. No.:** | 26007137 |
|---|---|---|---|
| **Date:** | 05.12.2026 | **Batch / Section:** | 19EE305 |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation
<img width="780" height="290" alt="image" src="https://github.com/user-attachments/assets/22c6d67b-3e12-4543-9689-224253be1daa" />

**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation
<img width="786" height="302" alt="image" src="https://github.com/user-attachments/assets/1dc2b351-2ca8-4910-b9aa-7c846d5a3e9a" />

**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation
<img width="785" height="496" alt="image" src="https://github.com/user-attachments/assets/df2b6054-7640-42ea-ae04-568ab91ed182" />

**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation
<img width="786" height="511" alt="image" src="https://github.com/user-attachments/assets/070a0040-8ca3-440b-852e-df6ca5d46c6b" />

**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = _____100___ Ω, constant)

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 | 12.0 | 5.14 |
| 2 | 13.0 | 5.16 |
| 3 | 14.0 | 5.17 |
| 4 | 15.0 | 5.17 |
| 5 | 16.0 | 5.18 |
| 6 | 17.0 | 5.19 |

### B. Load regulation (Vin = __15______ V, constant; VNL = _____5.2___ V)

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 | 100Ω | 5.19 |
| 2 | 200Ω | 5.20 |
| 3 | 300Ω | 5.20 |
| 4 | 400Ω | 5.20 |
| 5 | 500Ω | 5.20 |
| 6 | 600Ω | 5.21 |

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)
<img width="787" height="332" alt="image" src="https://github.com/user-attachments/assets/735b3ff7-b687-4e0a-88e9-78db8df53402" />

**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)
<img width="783" height="323" alt="image" src="https://github.com/user-attachments/assets/b78b58f1-1ba3-4a24-abcb-1a003e7db95c" />

**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
