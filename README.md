## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | THIRUMURUGAN K M S | **Reg. No.:** | 212226040580 |
|---|---|---|---|
| **Date:** |09/09/26| **Batch / Section:** |26ODJ102|

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="1490" height="685" alt="kvl circuit diagram" src="https://github.com/user-attachments/assets/42b21d07-b618-409f-9320-70ebb35b42cd" />

**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1432" height="856" alt="kcl circuit diagram" src="https://github.com/user-attachments/assets/1ca2efc2-de97-4d60-9e80-81c4fe17e3e8" />

**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1242" height="671" alt="kvl output" src="https://github.com/user-attachments/assets/cb04ffd7-8015-494a-8917-150a0e429a0e" />

**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1414" height="839" alt="kcl output" src="https://github.com/user-attachments/assets/1cc8ba9b-ff0a-468e-bd21-4d422e67a158" />

**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S.No. | Supply Voltage (V) | V1 (V) | V2 (V) | V3 (V) | Total Voltage (V) |
|---|---:|---:|---:|---:|---:|
| 1 | 100 | 22.2 | 44.4 | 33.3 | 99.9 |
| 2 | 80 | 17.8 | 35.6 | 26.7 | 80.1 |
| 3 | 60 | 13.3 | 26.7 | 20.0 | 60.0 |


### B. KCL – Current measurements

| S.No. | Supply Voltage (V) | Incoming Current I1 (A) | Current I2 (A) | Current I3 (A) | Current I4 (A) | Total Outgoing Current (A) |
|---|---:|---:|---:|---:|---:|---:|
| 1 | 120 | 1.20 | 0.39 | 0.34 | 0.47 | 1.20 |
| 2 | 100 | 1.00 | 0.33 | 0.28 | 0.39 | 1.00 |
| 3 | 80 | 0.80 | 0.26 | 0.23 | 0.31 | 0.80 |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="900" height="1600" alt="kvl calculation" src="https://github.com/user-attachments/assets/2bd84ae2-bbd6-4e34-8f58-5e9a5a2e9c8c" />

**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="900" height="1600" alt="kcl calculation (1)" src="https://github.com/user-attachments/assets/d5054c0e-2375-4d2f-9ad0-6958c398edf1" />
<img width="900" height="1600" alt="kcl calculation (2)" src="https://github.com/user-attachments/assets/3ddabfb4-dadd-4579-aad1-2af429e13c02" />

**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
