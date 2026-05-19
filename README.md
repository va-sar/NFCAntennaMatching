# NFC Antenna Matching Analysis

This package contains a MATLAB implementation and documentation for a first-order NFC antenna matching calculation at 13.56 MHz.

The design starts from the task-level antenna parameters:

$$
L = 900\,\text{nH}, \qquad Q = 10
$$

and designs a matching network so that the driver sees:

$$
Z_{in}(13.56\,\text{MHz}) = 15 + j0\,\Omega
$$

The package also includes a practical extension: the antenna self-capacitance is estimated from an assumed self-resonance frequency. This was **not given in the original task**; it is introduced intentionally as a clearly stated engineering assumption to make the antenna equivalent circuit closer to a real NFC antenna model.

---

## Files

| File / folder                         | Purpose                                                                            |
| ------------------------------------- | ---------------------------------------------------------------------------------- |
| `nfc_antenna_matching_analysis_e24.m` | Full MATLAB script for calculation, validation, plotting, and E24 mapping.         |
| `NFC_Antenna_Design_Report.md`        | Detailed design report with formulas, assumptions, validation evidence, and plots. |
| `NFC_Antenna_Code_Documentation.md`   | Code-structure documentation explaining each function and block.                   |
| `calculated_results.txt`              | Reference output values from the calculation.                                      |
| `plots/`                              | Exported plot images used by the Markdown report.                                  |
| `docs/`                               | Antenna design and physical model report and code description markdown.            |

---

## How to run

Open MATLAB in this folder and run:

```matlab
nfc_antenna_matching_analysis_e24
```

The script prints the calculated antenna and matching parameters, generates the plots, and exports them into the `plots/` directory when:

```matlab
EXPORT_PLOTS = true;
```

---

## Main electrical model

The assumed antenna model is:

$$
Z_a = \left(R_s + j\omega L\right) \parallel \frac{1}{j\omega C_a}
$$

where:

- $L$ is the ideal antenna inductance,
- $R_s$ is the equivalent series loss/damping resistance derived from the specified antenna Q,
- $C_a$ is the estimated antenna self-capacitance.

The matching topology is the single-ended equivalent:

```text
Driver -- Cs -- node -- antenna to ground
                |
                Cp
                |
               GND
```

The driver input impedance is:

$$
Z_{in} = Z_{Cs} + \left(Z_a \parallel Z_{Cp}\right)
$$

---

## Important modeling clarification

The original task provided $L$ and $Q$, but did not provide antenna self-resonance or antenna parasitic capacitance. The main analytical matching problem can be solved using only the simplified lossy-inductor model:

$$
Z_a \approx R_s + j\omega L
$$

In this package, a more realistic antenna capacitance is also included:

$$
C_a = \frac{1}{(2\pi f_{self})^2L}
$$

with:

$$
f_{self} = 46\,\text{MHz}
$$

This makes the self-resonance visible in the impedance plot and helps show the connection between equivalent-circuit modeling and measured antenna behavior.

---

## Main printed outputs

The reference output is approximately:

```text
Rs = 7.6680 Ohm
Ca = 13.3009 pF
AntennaImpedance = 9.1961 + j83.8898 Ohm
Cp = 30.4129 pF
Cs = 109.9664 pF
Zparallel = 15.0000 + j106.7334 Ohm
InputImpedance = 15.0000 + j0.0000 Ohm
```

Power validation:

```text
Antenna coil current RMS = 0.6593 A
Antenna power, cosine formula = 3.3333 W
Antenna power, coil loss check = 3.3333 W
Input power = 3.3333 W
```

Loaded Q validation:

```text
Power peak frequency = 13.5278 MHz
Lower -3 dB frequency = 12.8718 MHz
Upper -3 dB frequency = 14.2280 MHz
Bandwidth = 1.3562 MHz
Estimated loaded Q = 9.9751
```

E24 production mapping:

```text
Cp calculated = 30.4129 pF
Cp nearest E24 = 30.0000 pF
Cp error = -1.3575 %

Cs calculated = 109.9664 pF
Cs nearest E24 = 110.0000 pF
Cs error = 0.0305 %
```

---

## Plots generated

The MATLAB script exports the following plots:

1. `antenna_real_power_response.png`  
   Matched vs bare antenna real power, with half-power markers.

2. `antenna_real_power_response_dbm.png`  
   Same power response in dBm.

3. `antenna_coil_current_response.png`  
   Coil current response, useful because NFC magnetic field is proportional to coil current.

4. `impedance_comparison.png`  
   Bare antenna impedance vs matched input impedance.

5. `matched_input_impedance_re_im.png`  
   Real and imaginary parts of the matched input impedance.

6. `e24_power_response_comparison.png`  
   Analytic matching capacitors vs nearest-E24 capacitors in the NFC operating region.

---

## Interpretation summary

The validation chain is:

1. $Q=10$ and $L=900\,\text{nH}$ give $R_s \approx 7.668\,\Omega$.
2. The assumed $f_{self}=46\,\text{MHz}$ gives $C_a \approx 13.3\,\text{pF}$.
3. The calculated $C_p$ and $C_s$ transform the antenna impedance to $15+j0\,\Omega$ at the NFC carrier.
4. The power formula $P = VI\cos(\varphi)$ matches the independent coil-loss calculation $P=|I_{coil}|^2R_s$.
5. The frequency-response half-power method gives $Q_{loaded}\approx 10$.
6. Nearest-E24 capacitors preserve the result with only small deviation.

