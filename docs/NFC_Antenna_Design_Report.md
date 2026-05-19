# NFC Antenna Matching Design Report

## 1. Objective

The objective is to design, validate, and production-map a matching network for an NFC antenna operating at:

$$
f_0 = 13.56\,\text{MHz}
$$

The task-level antenna specification is:

$$
L = 900\,\text{nH}, \qquad Q = 10
$$

The driver target is:

$$
Z_{in}(f_0) = 15 + j0\,\Omega
$$

The final design also maps the ideal matching capacitors to nearest E24 values to demonstrate BOM feasibility.

---

## 2. Modeling assumptions

### 2.1 What was given by the task

The original task gives:

$$
L = 900\,\text{nH}
$$

and:

$$
Q = 10
$$

These two quantities are enough to build the minimum antenna model:

$$
Z_a \approx R_s + j\omega L
$$

where $R_s$ is the equivalent series loss/damping resistance of the antenna coil.

### 2.2 What was introduced as an engineering assumption

The original task does **not** specify antenna self-resonance frequency or antenna self-capacitance.

To make the model closer to a practical NFC antenna, the design introduces an explicit assumption:

$$
f_{self} = 46\,\text{MHz}
$$

This is used only to estimate antenna self-capacitance $C_a$. It should be read as an engineering assumption, not as a task-provided requirement.

The introduced self-capacitance is useful because it gives the bare antenna model a realistic self-resonance. This self-resonance can then be checked against the impedance plot.

---

## 3. Assumed antenna equivalent circuit

The assumed antenna equivalent circuit is:

```text
          Rs                 L
node o---/\/\/\/\----LLLLLLLLLLLL----o GND
      |                                |
      |              Ca                |
      o-------------||----------------o
```

Mathematically:

$$
Z_a = \left(R_s + j\omega L\right) \parallel \frac{1}{j\omega C_a}
$$

This means:

- $L$ models magnetic-energy storage in the NFC loop antenna,
- $R_s$ models copper loss, skin/proximity loss, ferrite/environment loss, and/or intentional damping,
- $C_a$ models parasitic/self-capacitance of the antenna structure.

The simplified task model would be only:

$$
Z_a \approx R_s + j\omega L
$$

The extended model used here is more realistic because it includes self-resonance.

---

## 4. Antenna resistance from Q

At the NFC carrier:

$$
\omega_0 = 2\pi f_0
$$

The coil reactance is:

$$
X_L = \omega_0 L
$$

The series antenna Q is:

$$
Q = \frac{\omega_0 L}{R_s}
$$

Therefore:

$$
R_s = \frac{\omega_0L}{Q}
$$

Using:

$$
L = 900\,\text{nH}, \qquad Q = 10
$$

results in:

$$
R_s = 7.6680\,\Omega
$$

This is the equivalent antenna loss/damping resistance, not the target driver impedance.

---

## 5. Antenna self-capacitance from assumed self-resonance

The antenna self-capacitance is estimated from:

$$
f_{self} = \frac{1}{2\pi\sqrt{LC_a}}
$$

Rearranging:

$$
C_a = \frac{1}{(2\pi f_{self})^2L}
$$

With:

$$
f_{self} = 46\,\text{MHz}
$$

and:

$$
L = 900\,\text{nH}
$$

we get:

$$
C_a = 13.3009\,\text{pF}
$$

At the NFC carrier, the resulting antenna impedance is:

$$
Z_a(13.56\,\text{MHz}) = 9.1961 + j83.8898\,\Omega
$$

The positive imaginary part confirms that the antenna still behaves inductively at 13.56 MHz, as desired. The self-resonance is above the NFC carrier, so the antenna is not already self-resonant at the operating frequency.

---

## 6. Matching network topology

The assumed single-ended matching topology is:

```text
Driver -- Cs -- node -- antenna to ground
                |
                Cp
                |
               GND
```

The input impedance seen by the driver is:

$$
Z_{in} = Z_{Cs} + \left(Z_a \parallel Z_{Cp}\right)
$$

where:

$$
Z_{Cs} = \frac{1}{j\omega C_s}
$$

and:

$$
Z_{Cp} = \frac{1}{j\omega C_p}
$$

The matching condition is:

$$
Z_{in}(13.56\,\text{MHz}) = 15 + j0\,\Omega
$$

### 6.1 Conceptual role of the two capacitors

The shunt capacitor $C_p$ changes the transformed real part of the antenna branch. The series capacitor $C_s$ then cancels the remaining imaginary part.

In this design:

$$
Z_{parallel} = Z_a \parallel Z_{Cp} = 15.0000 + j106.7334\,\Omega
$$

Then the series capacitor contributes approximately:

$$
Z_{Cs} = -j106.7334\,\Omega
$$

Therefore:

$$
Z_{in} = 15.0000 + j0.0000\,\Omega
$$

The analytic matching capacitances are:

$$
C_p = 30.4129\,\text{pF}
$$

$$
C_s = 109.9664\,\text{pF}
$$

---

## 7. E24 production mapping

The analytic capacitances are mapped to nearest E24 preferred values.

| Capacitor | Analytic value | Nearest E24 |    Error |
| --------- | -------------: | ----------: | -------: |
| $C_p$     |     30.4129 pF |     30.0 pF | -1.3575% |
| $C_s$     |    109.9664 pF |    110.0 pF |  0.0305% |

With E24-rounded values:

$$
Z_{in,E24} = 14.8880 - j0.3588\,\Omega
$$

and:

$$
|Z_{in,E24}| = 14.8923\,\Omega
$$

This remains very close to the target value of $15\,\Omega$. The result is production-friendly because both capacitors are common pF-range values, and the remaining deviation is small compared with normal tuning and layout tolerances.

---

## 8. Power calculation and validation

The driver is modeled as a 10 V peak sine-wave source:

$$
V_{rms} = \frac{10}{\sqrt{2}} = 7.0711\,\text{V}
$$

The antenna power is calculated using the cosine formula:

$$
P = V_{rms} I_{rms}\cos(\varphi)
$$

where:

$$
\varphi = \angle V - \angle I
$$

At the analytic match:

$$
P_{ant} = 3.3333\,\text{W}
$$

The same result is obtained independently from coil loss:

$$
P = |I_{coil}|^2R_s = 3.3333\,\text{W}
$$

The numerical difference between the two methods is:

$$
8.8818 \times 10^{-16}\,\text{W}
$$

This validates the phasor power calculation and confirms that the ideal capacitors do not consume real power in the model.

For the E24 network:

$$
P_{ant,E24} = 3.3565\,\text{W}
$$

The carrier power error is:

$$
0.6938\%
$$

---

## 9. Frequency-domain validation

### 9.1 Self-resonance alignment

Because the model includes $C_a$, the bare antenna has a parallel self-resonance near:

$$
f_{self}=46\,\text{MHz}
$$

This is visible as a peak in the bare antenna impedance magnitude. This validates that the self-resonance frequency introduced in the code is reflected in the plotted response.

![Bare antenna impedance vs matched input impedance](../plots/impedance.png)

The important interpretation is:

- the bare antenna impedance peak aligns with the assumed self-resonance region,
- the matched input impedance is transformed to the desired low real value near 13.56 MHz,
- the visual dip of matched impedance on a wide y-axis should not be interpreted as zero Ohm; the target is $15+j0\,\Omega$.

### 9.2 Matched input impedance real/imaginary validation

The real and imaginary parts of the matched input impedance show the matching condition directly.

![Matched input impedance real and imaginary parts](../plots/real_imag_imp.png)

At the NFC carrier:

$$
\operatorname{Re}\{Z_{in}\} \approx 15\,\Omega
$$

and:

$$
\operatorname{Im}\{Z_{in}\} \approx 0\,\Omega
$$

This verifies the complex-impedance matching target, not just the magnitude.

### 9.3 Antenna real power response

The matched antenna power peaks near the NFC carrier. This is expected because the matching network makes the driver see a real load and transfers power efficiently at the design frequency.

![Antenna real power response](../plots/antenna_power.png)

The same response in dBm is included for RF-style visualization:

![Antenna real power response in dBm](../plots/antenna_power_dBm.png)

### 9.4 Loaded Q validation by half-power method

The loaded Q is estimated from:

$$
Q_{loaded} = \frac{f_{peak}}{f_2 - f_1}
$$

where $f_1$ and $f_2$ are the half-power frequencies.

For the analytic network:

| Quantity | Value |
|---|---:|
| Power peak frequency | 13.5278 MHz |
| Lower half-power frequency | 12.8718 MHz |
| Upper half-power frequency | 14.2280 MHz |
| Bandwidth | 1.3562 MHz |
| Estimated loaded Q | 9.9751 |

This is excellent agreement with the design target:

$$
Q = 10
$$

For the E24 network:

| Quantity | Value |
|---|---:|
| Power peak frequency | 13.5465 MHz |
| Bandwidth | 1.3561 MHz |
| Estimated loaded Q | 9.9893 |

This shows that rounding to E24 values preserves the loaded-Q behavior very well.

### 9.5 Analytic vs E24 matched power response

The plot below compares the analytic capacitors against nearest-E24 capacitors in the NFC operating region.

![Analytic vs E24 matched power response](../plots/resonance.png)

Key metrics:

| Metric | Value |
|---|---:|
| E24 carrier power error | 0.6938% |
| E24 peak frequency shift | 18.7060 kHz |
| E24 peak power error | 0.5604% |

This confirms that the production-mapped capacitors remain a strong practical approximation of the analytic solution.

---

## 10. Validation chain

The solution is validated through multiple independent checks:

1. **Antenna Q to resistance:**  
   $Q=10$ and $L=900\,\text{nH}$ give $R_s=7.6680\,\Omega$.

2. **Assumed self-resonance to capacitance:**  
   $f_{self}=46\,\text{MHz}$ gives $C_a=13.3009\,\text{pF}$.

3. **Self-resonance visibility:**  
   The bare antenna impedance plot shows the expected self-resonant behavior around the assumed self-resonance region.

4. **Complex impedance target:**  
   The matching network gives $Z_{in}=15+j0\,\Omega$ at the carrier.

5. **Power validation:**  
   $P=VI\cos(\varphi)$ agrees with $P=|I_{coil}|^2R_s$.

6. **Loaded Q validation:**  
   The half-power bandwidth gives $Q_{loaded}\approx 9.98$, validating the intended Q behavior.

7. **Production mapping:**  
   Nearest-E24 capacitors preserve impedance, power, peak frequency, and loaded Q within small error.

---

## 11. Practical production notes

The analytical solution is a strong starting point, but a production NFC design would still require measurement and tuning.

Practical implementation should consider:

- using C0G/NP0 RF-stable capacitors for the matching network,
- reserving tuning footprints for small capacitor adjustments,
- measuring the real antenna equivalent circuit with a VNA,
- verifying behavior in the final enclosure,
- checking ferrite, metal, and PCB parasitic effects,
- accounting for EMC filter components,
- accounting for NFC IC output impedance and current limits,
- checking capacitor voltage stress and resistor/coil heating.

The wideband sweep from 1 MHz to 1 GHz is useful for visualization, but quantitative conclusions should mainly be drawn around the NFC carrier and around the modeled antenna self-resonance. At much higher frequencies, a lumped RLC model becomes less representative of the real PCB antenna.

---

## 12. Final result summary

The final analytic design is:

$$
R_s = 7.6680\,\Omega
$$

$$
C_a = 13.3009\,\text{pF}\quad\text{from assumed } f_{self}=46\,\text{MHz}
$$

$$
C_p = 30.4129\,\text{pF}
$$

$$
C_s = 109.9664\,\text{pF}
$$

The production-mapped version is:

$$
C_p = 30\,\text{pF}
$$

$$
C_s = 110\,\text{pF}
$$

and remains very close to the analytic behavior.

