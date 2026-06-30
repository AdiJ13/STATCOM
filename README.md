# Grid-Connected Single-Phase STATCOM for Reactive Power Compensation

This repository contains the simulation model and technical report for a **2 kVA, 230 V single-phase STATCOM** designed in MATLAB/Simulink to provide dynamic reactive power compensation and ensure grid voltage stability.

---

## Project Overview

Integrating a Static Synchronous Compensator (STATCOM) allows localized compensation of reactive power demands from inductive or capacitive loads. This system relieves the main input grid from delivering reactive current, ensuring highly efficient power transmission at unity power factor (pf).

This project addresses the issue through:
* **Cascaded Control Architecture:** Implementing an outer PI control loop to regulate the DC-link voltage and an inner Proportional-Resonant (PR) control loop for zero steady-state error tracking of the sinusoidal current reference.
* **Extraction Logic:** Utilizing a Phase-Locked Loop (PLL) to accurately track grid synchronization and instantaneously calculate the load's reactive current demand.
* **Dynamic Performance:** Actively neutralizing load-side reactive components within 500 ms of extreme transient changes across resistive (R), inductive (RL), and capacitive (RC) profiles.

---

## Repository Contents

The repository is organized into the following main files:

*   **`Technical_Report.pdf`:** The detailed engineering document containing the mathematical derivations, control loop sizing, component values, and performance evaluation graphs.
*   **`STATCOM_Reactive_Power_Compensation.slx`:** The complete MATLAB/Simulink model featuring the power circuit grid interface, a variable load network, and the cascaded control block layout.

---

## How to Verify via Simulation

To run the model and verify unity power factor tracking, ensure you have MATLAB/Simulink installed with the Simscape Electrical toolbox.

### Verification Steps
1. Open and execute the Simulink model file (`STATCOM_Reactive_Power_Compensation.slx`).
2. Open the power scopes tracking the **Input Supply/Grid Source** (observing Active Power $P$ and Reactive Power $Q$).
3. Monitor the supply scopes to verify the following compensation characteristics:
    * **Zero Reactive Power ($Q = 0$):** Once the control loop stabilizes, the input supply drops to delivering zero reactive power. This demonstrates that the STATCOM is successfully supplying 100% of the local load's reactive power demand to ensure absolute **unity power factor operation**.
    * **Active Power Compensation:** The input supply will display a slight increase in active power ($P$). This minor extra active power is drawn from the grid strictly to cover the internal switching losses of the inverter and keep the STATCOM's internal DC-link capacitor charged.
