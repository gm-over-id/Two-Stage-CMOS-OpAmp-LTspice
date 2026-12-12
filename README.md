# ⚡ Two-Stage-Miller-CMOS-OpAmp-LTspice ⚡

> **LTspice-based design, simulation, and frequency-compensation optimization of a Two-Stage Miller CMOS Operational Amplifier ($C_c = 2\text{ pF}$, $C_L = 10\text{ pF}$, $R_z = 7.5\text{ k}\Omega$), covering DC operating point, AC gain and bandwidth, transient response, CMRR, PSRR, slew rate, 1% settling time, THD, and nulling-resistor stability optimization.**

![Simulator](https://img.shields.io/badge/Simulator-LTspice%2026.1.1-blue?style=flat-square)
![MOSFET](https://img.shields.io/badge/MOSFET-Level--1-orange?style=flat-square)
![Circuit](https://img.shields.io/badge/Circuit-Two--Stage%20CMOS%20Op--Amp-brightgreen?style=flat-square)
![Project](https://img.shields.io/badge/Project-Simulation%20Completed-success?style=flat-square)

---

## 📌 Table of Contents

1. [Project Overview](#1-project-overview)
2. [Circuit Architecture](#2-circuit-architecture)
3. [Design Specifications and Device Parameters](#3-design-specifications-and-device-parameters)
4. [Simulation Methodology](#4-simulation-methodology)
5. [Theoretical and Mathematical Background](#5-theoretical-and-mathematical-background)
6. [DC Operating-Point Results](#6-dc-operating-point-results)
7. [Analytical MOSFET Saturation Verification](#7-analytical-mosfet-saturation-verification)
8. [Small-Signal Calculation](#8-small-signal-calculation)
9. [AC Analysis Results](#9-ac-analysis-results)
10. [Transient Analysis and Linearity (THD)](#10-transient-analysis-and-linearity-thd)
11. [Common-Mode Rejection Ratio](#11-common-mode-rejection-ratio)
12. [Positive Supply Disturbance Response](#12-positive-supply-disturbance-response)
13. [Negative-Supply / Lower-Return Disturbance Response](#13-negative-supply--lower-return-disturbance-response)
14. [Slew-Rate Analysis](#14-slew-rate-analysis)
15. [Settling-Time Analysis (Before vs. After Rz)](#15-settling-time-analysis-before-vs-after-r_z)
16. [Miller Compensation & Nulling-Resistor Optimization (Rz = 7.5 kΩ)](#16-miller-compensation--nulling-resistor-optimization-r_z--75text-komega)
17. [Consolidated Performance Summary](#17-consolidated-performance-summary)
18. [Repository Contents](#18-repository-contents)
19. [Limitations and Future Scope](#19-limitations-and-future-scope)
20. [Project Documentation & Downloads](#20-project-documentation--downloads)
21. [Conclusion](#21-conclusion)

---

## 1. Project Overview

This repository presents the design, analytical modeling, simulation characterization, and stability optimization of a **Two-Stage Miller-Compensated CMOS Operational Amplifier (Two-Stage CMOS Op-Amp)** using **LTspice**.

While a single-stage OTA provides simple single-pole behavior, its open-loop DC gain is typically limited to moderate values. Cascading a differential-to-single-ended first stage with a common-source second gain stage achieves high open-loop DC gain ($> 85\text{ dB}$) and wide output swing, while **Miller compensation ($C_c = 2\text{ pF}$)** with a **series nulling resistor ($R_z = 7.5\text{ k}\Omega$)** cancels the non-dominant pole and eliminates right-half-plane (RHP) zero phase degradation.

The design is implemented using **Level-1 NMOS and PMOS models** and simulated with **LTspice 26.1.1** at $T = 27^\circ\text{C}$.

### 🔬 Main Areas of Investigation

- Differential NMOS input stage with PMOS current-mirror active load
- Common-source PMOS second gain stage with NMOS current-sink load and bias mirror
- DC operating-point analysis and static power consumption
- Analytical saturation margin verification across all eight MOSFETs
- Small-signal transconductance, output resistance, and stage/total voltage gain
- Open-loop AC response, $-3\text{ dB}$ bandwidth, unity-gain bandwidth (UGB), and phase margin
- Nulling-resistor ($R_z = 7.5\text{ k}\Omega$) pole-zero cancellation and stability optimization
- Transient step response, rising/falling slew rates, and 1% settling time (before vs. after $R_z$)
- Sinusoidal linearity and Total Harmonic Distortion (THD) via `.four` analysis
- Common-Mode Rejection Ratio (CMRR), $\text{PSRR}^+$, and $\text{PSRR}^-$

---

## 2. Circuit Architecture

The Two-Stage Miller CMOS Op-Amp consists of eight MOSFETs, a Miller compensation capacitor ($C_1 = C_c = 2\text{ pF}$), a load capacitor ($C_2 = C_L = 10\text{ pF}$), and a nulling resistor ($R_z = 7.5\text{ k}\Omega$ in the optimized stage):

| Transistor | Type | Function |
| :--- | :---: | :--- |
| **M1** | NMOS | Differential input transistor (inverting side) |
| **M2** | NMOS | Differential input transistor (non-inverting side) |
| **M3** | PMOS | First-stage active load (diode-connected reference) |
| **M4** | PMOS | First-stage active load (current mirror to second-stage gate) |
| **M5** | PMOS | Second-stage common-source gain transistor |
| **M6** | NMOS | First-stage tail-current transistor |
| **M7** | NMOS | Second-stage current-sink load transistor |
| **M8** | NMOS | Diode-connected bias reference transistor ($I_1 = 40\ \mu\text{A}$) |

### 🖼️ Circuit Schematic

| Initial Two-Stage Op-Amp Schematic | Optimized AC Schematic ($R_z = 7.5\text{ k}\Omega$) |
| :---: | :---: |
| ![Initial Schematic](01_Schematic/01_Initial_Schematic_Level1.png) | ![Optimized AC Schematic](05_Optimization/25_Opt_AC_Schematic_Level1.png) |

---

## 3. Design Specifications and Device Parameters

### 3.1 Supply, Compensation, and Load Conditions

| Parameter | Value |
| :--- | :---: |
| Supply voltage ($V_{DD}$) | $1.8\text{ V}$ |
| Input common-mode voltage ($V_{CM}$) | $0.9\text{ V}$ |
| Reference bias current ($I_1$) | $40\ \mu\text{A}$ |
| Miller compensation capacitor ($C_c / C_1$) | $2\text{ pF}$ |
| Load capacitor ($C_L / C_2$) | $10\text{ pF}$ |
| Nulling resistor ($R_z$, Optimized) | $7.5\text{ k}\Omega$ |
| Temperature | $27^\circ\text{C}$ |
| Simulator | LTspice 26.1.1 |

### 3.2 Transistor Dimensions

| MOSFET | Width ($W$) | Length ($L$) | Aspect Ratio ($W/L$) |
| :---: | :---: | :---: | :---: |
| **M1, M2** | $10\ \mu\text{m}$ | $1\ \mu\text{m}$ | $10$ |
| **M3, M4** | $10\ \mu\text{m}$ | $1\ \mu\text{m}$ | $10$ |
| **M5** | $40\ \mu\text{m}$ | $1\ \mu\text{m}$ | $40$ |
| **M6** | $10\ \mu\text{m}$ | $1\ \mu\text{m}$ | $10$ |
| **M7** | $20\ \mu\text{m}$ | $1\ \mu\text{m}$ | $20$ |
| **M8** | $10\ \mu\text{m}$ | $1\ \mu\text{m}$ | $10$ |

### 3.3 MOSFET Model Parameters

**NMOS Model**
```spice
.model NM NMOS (LEVEL=1 VTO=0.45 KP=200u LAMBDA=0.04 GAMMA=0.4 PHI=0.7)
```

**PMOS Model**
```spice
.model PM PMOS (LEVEL=1 VTO=-0.45 KP=100u LAMBDA=0.05 GAMMA=0.4 PHI=0.7)
```

> *Note: These are simplified Level-1 MOSFET models used for circuit-level simulation. They are not foundry-specific semiconductor process models.*

---

## 4. Simulation Methodology

The Two-Stage Miller CMOS Op-Amp was evaluated across five organized stages:

| Analysis Stage | Purpose |
| :--- | :--- |
| **01_Schematic** | Build and verify the two-stage topology and bias network |
| **02_DC_Analysis** | Determine steady-state node voltages, branch currents, and static power |
| **03_AC_Analysis** | Evaluate open-loop gain, $-3\text{ dB}$ bandwidth, UGB, phase margin, CMRR, and PSRR |
| **04_Transient** | Measure step response, rising/falling slew rates, 1% settling time, and 100 kHz THD |
| **05_Optimization** | Insert series nulling resistor $R_z = 7.5\text{ k}\Omega$ and verify AC/transient stability |

### 💻 Important Simulation Commands

```spice
- DC Operating Point
.op

- AC Analysis (Open-Loop, CMRR, PSRR, Optimization)
.ac dec 100 1 1G

- Transient Step Response & Settling Time (Before & After Rz)
.tran 12u

- Sinusoidal Linearity & Fourier THD Analysis
.tran 50u
.four 100k V(vout)
```

---

## 5. Theoretical and Mathematical Background

### 5.1 MOSFET Operating Regions

For an NMOS transistor, the overdrive voltage is:

$$V_{OV} = V_{GS} - V_{TH}$$

- **Cutoff:** $V_{GS} \leq V_{TH}$
- **Triode:** $V_{DS} < V_{OV}$
- **Saturation:** $V_{DS} \geq V_{OV}$

For a PMOS transistor, using positive magnitude conventions:

$$V_{OV,p} = V_{SG} - |V_{TH,p}|, \qquad V_{SD} \geq V_{OV,p} \text{ (Saturation)}$$

### 5.2 MOSFET Drain Current

For the Level-1 saturation model with channel-length modulation:

$$I_D = \frac{1}{2} K_P \frac{W}{L} V_{OV}^2 (1 + \lambda V_{DS})$$

### 5.3 Small-Signal Transconductance and Output Resistance

$$g_m = \frac{\partial I_D}{\partial V_{GS}} \approx \frac{2 I_D}{V_{OV}}, \qquad r_o \approx \frac{1 + \lambda V_{DS}}{\lambda I_D}$$

### 5.4 Two-Stage Voltage Gain and Poles/Zeros

$$A_{v0} = g_{m1}(r_{o2} \parallel r_{o4}) \cdot g_{m5}(r_{o5} \parallel r_{o7})$$

$$f_{p1} \approx \frac{1}{2\pi R_{out1} C_c (1 + A_{v2})}, \qquad \text{UGB}_{\text{ideal}} \approx \frac{g_{m1}}{2\pi C_c}$$

$$f_{p2} \approx \frac{g_{m5}}{2\pi C_L}, \qquad f_{z,\text{RHP}} = +\frac{g_{m5}}{2\pi C_c}$$

### 5.5 Nulling Resistor Pole-Zero Cancellation

$$R_{z,\text{opt}} = \frac{1}{g_{m5}}\left(1 + \frac{C_L}{C_c}\right)$$

### 5.6 CMRR, PSRR, Slew Rate, Settling Time, and THD

$$\text{CMRR}(\text{dB}) = A_d(\text{dB}) - A_{cm}(\text{dB}), \qquad \text{PSRR}(\text{dB}) = A_d(\text{dB}) - 20\log_{10}|T_S|$$

$$\text{SR}_{\text{theo}}^+ \approx \frac{I_{SS}}{C_c}, \qquad \text{SR}_{\text{theo}}^- \approx \frac{I_{D7}}{C_L + C_c}, \qquad \text{THD} = \frac{\sqrt{\sum_{k=2}^{\infty} V_k^2}}{V_1} \times 100\%$$

---

## 6. DC Operating-Point Results

### 6.1 Node Voltages

| Node | Voltage |
| :--- | :---: |
| `V(n001)` ($V_{DD}$) | $1.800000\text{ V}$ |
| `V(n002)` ($V_{D3}$) | $1.154440\text{ V}$ |
| `V(n003)` ($V_{G5}$) | $1.154440\text{ V}$ |
| `V(n004)`, `V(n005)` | $0.900000\text{ V}$ |
| `V(n006)` (Tail) | $0.311817\text{ V}$ |
| `V(vbn)` (Bias) | $0.647459\text{ V}$ |
| `V(vout)` (Output) | $0.775908\text{ V}$ |

### 6.2 Drain Currents

| Transistor | Drain Current |
| :---: | :---: |
| **M1, M2** | $+19.7383\ \mu\text{A}$ each |
| **M3, M4** | $-19.7383\ \mu\text{A}$ each |
| **M5** | $-80.4007\ \mu\text{A}$ |
| **M6** | $+39.4765\ \mu\text{A}$ |
| **M7** | $+80.4007\ \mu\text{A}$ |
| **M8** | $+40.0000\ \mu\text{A}$ |

### 6.3 Gate and Bulk Currents

Gate currents are zero at the displayed precision, and bulk leakage currents remain around $\sim 1\text{ pA}$ or less:

| Transistor | Bulk Current |
| :---: | :---: |
| **M1, M2** | $-8.52627 \times 10^{-13}\text{ A}$ each |
| **M3, M4** | $+6.55556 \times 10^{-13}\text{ A}$ each |
| **M5** | $+1.03409 \times 10^{-12}\text{ A}$ |
| **M6** | $-3.21816 \times 10^{-13}\text{ A}$ |
| **M7** | $-7.85908 \times 10^{-13}\text{ A}$ |
| **M8** | $-6.57459 \times 10^{-13}\text{ A}$ |

### 6.4 Tail Current & DC Power Consumption

$$I_{SS} = I_{D6} = 39.4765\ \mu\text{A}, \qquad I_{DD} = 40.0000 + 39.4765 + 80.4007 = 159.8772\ \mu\text{A}$$

$$P_{DC} = V_{DD} \times |I_{DD}| = 1.8\text{ V} \times 159.877\ \mu\text{A} \implies P_{DC} = 287.78\ \mu\text{W}$$

### 🖼️ DC Operating-Point Screenshots

| DC Operating-Point Schematic | DC Operating-Point Report |
| :---: | :---: |
| ![DC Schematic](02_DC_Analysis/02_DC_Schematic_Level1.png) | ![DC OP PDF](02_DC_Analysis/03_DC_Operating_Point_Level1.pdf) |

---

## 7. Analytical MOSFET Saturation Verification

Using the recorded DC operating-point node voltages:

- **For M1 and M2 (NMOS Input Pair):**

$$V_{GS1,2} = 0.900000 - 0.311817 = 0.588183\text{ V}, \qquad V_{OV1,2} = 0.588183 - 0.45 = 0.138183\text{ V}$$

$$V_{DS1,2} = 1.154440 - 0.311817 = 0.842623\text{ V} \implies V_{DS1,2} > V_{OV1,2} \quad (\text{Saturation, margin } +0.7044\text{ V})$$

- **For M3 and M4 (PMOS Active Load):**

$$V_{SG3,4} = 1.800000 - 1.154440 = 0.645560\text{ V}, \qquad V_{OV3,4} = 0.645560 - 0.45 = 0.195560\text{ V}$$

$$V_{SD3,4} = 0.645560\text{ V} \implies V_{SD3,4} > V_{OV3,4} \quad (\text{Saturation, margin } +0.4500\text{ V})$$

- **For M5 (PMOS Second Stage):**

$$V_{SG5} = 0.645560\text{ V}, \qquad V_{OV5} = 0.195560\text{ V}, \qquad V_{SD5} = 1.800000 - 0.775908 = 1.024092\text{ V} \quad (\text{Saturation})$$

- **For M6, M7, and M8 (NMOS Current Mirror & Bias):**
  All share $V_{GS} = V_{BN} = 0.647459\text{ V}$ and $V_{OV} = 0.197459\text{ V}$, with $V_{DS6} = 0.311817\text{ V}$, $V_{DS7} = 0.775908\text{ V}$, and $V_{DS8} = 0.647459\text{ V}$—all in saturation.

---

## 8. Small-Signal Calculation

Using exact operating-point transconductances ($g_m = 2 I_D / V_{OV}$) and refined output resistances ($r_o = (1 + \lambda V_{DS})/(\lambda I_D)$):

$$g_{m1,2} = 285.684\ \mu\text{S}, \qquad g_{m3,4} = 201.864\ \mu\text{S}, \qquad g_{m5} = 822.261\ \mu\text{S}$$

$$R_{out1,\text{ref}} = r_{o2,\text{ref}} \parallel r_{o4,\text{ref}} = 1.30926\text{ M}\Omega \parallel 1.04596\text{ M}\Omega = 581.44\text{ k}\Omega$$

$$R_{out2,\text{ref}} = r_{o5,\text{ref}} \parallel r_{o7,\text{ref}} = 261.49\text{ k}\Omega \parallel 320.59\text{ k}\Omega = 144.02\text{ k}\Omega$$

$$A_{v1,\text{ref}} = 166.11\text{ V/V} \quad (44.41\text{ dB}), \qquad A_{v2,\text{ref}} = 118.42\text{ V/V} \quad (41.47\text{ dB})$$

$$A_{v,\text{ref}} = A_{v1,\text{ref}} \times A_{v2,\text{ref}} = 19{,}670.7\text{ V/V} \implies A_{v,\text{ref}} = 85.876\text{ dB}$$

---

## 9. AC Analysis Results

### 9.1 Differential Input Configuration

Complementary AC excitations $0.5\text{ V}\angle 0^\circ$ and $0.5\text{ V}\angle 180^\circ$ produce a $1\text{ V}$ differential input across `.ac dec 100 1 1G`.

### 9.2 Low-Frequency Gain

Measured at $1\text{ Hz}$:

$$A_v = 85.856219\text{ dB} \implies A_v = 10^{85.856219/20} \implies A_v \approx 19{,}625\text{ V/V}$$

### 9.3 $-3\text{ dB}$ Bandwidth and Unoptimized UGB / Phase Margin

- **Near $-3\text{ dB}$ Cursor (`07_AC_3dB_Bandwidth_Cursor_Level1.png`):** Frequency = $1.1061031\text{ kHz}$, Magnitude = $82.937149\text{ dB}$, Phase = $-44.395742^\circ$, Group Delay = $71.943404\ \mu\text{s}$ (analytical dominant pole $f_{p1,\text{calc}} \approx 1.146\text{ kHz}$).
- **Unoptimized UGB Cursor (`08_AC_UGB_Phase_Margin_Cursor_Level1.png`):** Frequency = $15.222352\text{ MHz}$, Magnitude = $-117.64505\text{ mdB}$, Phase = $-151.81957^\circ$, Group Delay = $7.4918692\text{ ns}$.

$$\text{PM}_{\text{unopt}} = 180^\circ + (-151.81957^\circ) \implies \text{PM}_{\text{unopt}} = 28.18043^\circ$$

### 🖼️ AC Analysis Screenshots

| AC Schematic | Open-Loop Bode Plot | 1 Hz DC Gain Cursor |
| :---: | :---: | :---: |
| ![AC Schematic](03_AC_Analysis/04_AC_Schematic_Level1.png) | ![AC Bode Plot](03_AC_Analysis/05_AC_Bode_Plot_Level1.png) | ![AC 1 Hz Gain](03_AC_Analysis/06_AC_DC_Gain_Cursor_Level1.png) |

| $-3\text{ dB}$ Bandwidth Cursor | Unoptimized UGB & PM Cursor |
| :---: | :---: |
| ![AC 3dB BW](03_AC_Analysis/07_AC_3dB_Bandwidth_Cursor_Level1.png) | ![AC UGB PM](03_AC_Analysis/08_AC_UGB_Phase_Margin_Cursor_Level1.png) |

---

## 10. Transient Analysis and Linearity (THD)

In the unity-gain buffer testbench with a $100\text{ kHz}$, $0.8\text{ V}_{pp}$ sinusoidal input (`SINE(0.9 0.4 100k)`, `.tran 50u`, `.four 100k V(vout)`):

| Harmonic / Metric | Value |
| :--- | :---: |
| **DC Component** | $0.899909\text{ V}$ |
| **Fundamental ($100\text{ kHz}$)** | $0.4001\text{ V}$ ($90.28^\circ$) |
| **2nd Harmonic ($200\text{ kHz}$)** | $2.756 \times 10^{-4}\text{ V}$ ($73.99^\circ$) |
| **3rd Harmonic ($300\text{ kHz}$)** | $2.710 \times 10^{-4}\text{ V}$ ($-1.60^\circ$) |
| **Partial Harmonic Distortion (2–9)** | $0.115772\%$ |
| **Total Harmonic Distortion (THD)** | $0.116013\%$ |

### 🖼️ Sine & THD Screenshots

| Sine Linearity Schematic | Sine Output Waveform | THD & Fourier Report |
| :---: | :---: | :---: |
| ![Sine Schematic](04_Transient/23_Tran_Sine_Schematic_Level1.png) | ![Sine Response](04_Transient/24_Tran_Sine_Response_Level1.png) | ![THD Report](04_Transient/Two-Stage%20CMOS%20Op-Amp%20%E2%80%93%20THD%20%26%20Fourier%20Analysis.pdf) |

---

## 11. Common-Mode Rejection Ratio

With $1\angle 0^\circ\text{ V}$ AC applied in phase to both inputs:

- **Measured common-mode gain at $1\text{ Hz}$:** $A_{cm} = -6.880692\text{ dB}$
- **Differential gain ($1\text{ Hz}$):** $A_d = 85.856219\text{ dB}$

$$\text{CMRR} = A_d - A_{cm} = 85.856219 - (-6.880692) \implies \text{CMRR} = 92.736911\text{ dB}$$

### 🖼️ CMRR Screenshots

| CMRR Schematic | Common-Mode Bode Plot | CMRR 1 Hz Cursor |
| :---: | :---: | :---: |
| ![CMRR Schematic](03_AC_Analysis/09_CMRR_Schematic_Level1.png) | ![CMRR Plot](03_AC_Analysis/10_CMRR_Acm_Plot_Level1.png) | ![CMRR Cursor](03_AC_Analysis/11_CMRR_DC_Acm_Cursor_Level1.png) |

---

## 12. Positive Supply Disturbance Response

Injecting $1\text{ V}$ AC on $V_{DD}$ at $1\text{ Hz}$:

- **Output-referred supply transfer at $1\text{ Hz}$:** $-5.161557\text{ dB}$ ($5.161557\text{ dB}$ output-referred rejection)
- **Gain-referenced $\text{PSRR}^+$:**

$$\text{PSRR}^+ = 85.856219 - (-5.161557) \implies \text{PSRR}^+ = 91.017776\text{ dB}$$

### 🖼️ $\text{PSRR}^+$ Screenshots

| $\text{PSRR}^+$ Schematic | $\text{PSRR}^+$ Bode Plot | $\text{PSRR}^+$ 1 Hz Cursor |
| :---: | :---: | :---: |
| ![PSRR+ Schematic](03_AC_Analysis/12_PSRR_Pos_Schematic_Level1.png) | ![PSRR+ Plot](03_AC_Analysis/13_PSRR_Pos_Plot_Level1.png) | ![PSRR+ Cursor](03_AC_Analysis/14_PSRR_Pos_DC_Cursor_Level1.png) |

---

## 13. Negative-Supply / Lower-Return Disturbance Response

Injecting $1\text{ V}$ AC at the lower return node at $1\text{ Hz}$:

- **Output-referred disturbance transfer at $1\text{ Hz}$:** $-46.303717\text{ dB}$ ($46.303717\text{ dB}$ output-referred rejection)
- **Gain-referenced $\text{PSRR}^-$:**

$$\text{PSRR}^- = 85.856219 - (-46.303717) \implies \text{PSRR}^- = 132.159936\text{ dB}$$

### 🖼️ $\text{PSRR}^-$ Screenshots

| $\text{PSRR}^-$ Schematic | $\text{PSRR}^-$ Bode Plot | $\text{PSRR}^-$ 1 Hz Cursor |
| :---: | :---: | :---: |
| ![PSRR- Schematic](03_AC_Analysis/15_PSRR_Neg_Schematic_Level1.png) | ![PSRR- Plot](03_AC_Analysis/16_PSRR_Neg_Plot_Level1.png) | ![PSRR- Cursor](03_AC_Analysis/17_PSRR_Neg_DC_Cursor_Level1.png) |

---

## 14. Slew-Rate Analysis

For a $0.4\text{ V}$ step (`PULSE(0.7 1.1 1u 1n 1n 5u 10u)`) in unity-gain follower configuration:

### 14.1 Rising Slew Rate

$$\text{SR}_{\text{rise}} = \frac{\Delta V_{\text{out}}}{\Delta t} = \frac{359.45476\text{ mV}}{22.633297\text{ ns}} \implies \text{SR}_{\text{rise}} = 15.8817\text{ V/}\mu\text{s}$$

### 14.2 Falling Slew Rate

$$\text{SR}_{\text{fall}} = \frac{\Delta V_{\text{out}}}{\Delta t} = \frac{-317.2462\text{ mV}}{54.05876\text{ ns}} \implies \text{SR}_{\text{fall}} = -5.8685\text{ V/}\mu\text{s}$$

### 14.3 Theoretical Current-Limited Estimates

$$\text{SR}_{\text{theo}}^+ = \frac{I_{SS}}{C_c} = \frac{39.4765\ \mu\text{A}}{2\text{ pF}} \approx 19.74\text{ V/}\mu\text{s}, \qquad \text{SR}_{\text{theo}}^- \approx \frac{I_{D7}}{C_L + C_c} = \frac{80.4007\ \mu\text{A}}{12\text{ pF}} \approx 6.70\text{ V/}\mu\text{s}$$

### 🖼️ Slew-Rate Screenshots

| Transient Schematic | Unoptimized Step Response | Rising Slew-Rate Cursor | Falling Slew-Rate Cursor |
| :---: | :---: | :---: | :---: |
| ![Tran Schematic](04_Transient/18_Tran_Schematic_Level1.png) | ![Step Response](04_Transient/19_Tran_Step_Response_Level1.png) | ![SR Pos](04_Transient/20_Tran_SR_Pos_Cursor_Level1.png) | ![SR Neg](04_Transient/21_Tran_SR_Neg_Cursor_Level1.png) |

---

## 15. Settling-Time Analysis (Before vs. After $R_z$)

For the $0.4\text{ V}$ rising step ($0.70\text{ V} \rightarrow 1.10\text{ V}$), the 1% error band starts at $1.096\text{ V}$:

| Condition | Cursor 1 | Cursor 2 | 1% Settling Time (t<sub>s,1%</sub>) |
| :--- | :---: | :---: | :---: |
| **Before Optimization ($R_z = 0$)** | $1.0000\ \mu\text{s}$, $699.92\text{ mV}$ | $1.1301088\ \mu\text{s}$, $1.0962052\text{ V}$ | $130.1088\text{ ns}$ (with ringing) |
| **After Optimization ($R_z = 7.5\text{ k}\Omega$)** | $1.0001623\ \mu\text{s}$, $701.77323\text{ mV}$ | $1.056601\ \mu\text{s}$, $1.0960316\text{ V}$ | $56.4387\text{ ns}$ ($0\%$ overshoot) |

### 🖼️ Settling-Time Screenshots

| Unoptimized 1% Settling Cursor | Optimized Transient Schematic | Optimized Step Response | Optimized 1% Settling Cursor |
| :---: | :---: | :---: | :---: |
| ![Unopt Settling](04_Transient/22_Tran_Settling_Time_Cursor_Level1.png) | ![Opt Tran Schematic](05_Optimization/29_Opt_Tran_Schematic_Level1.png) | ![Opt Step](05_Optimization/30_Opt_Tran_Step_Response_Level1.png) | ![Opt Settling](05_Optimization/31_Opt_Tran_Settling_Time_Cursor_Level1.png) |

---

## 16. Miller Compensation & Nulling-Resistor Optimization ($R_z = 7.5\text{ k}\Omega$)

Adding a series nulling resistor $R_z = 7.5\text{ k}\Omega$ with $C_c = 2\text{ pF}$ cancels the non-dominant output pole without reducing open-loop DC gain:

- **DC Gain ($1\text{ Hz}$):** Unchanged at $85.856219\text{ dB}$ (`27_Opt_AC_DC_Gain_Cursor_Level1.png`)
- **Optimized UGB (`28_Opt_AC_UGB_PM_Cursor_Level1.png`):** $22.583467\text{ MHz}$ (Magnitude = $+107.63572\text{ mdB}$, Phase = $-88.988127^\circ$, Group Delay = $63.191645\text{ ps}$)

$$\text{PM}_{\text{opt}} = 180^\circ + (-88.988127^\circ) \implies \text{PM}_{\text{opt}} = 91.011873^\circ \quad (+62.83^\circ\text{ improvement})$$

### 🖼️ Optimization AC Screenshots

| Optimized AC Bode Plot | Optimized 1 Hz DC Gain Cursor | Optimized UGB & PM Cursor |
| :---: | :---: | :---: |
| ![Opt Bode](05_Optimization/26_Opt_AC_Bode_Plot_Level1.png) | ![Opt 1Hz Gain](05_Optimization/27_Opt_AC_DC_Gain_Cursor_Level1.png) | ![Opt UGB PM](05_Optimization/28_Opt_AC_UGB_PM_Cursor_Level1.png) |

---

## 17. Consolidated Performance Summary

| Parameter | Before Optimization ($R_z = 0$) | After Optimization ($R_z = 7.5\text{ k}\Omega$) |
| :--- | :---: | :---: |
| Supply voltage ($V_{DD}$) / Input CM ($V_{CM}$) | $1.8\text{ V}$ / $0.9\text{ V}$ | $1.8\text{ V}$ / $0.9\text{ V}$ |
| Compensation / Load capacitance ($C_c$ / $C_L$) | $2\text{ pF}$ / $10\text{ pF}$ | $2\text{ pF}$ / $10\text{ pF}$ |
| Tail current ($I_{SS}$) / 2nd-stage current ($I_{D7}$) | $39.48\ \mu\text{A}$ / $80.40\ \mu\text{A}$ | $39.48\ \mu\text{A}$ / $80.40\ \mu\text{A}$ |
| DC power consumption ($P_{DC}$) | $287.78\ \mu\text{W}$ | $287.78\ \mu\text{W}$ |
| Low-frequency gain ($A_d$ at $1\text{ Hz}$) | $85.8562\text{ dB}$ ($19{,}625\text{ V/V}$) | $85.8562\text{ dB}$ ($19{,}625\text{ V/V}$) |
| $-3\text{ dB}$ bandwidth cursor | $1.1061\text{ kHz}$ | $1.1061\text{ kHz}$ |
| Unity-gain frequency (UGB) | $15.2224\text{ MHz}$ | $22.5835\text{ MHz}$ |
| Open-loop phase margin (PM) | $28.18^\circ$ | $91.01^\circ$ |
| CMRR ($1\text{ Hz}$) | $92.7369\text{ dB}$ | $92.7369\text{ dB}$ |
| Gain-referenced $\text{PSRR}^+$ ($1\text{ Hz}$) | $91.0178\text{ dB}$ | $91.0178\text{ dB}$ |
| Gain-referenced $\text{PSRR}^-$ ($1\text{ Hz}$) | $132.1599\text{ dB}$ | $132.1599\text{ dB}$ |
| Rising / Falling slew rate ($SR^+$ / $SR^-$) | $+15.88\text{ V/}\mu\text{s}$ / $-5.87\text{ V/}\mu\text{s}$ | $+15.88\text{ V/}\mu\text{s}$ / $-5.87\text{ V/}\mu\text{s}$ |
| 1% Settling Time (t<sub>s,1%</sub>) | $130.11\text{ ns}$ (with ringing) | $56.44\text{ ns}$ ($0\%$ rising overshoot) |
| Total Harmonic Distortion ($100\text{ kHz}$, $0.8\text{ V}_{pp}$) | $0.116013\%$ | $0.116013\%$ |

---

## 18. Repository Contents

Current project folder layout (`3. Two_Stage_CMOS_Opamp`):

```text
3. Two_Stage_CMOS_Opamp/
├── README.md
├── 01_Schematic/
│   ├── TwoStage_OpAmp_Level1.asc
│   └── 01_Initial_Schematic_Level1.png
├── 02_DC_Analysis/
│   ├── TwoStage_OpAmp_DC_Level1.asc
│   ├── DC_Error_Log_Level1.txt
│   ├── 02_DC_Schematic_Level1.png
│   └── 03_DC_Operating_Point_Level1.pdf
├── 03_AC_Analysis/
│   ├── TwoStage_OpAmp_AC_Level1.asc
│   ├── TwoStage_OpAmp_CMRR_Level1.asc
│   ├── TwoStage_OpAmp_PSRR_Pos_Level1.asc
│   ├── TwoStage_OpAmp_PSRR_Neg_Level1.asc
│   └── 04_AC_Schematic_Level1.png ... 17_PSRR_Neg_DC_Cursor_Level1.png
├── 04_Transient/
│   ├── TwoStage_OpAmp_Tran_Level1.asc
│   ├── TwoStage_OpAmp_Sine_Tran_Level1.asc
│   ├── Two-Stage CMOS Op-Amp – THD & Fourier Analysis.pdf
│   └── 18_Tran_Schematic_Level1.png ... 24_Tran_Sine_Response_Level1.png
├── 05_Optimization/
│   ├── TwoStage_OpAmp_AC_Opt_Level1.asc
│   ├── TwoStage_OpAmp_Tran_Opt_Level1.asc
│   └── 25_Opt_AC_Schematic_Level1.png ... 31_Opt_Tran_Settling_Time_Cursor_Level1.png
└── 06_Project_Report/
```

---

## 19. Limitations and Future Scope

The present Level-1 work establishes a verified circuit-level baseline and can be extended through:

- Migrating from generic Level-1 models to a **180 nm BSIM** model/PDK.
- Performing process, voltage, and temperature (PVT) corner analysis.
- Performing Monte Carlo mismatch and offset evaluations.
- Evaluating input common-mode range (ICMR), output swing, thermal/flicker noise, and layout parasitics.

---

## 20. Project Documentation & Downloads

| Document | Format | Link |
| :--- | :---: | :--- |
| **Detailed Design Calculations** | PDF | [View / Download Calculations](https://github.com/gm-over-id/Two-Stage-CMOS-OpAmp-LTspice/blob/main/06_Project_Report/Detailed%20Design%20Calculations%20%20Two-Stage%20Miller%20CMOS%20Op-Amp.pdf) |
| **IEEE-Style Technical Report** | PDF | [View / Download Report](https://github.com/gm-over-id/Two-Stage-CMOS-OpAmp-LTspice/blob/main/06_Project_Report/Two_Stage_CMOS_OpAmp_Bold_Points_Final.pdf) |
| **Project Presentation Slides** | PPTX | [Download Presentation](https://github.com/gm-over-id/Two-Stage-CMOS-OpAmp-LTspice/blob/main/06_Project_Report/TwoStage_CMOS_OpAmp_Presentation.pptx) |

---

## 21. Conclusion

This project demonstrates the transistor-level design, analytical verification, simulation characterization, and nulling-resistor stability optimization of a **Two-Stage Miller CMOS Operational Amplifier** in LTspice 26.1.1 at a $1.8\text{ V}$ supply and $287.78\ \mu\text{W}$ static power. Incorporating a $7.5\text{ k}\Omega$ nulling resistor with $C_c = 2\text{ pF}$ and $C_L = 10\text{ pF}$ preserves the $85.86\text{ dB}$ DC gain while raising phase margin from $28.18^\circ$ to $91.01^\circ$, extending UGB to $22.58\text{ MHz}$, and reducing 1% settling time from $130.11\text{ ns}$ to $56.44\text{ ns}$ with zero rising-edge overshoot and $0.116\%$ THD at $100\text{ kHz}$.

---

## 👤 Author

**Ankit Ghosh**  
Department of Electronics and Telecommunication Engineering  
Indian Institute of Engineering Science and Technology (IIEST), Shibpur  
📧 `2024etb036.ankit@students.iiests.ac.in`

> **Project Scope:** This repository is intended for academic learning, circuit simulation, and technical reference. The reported values are based on the stated LTspice simulation configurations and should not be interpreted as measured silicon performance.
