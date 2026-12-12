# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** | | **Reg. No.:** | |
|---|---|---|---|
| **Date:** | | **Batch / Section:** | |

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
<img width="1130" height="720" alt="706878535-6226cb77-cded-4633-af72-35590e86ec09" src="https://github.com/user-attachments/assets/03d2cbb1-8135-4456-870c-118f2a459182" />


**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1090" height="724" alt="706878509-a4e451ac-5aef-4282-a17a-471cae04ef68" src="https://github.com/user-attachments/assets/eff4fc63-8675-4504-bb3c-afa64f6eab00" />


**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation
<img width="1097" height="721" alt="706878387-85581d2c-6fe4-4966-8874-eb351ef01804" src="https://github.com/user-attachments/assets/a6aec14f-ca6c-4a14-ac50-8074883dd9b1" />
<img width="1111" height="708" alt="706878419-c413ca53-6d1d-4b68-8980-1b274342daba" src="https://github.com/user-attachments/assets/f308d371-eba5-4555-bee9-f3c96ddd1920" />


**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation
<img width="1091" height="727" alt="706878444-f55e4864-a9e0-4d86-9f29-5206bd91a0c4" src="https://github.com/user-attachments/assets/e756615c-066c-4db4-9a5c-a9f8c08be694" />
<img width="1103" height="698" alt="706878473-f63fbeb0-2883-4295-81bc-df2633ee15ea" src="https://github.com/user-attachments/assets/16877f7d-3b1d-4721-a248-ca75296bcc50" />


**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |30 |10.10 |
| 2 |40 |10.12 |
| 3 |50 |10,14 |
| 4 |60 |10.16 |
| 5 |70 |10.18 |
| 6 |80 |10.20 |
| 7 |90 |10.22 |
| 8 |100 |10.24 |

### B. Load regulation (Vin = ________ V, constant; VNL = ________ V)

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |100 |9.80 |
| 2 |200 |9.85 |
| 3 |300 |9.89 |
| 4 |400 |9.92 |
| 5 |500 |9.95 |
| 6 |600 |9.98 |
| 7 |700 |10.00 |
| 8 |800 |10.03 |

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1600" height="1000" alt="726384876-10826bcd-d360-490f-ae46-92433b45558d" src="https://github.com/user-attachments/assets/c82df9de-1008-4494-8d58-26da99668969" />


**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)
<img width="1600" height="1000" alt="726384743-91c0ee8e-a7f0-4fb1-9e1f-fb27885bd60c" src="https://github.com/user-attachments/assets/af7b893c-c881-45fd-b7a7-86fa418a1e02" />



**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
