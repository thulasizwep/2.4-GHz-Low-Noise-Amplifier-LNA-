# Design and Simulation of a 2.4 GHz CMOS Cascode Low-Noise Amplifier

| | |
|---|---|


## Abstract

This project designs and simulates a low-noise amplifier (LNA) for 2.4 GHz operation using two NMOS transistors (W = 50 µm, L = 0.18 µm) in a cascode arrangement with inductive source degeneration. Component values were estimated by hand calculation and verified by DC and S-parameter simulation in Qucs from a 1.8 V supply. At 2.4 GHz the amplifier achieves a gain (S21) of 13.6 dB, input match (S11) of −13.7 dB, output match (S22) of −14.1 dB and a noise figure of 2.29 dB, drawing 1.57 mA (2.8 mW). Inductor loss strongly affects the noise figure. The results rely on a simplified MOSFET model, so they indicate feasibility rather than fabricated performance.

## Contents

1. [Introduction](#1-introduction)
2. [Background and Literature Review](#2-background-and-literature-review)
3. [Methodology and Design](#3-methodology-and-design)
4. [Results and Analysis](#4-results-and-analysis)
5. [Discussion and Limitations](#5-discussion-and-limitations)
6. [Conclusion](#6-conclusion)
7. [References](#references)
8. [Appendices](#appendices)

**Figures:** 1. Circuit schematic · 2. Qucs schematic · 3. S-parameters · 4. Noise figure

**Tables:** 1. Specification · 2. Components · 3. MOSFET model · 4. DC operating point · 5. RF performance · 6. Sensitivity

## Nomenclature

| Symbol | Meaning |
|---|---|
| f₀, ω₀ | Operating frequency, angular frequency (2πf₀) |
| gm | Transistor transconductance |
| Cgs, Cgd | Gate–source and gate–drain capacitance |
| Ct | Effective capacitance at the input resonance |
| Lg, Ls, Ld | Gate, source-degeneration and drain inductors |
| Q | Quality factor |
| S11, S22 | Input and output reflection coefficients |
| S21 | Forward transmission (gain) |
| NF | Noise figure |

## 1. Introduction

### 1.1 Background
An LNA is usually the first active stage of a radio receiver. Its noise adds directly to the received signal, and its gain reduces the noise contribution of later stages. The 2.4 GHz band is widely used by Wi-Fi, Bluetooth and Zigbee.

### 1.2 Problem statement
The LNA must provide gain with little added noise while matching 50 Ω at both ports and using little power. These requirements conflict, so the design involves trade-offs.

### 1.3 Objectives and scope
- Design a cascode LNA with inductive source degeneration for 2.4 GHz.
- Calculate the bias and matching components.
- Simulate the DC operating point, S-parameters and noise figure.

Layout, fabrication, linearity, stability and process/temperature variation are outside the scope of this work.

**Table 1. Specification and constraints**

| Item | Value |
|---|---|
| Transistors | 2 × NMOS, W = 50 µm, L = 0.18 µm |
| Supply | 1.8 V DC |
| Port impedance | 50 Ω |
| Sweep | Linear, 1–3.5 GHz, 201 points, noise enabled |
| Targets (typical, confirm against brief) | S21 > 10 dB, S11 < −10 dB, S22 < −10 dB |

## 2. Background and Literature Review

Inductive source degeneration creates a real part in the input impedance without placing a physical resistor in the signal path. Shaeffer and Lee [1] analysed this topology and its noise behaviour in CMOS. Later work addressed noise optimisation under matching and power constraints [2], [3]. General design theory is covered in [4], [5].

The cascode transistor reduces the Miller effect of Cgd and improves isolation between output and input, at the cost of voltage headroom.

**Purpose of this report:** this is an educational design study, not a new technique. It documents a reproducible path from hand calculation to simulation and shows how inductor loss and model choice affect the results.

## 3. Methodology and Design

### 3.1 Topology

<img width="1923" height="1444" alt="image" src="https://github.com/user-attachments/assets/5cbaa9cd-419d-41e7-87f4-63b31773dc9b" />


*Figure 1. Circuit topology. Cex, Cd and the inductor loss resistors (Table 2) were added later and are not shown.*


<img width="1249" height="550" alt="image" src="https://github.com/user-attachments/assets/304968c8-f5d9-4d5b-8874-e60bc9443d17" />


*Figure 2. Final simulation schematic in Qucs.*

- M1 (T1 in Qucs) is the common-source input device and M2 (T2) is the common-gate cascode.
- C1 and C2 block DC at the ports.
- R1 and R2 bias M1. R3 biases M2, and Cb provides its AC ground.

### 3.2 Design equations

Input impedance:

$$Z_{in} \approx j\omega (L_g + L_s) + \frac{1}{j\omega C_t} + \frac{g_m L_s}{C_t}$$

Matching to Rs = 50 Ω at resonance:

$$L_s = \frac{R_s C_t}{g_m}, \qquad L_g + L_s = \frac{1}{\omega_0^2 C_t}$$

Bias and transconductance (long-channel approximation):

$$I_D = \tfrac{1}{2} K_p \frac{W}{L} (V_{GS}-V_{t0})^2, \qquad g_m = \sqrt{2 K_p \frac{W}{L} I_D}$$

With Ct ≈ 250 fF (device, Miller and added capacitance) and gm ≈ 13 mS, this gives Ls ≈ 1.0 nH and Lg ≈ 17 nH. Cex = 150 fF was added across M1's gate and source to avoid an impractically large Lg (about 64 nH). The output tank (Ld, Cd and parasitics) resonates at f₀, and C2 transforms the 50 Ω load.

### 3.3 Component values

**Table 2. Components**

| Component | Value | Function |
|---|---|---|
| R1, R2 | 110 kΩ, 68 kΩ | M1 gate bias |
| R3 | 5 kΩ | M2 gate bias |
| C1, Cb | 10 pF | DC block, bypass |
| C2 | 400 fF | DC block and output match |
| Cex | 150 fF | Extra gate–source capacitance |
| Cd | 660 fF | Output tuning |
| Lg | 17 nH | Input resonance |
| Ls | 1 nH | Source degeneration |
| Ld | 4 nH | Output load |
| R (series with Lg) | 25 Ω | Lg loss, Q ≈ 10 |
| R4 (series with Ld) | 6 Ω | Ld loss, Q ≈ 10 |

### 3.4 Transistor model

**Table 3. MOSFET model parameters (both devices)**

| Parameter | Value |
|---|---|
| Vt0 | 0.45 V |
| Kp | 2×10⁻⁴ A/V² |
| Lambda | 0 |
| Tox | 4.1 nm |
| Cgso, Cgdo | 3.5×10⁻¹⁰ F/m |
| Cbd | 50 fF |

These are representative estimates, not a foundry process design kit.

### 3.5 Procedure
1. Build the circuit in Qucs with the values in Tables 2 and 3.
2. Add a DC simulation. Measure M1's gate and drain voltages and the drain current.
3. Add an S-parameter simulation (linear, 1–3.5 GHz, 201 points, Noise = yes, NoiseIP = 1, NoiseOP = 2).
4. Add the equations below and plot against frequency.

```
S_11_db = dB(S[1,1])
S_21_db = dB(S[2,1])
S_22_db = dB(S[2,2])
F_db    = 10*log10(F)
```

## 4. Results and Analysis

### 4.1 DC operating point

**Table 4. DC results**

| Quantity | Hand calculation | Simulation |
|---|---|---|
| M1 gate voltage | 0.69 V | 0.688 V |
| M1 drain voltage | ≈ 1.11 V | 1.11 V |
| Drain current | 1.57 mA | 1.57 mA |
| DC power (drain branch) | 2.8 mW | 2.8 mW |

<img width="1056" height="536" alt="image" src="https://github.com/user-attachments/assets/6c460f32-fc2c-422c-8abb-5994f4b24e3a" />

<img width="566" height="268" alt="image" src="https://github.com/user-attachments/assets/b75188cf-eb56-4ae6-a6de-434483a72946" />

M1 is in saturation (VDS = 1.11 V > VGS − Vt0 ≈ 0.24 V). The bias divider draws a further 10 µA.

### 4.2 RF performance

<img width="1233" height="550" alt="image" src="https://github.com/user-attachments/assets/c7c6cd51-c4d8-46d3-a947-388070b5385e" />


*Figure 3. S11, S21 and S22 against frequency.*

<img width="1408" height="808" alt="image" src="https://github.com/user-attachments/assets/232fc5e5-6280-423b-94f2-2f1eb08d8fc5" />


*Figure 4. Noise figure against frequency.*

**Table 5. Performance at 2.4 GHz**

| Metric | Target | Qucs | Independent small-signal check | Result |
|---|---|---|---|---|
| S21 | > 10 dB | 13.6 dB | 13.4 dB | Pass |
| S11 | < −10 dB | −13.7 dB | −13.2 dB | Pass |
| S22 | < −10 dB | −14.1 dB | −32.8 dB | Pass |
| NF | Low | 2.29 dB | ≈ 1.9 dB (estimate) | — |

The independent check is a simplified nodal model (Appendix A). The noise estimate uses F ≈ 1 + R_Lg/Rs + (γ/α)·gm·Rs·(ω₀/ωT)², with γ/α ≈ 2/3 and ωT ≈ gm/Ct.

### 4.3 Agreement and uncertainty
- **Gain and input match** agree within 0.5 dB.
- **Output match** differs considerably. S22 changes steeply near resonance, so a small shift in output capacitance has a large effect. The Qucs S22 dip was slightly above 2.4 GHz in an earlier run.
- **Noise figure** is about 0.4 dB higher in Qucs than the estimate, which omits some noise sources such as the load and cascode.
- These are deterministic simulations, so there is no measurement scatter. Uncertainty comes mainly from the model and component tolerances.

**Table 6. Sensitivity to ±5 % component change (small-signal model, 2.4 GHz)**

| Varied | S11 (dB) | S21 (dB) | S22 (dB) |
|---|---|---|---|
| Nominal | −13.2 | 13.4 | −32.8 |
| Lg | −12.5 to −12.4 | 13.4 | −32.8 |
| Cex | −13.3 to −12.6 | 13.3 to 13.6 | −32.8 |
| Ls | −13.9 to −12.7 | 13.3 to 13.6 | −32.8 |
| Cd | −13.2 | 13.3 | −17.7 to −15.4 |

In this model, S11 and S21 are tolerant of 5 % changes, while S22 depends strongly on Cd.

### 4.4 Effect of inductor loss
With an ideal Lg, an earlier simulation gave S21 ≈ 15 dB, S11 ≈ −37 dB and NF ≈ 0.5 dB (values read from plots). Adding 25 Ω of loss gives 13.6 dB, −13.7 dB and 2.29 dB. Gate inductor Q is therefore a major limit on noise performance.

## 5. Discussion and Limitations

### 5.1 What worked
The cascode topology and hand-calculated values met the typical gain and matching targets at 2.4 GHz with low power.

### 5.2 Problems encountered

| Symptom | Cause | Fix |
|---|---|---|
| S21 ≈ −400 dB | Default Vt0 = 1.0 V left the transistors off | Set realistic model parameters |
| M1 drain at 0.13 V, low gain | M2 still had default parameters | Updated M2 |
| Very optimistic NF | Ideal gate inductor | Added series loss resistance |

The initial wiring list also lacked port DC blocking and a DC bias for M2's gate. C1, C2 and R3 were added.

### 5.3 Limitations
- Level-1 style model: no short-channel effects or induced gate noise.
- No layout, pad, bond-wire or substrate parasitics.
- Ls, capacitors and interconnects are ideal.
- Linearity (IIP3, P1dB), stability, bandwidth and PVT corners were not analysed.

### 5.4 Recommended next steps
1. Repeat with a 0.18 µm foundry model (BSIM).
2. Check stability (K > 1 and |Δ| < 1) over a wide frequency range.
3. Try Cd ≈ 700 fF to centre S22 at 2.4 GHz.
4. Simulate IIP3 and P1dB.
5. Optimise transistor width and Cex for noise figure.
6. Carry out layout and electromagnetic simulation of the inductors.

## 6. Conclusion

A 2.4 GHz cascode LNA with inductive source degeneration was designed and simulated. It achieves 13.6 dB gain, −13.7 dB S11, −14.1 dB S22 and 2.29 dB noise figure from a 1.8 V supply at 1.57 mA, meeting the typical gain and matching targets. The work shows that inductor loss and transistor model quality strongly influence the results. Verification with a foundry model and layout parasitics is needed before fabrication.

## References

[1] D. K. Shaeffer and T. H. Lee, "A 1.5-V, 1.5-GHz CMOS low noise amplifier," *IEEE J. Solid-State Circuits*, vol. 32, no. 5, pp. 745–759, May 1997.

[2] P. Andreani and H. Sjöland, "Noise optimization of an inductively degenerated CMOS low noise amplifier," *IEEE Trans. Circuits Syst. II*, vol. 48, no. 9, pp. 835–841, Sep. 2001.

[3] T.-K. Nguyen, C.-H. Kim, G.-J. Ihm, M.-S. Yang, and S.-G. Lee, "CMOS low-noise amplifier design optimization techniques," *IEEE Trans. Microw. Theory Techn.*, vol. 52, no. 5, pp. 1433–1442, May 2004.

[4] T. H. Lee, *The Design of CMOS Radio-Frequency Integrated Circuits*, 2nd ed. Cambridge, U.K.: Cambridge Univ. Press, 2004.

[5] B. Razavi, *RF Microelectronics*, 2nd ed. Upper Saddle River, NJ, USA: Prentice Hall, 2012.

## Appendices

### Appendix A: Small-signal check (Python, requires NumPy)

```python
import numpy as np
gm, cgs, cgd, cdb = 13.1e-3, 68e-15, 17.5e-15, 40e-15

def sparams(f, Rg=25, Lg=17e-9, Cex=150e-15, Cd=660e-15, Ls=1e-9):
    s = 2j*np.pi*f
    Y = np.zeros((8, 8), complex)   # node 0 is ground
    def y(a, b, v):                 # admittance between a and b
        Y[a, a] += v; Y[b, b] += v; Y[a, b] -= v; Y[b, a] -= v
    def vccs(p, n, cp, cn, v):      # current p->n controlled by V(cp,cn)
        for i, si in ((p, 1), (n, -1)):
            for j, sj in ((cp, 1), (cn, -1)):
                Y[i, j] += si*sj*v
    y(1, 2, s*10e-12); y(2, 3, 1/(s*Lg + Rg))
    y(3, 0, 1/110e3 + 1/68e3); y(3, 4, s*(cgs + Cex)); y(3, 5, s*cgd)
    y(4, 0, 1/(s*Ls)); vccs(5, 4, 3, 4, gm)
    y(5, 0, s*(cdb + cgs)); vccs(6, 5, 0, 5, gm); y(6, 0, s*(cgd + cdb))
    y(6, 0, 1/(6 + s*4e-9) + s*Cd); y(6, 7, s*400e-15)
    y(1, 0, 1/50); y(7, 0, 1/50)
    Z = np.linalg.inv(Y[1:, 1:])
    S = (2*Z[0, 0]/50 - 1, 2*Z[6, 0]/50, 2*Z[6, 6]/50 - 1)   # S11, S21, S22
    return [20*np.log10(abs(x)) for x in S]

print(sparams(2.4e9))
```
