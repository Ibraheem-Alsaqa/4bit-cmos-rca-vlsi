# 112T 4-Bit Static CMOS Ripple-Carry Adder (PTM 32 nm)

Full-custom transistor-level design, physical layout, and post-layout verification of a **28-transistor (28T) 1-bit Static CMOS Full Adder** cascaded into a **112-transistor (112T) 4-bit Ripple-Carry Adder (RCA)**. Implemented in **Electric VLSI 9.08** and simulated in **LTspice XVII** using the **PTM 32 nm** predictive technology model.

---

## Overview

* **Architecture:** 28T Static CMOS Mirror-style Full Adder (1-bit) cascaded into a 4-bit RCA (112T total).
* **Technology:** PTM 32 nm (`Tech_models.txt`)
* **Supply Voltage:** $V_{DD} = 1.2\ \text{V}$
* **Temperature:** $27^\circ\text{C}$
* **Load Capacitance:** $50\ \text{fF}$
* **Tools:** Electric VLSI 9.08 (Schematic & Physical Layout), LTspice XVII (Post-Layout Simulation & `.meas` Characterization), LaTeX (IEEE-format Technical Paper)

---

## Key Features & Verification

* **Full-Custom Physical Layout:** Designed using shared diffusion strips, substrate/well taps, and multi-layer metal routing (M1–M4) to optimize area and interconnect parasitics.
* **Exhaustive Functional Verification:** Verified across all **512 possible input combinations** ($2^9 = 512$, from $0$ to $5.12\ \mu\text{s}$) for the 4-bit RCA with full rail-to-rail voltage swings.
* **Automated Behavioral Comparison:** Used behavioral tracking nodes (`V(expv)` vs. `V(outv)`) inside LTspice to mathematically verify actual logic outputs against expected binary sums across all 512 states.
* **Post-Layout Performance Extraction:** Automated `.meas` directives to extract propagation delays ($t_{pHL}, t_{pLH}$), rise/fall times ($t_r, t_f$), average power ($P_{avg}$), total energy ($E_{total}$), and Power-Delay Product (PDP).

---

## Summary of Results

| Metric | 1-Bit Full Adder (28T) | 4-Bit RCA (112T) |
| :--- | :---: | :---: |
| **Input Vectors Tested** | Exhaustive | 512 ($0 - 5.12\ \mu\text{s}$) |
| **Average Power ($P_{avg}$)** | $5.85\ \mu\text{W}$ | $8.74\ \mu\text{W}$ |
| **Total Energy ($E_{total}$)** | — | $44.74\ \text{pJ}$ |
| **Worst-Case $t_{pHL, sum}$** | $855.0\ \text{ps}$ | — |
| **Worst-Case $t_{pLH, sum}$** | $1705.6\ \text{ps}$ | — |
| **Estimated Carry Delay ($4 \times t_{p, cout}$)** | — | $2.31\ \text{ns}$ (theoretical) |
| **Estimated Sum Delay ($3t_{p, cout} + t_{p, sum}$)** | — | $3.01\ \text{ns}$ (theoretical) |

> *Note:* Average power of the 4-bit RCA ($8.74\ \mu\text{W}$) is $1.49\times$ that of the 1-bit cell ($5.85\ \mu\text{W}$) rather than $4\times$, due to lower relative switching activity averaged over the exhaustive 512-vector sequence.

---

## Repository Structure

```text
├── full.jelib      # Electric VLSI 9.08 library (1-bit & 4-bit schematics and layouts)
├── 1bit.spi               # 1-bit Full Adder post-layout SPICE netlist
├── 4bit.spi              # 4-bit RCA post-layout SPICE netlist & 512-state testbench
├── Tech_models.txt       # PTM 32 nm transistor model parameters
├── Design__Physical_Layout__and_Performance_Characterization_of_a_112_Transistor_4_Bit_Static_CMOS_Ripple_Carry_Adder.pdf    -->     # Full IEEE-formatted technical report (methodology, K-maps, waveforms)
└── README.md             # Project documentation
