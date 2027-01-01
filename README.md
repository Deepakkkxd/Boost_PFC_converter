# Two-Phase Interleaved Boost PFC Converter (200 V → 380 V, 500 W)

A 2-layer, 500 W two-phase Continuous Conduction Mode (CCM) interleaved boost Power Factor Correction (PFC) converter designed, simulated, and prepared for thermal analysis using **KiCad 10.0 (ngspice)** and **SimScale**.

## Specifications

| Parameter | Target |
| :--- | :--- |
| Input Voltage (Vin) | Regulated 200 V DC (rectified test bench; 90–250 V AC front-end) |
| Output Voltage (Vout) | 380 V DC (regulated) |
| Max Output Power / Current (Pout / Iout) | 500 W / ~1.32 A (R4 = 289 Ω full load) |
| PCB | 2-layer FR-4 |
| Switching Frequency (fsw) | 100 kHz per phase (200 kHz effective input ripple) |
| Phase Shift | 180° (5 µs sawtooth offset) |
| Target Efficiency (η) | ~96.5% – 97.5% at full load |
| Output Voltage Ripple (ΔVout) | < 3.8 V (< 1%) |
| Branch Current Mismatch | < 15 mA (< 1.5%) under ±10% inductor tolerance |
| Main Objective | Power factor correction with active current balancing |

## Overview & Operating Principle

A boost PFC converter steps up a rectified AC/DC input voltage (Vin) to a regulated high-voltage DC link (Vout = 380 V) while maintaining near-unity power factor and low harmonic distortion. Unlike a single-phase boost stage that concentrates the entire 500 W throughput through one inductor, MOSFET, and diode, a **two-phase interleaved** architecture splits the load across two parallel 250 W branches operating 180° out of phase.

The converter regulates output voltage in Continuous Conduction Mode (CCM) with a nominal steady-state duty cycle:

    D = 1 − (Vin / Vout) = 1 − (200 / 380) ≈ 0.474 (47.4%)

Each 100 kHz switching cycle alternates between two states per phase (offset by 180° between Phase A and Phase B):

1. **Charging Phase (MOSFET ON, Boost Diode OFF):** Power MOSFET (Q3 or Q4) pulls the switching node to ground through a 20 mΩ low-side shunt (R10 or R11). Inductor current ramps up linearly with VL = Vin, storing energy in the magnetic field while output capacitors (C5, C7) supply the load.
2. **Discharging Phase (MOSFET OFF, Boost Diode ON):** The inductor's collapsing magnetic field forward-biases ultrafast boost diode (D5 or D6), applying VL = Vin − Vout and delivering stored energy to the 380 V DC-link bank (C5, C7) and load resistor (R4).

To hold the output steady at 380 V despite input variations or ±10% inductor mismatch (LA = 450 µH, LB = 550 µH), a dual-loop analog control architecture pairs an outer PI voltage loop (with a 5 ms soft-start ramp) and an inner shunt-based current-balancing integrator that dynamically trims Phase B's duty cycle relative to Phase A.

## Why Interleaved CCM & Dual-Loop Control

* **180° Ripple Cancellation & Smaller EMI Filter:** Operating two phases 180° out of phase near D ≈ 0.5 causes the triangular inductor ripples to partially cancel at the common input node, doubling the effective ripple frequency to **200 kHz**. This shifts fundamental switching harmonics above the 150 kHz conducted-EMI threshold and shrinks front-end CL-C filter volume.
* **Active Current Balancing Without Hall Sensors:** Instead of bulky, expensive Hall-effect sensors, two low-cost **20 mΩ low-side shunt resistors (R10, R11)** sense phase currents with only ~20 mW average loss each. The balancing integrator eliminates single-phase current hogging and thermal runaway under real-world ±10% inductor tolerances.
* **Distributed Thermal Dissipation:** Splitting 500 W across two TO-247-3 MOSFETs (Q3, Q4) and two TO-220-2 ultrafast diodes (D5, D6) roughly halves conduction (I²R) loss per device compared to a single-phase boost stage, simplifying heatsink requirements.
* **Integrated Gate Drive (SG3525 + TC4427xOA):** The SG3525 (U2) enforces 180° phase-shifted dual PWM with programmable dead time, while the TC4427xOA (U1) supplies 1.5 A peak gate drive for crisp 100 kHz switching transitions.

## Component Selection & Design Calculations

### Boost Inductors (L1, L2) Selection
To operate in Continuous Conduction Mode (CCM) and deliberately test real-world ±10% manufacturing tolerances:
* **Values:** LA = 450 µH, LB = 550 µH (nominal ~500 µH)
* **Package:** Vertical toroid (Bourns 5700 series footprint, 31.8 × 15.9 mm)
* **Steady-State Current:** Iavg ≈ 1.3 A/phase, Ipk ≈ 2.5 A/phase

### Front-End CL-C EMI Filter (C1, FL2, C2, C3)
* **X2 Film Capacitor (C1):** 0.47 µF, ≥ 275 V AC RMS (differential-mode suppression)
* **Common-Mode Choke (FL2):** 10 mH *(Note: upgrade placeholder SMD 0603USB footprint to a mains-rated THT choke such as EPCOS B82722A before fabrication)*
* **Y-Capacitors (C2, C3):** 4.7 nF high-voltage ceramic disc / SMD

### DC-Link Output Capacitors (C5, C7)
* **Total Capacitance:** 220 µF × 2 = 440 µF (≥ 450 V DC rated) to split ripple current, reduce ESR self-heating, and hold output voltage ripple below 3.8 V (< 1%).

### Control Loop & Current-Sense Shunts (U2, R10, R11)
* **Outer PI Voltage Loop:** Kp = 4, Cfb = 10 nF (suppresses startup subharmonic chatter) with a 5 ms linear soft-start ramp (0 → 2.50 V reference).
* **Current-Sense Shunts (R10, R11):** 20 mΩ low-side resistors (≥ 0.5–1 W), generating ~50 mV peak steady-state sense signals (VS_A, VS_B) with negligible loss (~20 mW avg).

## Schematic Diagram

![Schematic Diagram]<img width="1157" height="586" alt="image" src="https://github.com/user-attachments/assets/998fd801-4b70-4191-88da-84351efe1dae" />


## Bill of Materials (BOM)

Total estimated component cost: **₹2,223.50** (using Bourns 5700 inductors at ~₹535/pc; drops to **~₹1,390** with locally wound generic toroids at ~₹120/pc). *Excludes bare PCB fabrication and heatsinks.*

| Designator | Component | Qty | Value | Rating / Package | Unit Cost (₹) | Total Cost (₹) | Function |
| :--- | :--- | :---: | :--- | :--- | :---: | :---: | :--- |
| U1 | TC4427xOA | 1 | Dual Gate Driver | 18 V, 1.5 A, SOIC-8 | ₹105.00 | ₹105.00 | High-speed MOSFET gate driver |
| U2 | SG3525 | 1 | PWM Controller | 8–35 V, SOIC-16W | ₹35.00 | ₹35.00 | 180° phase-shifted dual PWM |
| Q3, Q4 | N-Ch MOSFET (GDS) | 2 | Power MOSFET | 650 V, TO-247-3 | ₹285.00 | ₹570.00 | Main boost switches |
| D1–D4 | 1N5408 | 4 | Rectifier Diode | 1000 V, 3 A, DO-201AD | ₹4.00 | ₹16.00 | Input full-bridge rectifier |
| D5, D6 | Ultrafast Diode | 2 | Boost Diode | 600–650 V, TO-220-2 | ₹45.00 | ₹90.00 | High-frequency boost rectification |
| L1, L2 | Toroid Inductor | 2 | 450 µH / 550 µH* | Bourns 5700 Vertical | ₹535.00 | ₹1,070.00 | Energy storage & interleaving |
| FL2 | Common-Mode Choke | 1 | 10 mH | Mains THT* (curr. 0603USB) | ₹85.00 | ₹85.00 | Front-end EMI suppression |
| C1 | X2 Film Capacitor | 1 | 0.47 µF | ≥ 275 V AC, THT Box | ₹22.00 | ₹22.00 | Differential-mode EMI filter |
| C2 | Ceramic Disc Cap | 1 | 4.7 nF | Y-Class, THT | ₹5.00 | ₹5.00 | Common-mode EMI bypass |
| C3 | Ceramic MLCC | 1 | 4.7 nF | 0805 SMD | ₹3.00 | ₹3.00 | Common-mode EMI bypass |
| C4, C9 | Ceramic MLCC | 2 | 10 µF | 0805 SMD | ₹4.00 | ₹8.00 | Control IC decoupling |
| C5 | Electrolytic Cap | 1 | 220 µF | 450 V, Snap-In THT | ₹75.00 | ₹75.00 | Bulk DC-link filtering |
| C6, C8, C11 | Ceramic MLCC | 3 | 100 nF | 0805 SMD | ₹1.50 | ₹4.50 | High-frequency bypass |
| C7 | DC-Link Capacitor | 1 | 220 µF | 450 V, THT Box | ₹85.00 | ₹85.00 | Parallel DC-link filtering |
| C10 | Ceramic MLCC | 1 | 4.7 µF | 0805 SMD | ₹3.00 | ₹3.00 | Soft-start / bypass |
| R1 | Axial Resistor | 1 | 470 kΩ | 0.25–0.5 W, THT | ₹2.00 | ₹2.00 | X2 bleeder resistor |
| R2 | Chip Resistor | 1 | 100 Ω | 0805 SMD | ₹1.00 | ₹1.00 | Timing / control network |
| R3, R4 | Chip Resistor | 2 | 10 Ω | 0805 SMD | ₹1.00 | ₹2.00 | Gate drive damping |
| R5, R9, R10, R11 | Chip Resistor | 4 | 10 kΩ* | 0805 SMD | ₹1.00 | ₹4.00 | Bias / feedback (*R10/R11 = 20 mΩ shunts) |
| R6, R7 | Chip Resistor | 2 | 470 kΩ | 1206 HV SMD | ₹2.00 | ₹4.00 | High-voltage feedback divider |
| R8 | Chip Resistor | 1 | 6.8 kΩ | 0805 SMD | ₹1.00 | ₹1.00 | Lower feedback divider |
| F1 | Fuse & Holder | 1 | 8 A | 5×20 mm Ceramic, THT | ₹18.00 | ₹18.00 | Input overcurrent protection |
| J1 | Screw Terminal | 1 | 3-Pin | 5.00 mm Pitch, THT | ₹15.00 | ₹15.00 | AC Line / Neutral / Earth |
| **TOTAL** | — | **33** | — | — | — | **₹2,223.50** | Estimated total component cost |

## PCB Layout (2-Layer)

![PCB Layout](docs/pcb_layout.png)

* **Component Placement:** High-current power path (J1 → F1 → FL2 → D1–D4 → L1/L2 → Q3/Q4 → D5/D6 → C5/C7) kept short and isolated from the low-voltage control island (U1, U2, feedback passives).
* **Pre-Fabrication Checks:**
  * Replace the FL2 SMD 0603USB placeholder with a mains-rated THT common-mode choke (e.g., EPCOS B82722A).
  * Sync raw schematic labels for L1/L2 (550m → 450u/550u) and R10/R11 (10k → 20 mΩ shunts).

## Simulation Results

A 7-test validation matrix was executed in **KiCad 10.0 (ngspice)** using 30–40 ms transient and 10 Hz–100 kHz AC sweeps, confirming:

* **Output Voltage Regulation:** Settles smoothly at **~380.0 V** (±0.5%) with **< 3.8 V (< 1%)** ripple.
* **Active Current Balancing:** Shunt sense envelopes (VS_A, VS_B) converge to **~50 mV peak** (~2.5 A peak, ~1.3 A average per phase), holding mismatch below **15 mA (< 1.5%)** despite ±10% inductor mismatch.
* **Ripple Cancellation:** 180° phase-shifted inductor currents combine into a symmetric **200 kHz** net input current (I(V4)).
* **Soft-Start & Transients:** 5 ms soft-start ramp suppresses turn-on overshoot (< 385 V); 50% ↔ 100% load steps recover quickly with < 5% (< 19 V) deviation.
* **Full-Load Efficiency:** **~96.5% – 97.5%** at ~500 W output.

![Simulation Waveforms](docs/sim_waveforms.png)

## Thermal Simulation (SimScale CHT v2.0)

* **STEP Export:** `boost pfc.step` exported from KiCad with *Include tracks and vias* unchecked to avoid sliver-face meshing failures.
* **Setup:** **Fix interferences** applied in SimScale CAD Mode; external **Air** flow volume (X: 40–250 mm, Y: −160 to −10 mm, Z: −50 to 150 mm); **FR-4** orthotropic PCB (0.81 W/(m·K) in-plane, 0.29 W/(m·K) cross-plane); **Pressure inlet/outlet** (0 Pa, 25 °C) on all 6 outer faces; power loss sources distributed across Q3, Q4, D5, D6, L1, L2, and D1–D4.

## Authors

* **Deepak Kumar Ranjan** (1MV22EE010)
* **Monisha** (1MV24EE052)
* **Aditya Raj** (1MV24EE004)
* **Guide:** Dr. CH Venkata Ramesh, Associate Professor, Dept. of EEE, Sir MVIT, Bengaluru (VTU, Belagavi, 2026–2027)
