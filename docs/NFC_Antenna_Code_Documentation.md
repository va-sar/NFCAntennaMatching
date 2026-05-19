# NFC Antenna Matching Code Documentation  
  
This document describes the structure of `nfc_antenna_matching_analysis_e24.m`.  
  
---  
  
## 1. Script purpose  
  
The MATLAB script calculates and validates an NFC antenna matching network for a 13.56 MHz carrier.  
  
The main goals are:  
  
1. derive the antenna equivalent series resistance from $L$ and $Q$,  
2. estimate the antenna self-capacitance from an explicitly assumed self-resonance frequency,  
3. calculate matching capacitors $C_p$ and $C_s$,  
4. validate the input impedance target $15+j0\,\Omega$,  
5. calculate antenna power using $P=VI\cos(\varphi)$,  
6. validate power through the coil-loss method,  
7. estimate loaded Q from the half-power bandwidth,  
8. map ideal capacitances to E24 preferred values,  
9. plot the frequency response and production-mapping impact.  
  
---  
  
## 2. Input parameters  
  
The script starts with:  
  
```matlab  
L = 900e-9; %H  
Q = 10; %Non-dimensional  
NFC_CARRIER = 13.56e6; %Hz  
ANTENNA_SELF_RESONANCE = 46e6; %Hz  
TARGET_DRIVER_RESISTANCE = 15; %Ohm  
DRIVER_VOLTAGE_MAGNITUDE = 10; %V peak  
```  
  
Important clarification:  
  
- `L` and `Q` come from the original design task.  
- `ANTENNA_SELF_RESONANCE` was **not specified in the original task**.  
- It is introduced as an engineering assumption to estimate the antenna parasitic/self-capacitance $C_a$.  
  
---  
  
## 3. Antenna equivalent circuit  
  
The script assumes the following antenna model:  
  
$$  
Z_a = \left(R_s + j\omega L\right) \parallel \frac{1}{j\omega C_a}  
$$  
  
This is implemented by:  
  
```matlab  
AntennaImpedance = calculate_antenna_impedance(Rs, L, Ca, omega);  
```  
  
where:  
  
- $R_s + j\omega L$ is the lossy coil branch,  
- $C_a$ is the antenna self-capacitance branch.  
  
This model is more detailed than the minimal task model:  
  
$$  
Z_a \approx R_s + j\omega L  
$$  
  
because it also produces a visible self-resonance in the impedance response.  
  
---  
  
## 4. Function: `calculate_resistance`  
  
```matlab  
function resistance = calculate_resistance(L, Q, omega0)  
    resistance = omega0 * L / Q;end  
```  
  
This calculates:  
  
$$  
R_s = \frac{\omega_0L}{Q}  
$$  
  
For the current task:  
  
$$  
R_s \approx 7.668\,\Omega  
$$  
  
---  
  
## 5. Function: `calculate_antenna_self_capacitance`  
  
```matlab  
function capacitance = calculate_antenna_self_capacitance(L, selfResonanceFrequency)  
    omegaSelf = 2 * pi * selfResonanceFrequency;    capacitance = 1 / (omegaSelf^2 * L);end  
```  
  
This calculates:  
  
$$  
C_a = \frac{1}{(2\pi f_{self})^2L}  
$$  
  
For $f_{self}=46\,\text{MHz}$:  
  
$$  
C_a \approx 13.3009\,\text{pF}  
$$  
  
---  
  
## 6. Matching network calculation  
  
The assumed single-ended matching topology is:  
  
```text  
Driver -- Cs -- node -- antenna to ground  
                |
                Cp
                |
               GND 
```  
  
The total impedance is:  
  
$$  
Z_{in} = Z_{Cs} + \left(Z_a \parallel Z_{Cp}\right)  
$$  
  
The function `calculate_parallel_capacitance` chooses $C_p$ so that the real part of the parallel branch becomes the target value of 15 Ohm. Then `calculate_series_capacitance` chooses $C_s$ so that the remaining imaginary part is cancelled.  
  
This gives:  
  
$$  
C_p = 30.4129\,\text{pF}  
$$  
  
$$  
C_s = 109.9664\,\text{pF}  
$$  
  
and:  
  
$$  
Z_{in}(13.56\,\text{MHz}) = 15.0000 + j0.0000\,\Omega  
$$  
  
---  
  
## 7. Power calculation  
  
The script calculates real power using the university-style cosine formula:  
  
$$  
P = V_{rms}I_{rms}\cos(\varphi)  
$$  
  
where:  
  
$$  
\varphi = \angle V - \angle I  
$$  
  
In code:  
  
```matlab  
phaseDifference = angle(voltageRms) - angle(currentRms);  
realPower = abs(voltageRms) .* abs(currentRms) .* cos(phaseDifference);  
```  
  
The script also calculates coil-loss power:  
  
$$  
P = |I_{coil}|^2R_s  
$$  
  
These two methods agree because the capacitors are ideal and do not consume real power.  
  
---  
  
## 8. Loaded Q estimation  
  
The script estimates loaded Q from the antenna real-power response:  
  
$$  
Q_{loaded} = \frac{f_{peak}}{f_2 - f_1}  
$$  
  
where $f_1$ and $f_2$ are the half-power frequencies.  
  
The function is:  
  
```matlab  
estimate_quality_factor_from_power_response(frequency, power, expectedResonanceFrequency)  
```  
  
For the analytic capacitors, the result is:  
  
$$  
Q_{loaded} \approx 9.9751  
$$  
  
which validates the target $Q=10$.  
  
---  
  
## 9. E24 production mapping  
  
The function:  
  
```matlab  
map_capacitance_to_E24(capacitance)  
```  
  
maps calculated capacitances to nearest E24 values.  
  
Results:  
  
| Capacitor |  Calculated | Nearest E24 |    Error |
| --------- | ----------: | ----------: | -------: |
| $C_p$     |  30.4129 pF |     30.0 pF | -1.3575% |
| $C_s$     | 109.9664 pF |    110.0 pF |  0.0305% |
  
The script then recomputes impedance, power, and Q using the rounded values.  
  
---  
  
## 10. Plots  
  
The script generates six plots:  
  
1. antenna real power response,  
2. antenna real power response in dBm,  
3. antenna coil current response,  
4. bare antenna impedance vs matched input impedance,  
5. real and imaginary matched input impedance,  
6. analytic vs E24 matched power response.  
  
These plots are exported to `plots/` when `EXPORT_PLOTS = true`.  
  
---  
  
## 11. Notes on model scope  
  
The model is a lumped-element equivalent circuit. It is useful for NFC-band reasoning and first-order matching design, but a production design would still require measurement and tuning in the final mechanical environment.  
  
Practical factors not fully captured by this ideal model include:  
  
- capacitor ESR and tolerance,  
- NFC IC output impedance,  
- EMC filter parasitics,  
- ferrite material,  
- nearby metal,  
- enclosure effects,  
- PCB parasitics,  
- differential-output implementation details.