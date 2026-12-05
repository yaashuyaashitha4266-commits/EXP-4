# EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

| **Name:** | YAASHITHA P| **Reg. No.:** |26002245 |
|---|---|---|---|
| **Date:** |5/12/26 | **Batch / Section:** | 26ODJ102|

---

## AIM

To study the half wave and full wave bridge rectifiers with and without filter and to observe their input and output waveforms using Proteus.

## COMPONENTS AND EQUIPMENT REQUIRED

| S. No. | Components / Equipment |
|:---:|:---|
| 1 | Diodes |
| 2 | Resistor (load) |
| 3 | Capacitors (filter) |
| 4 | Step-down transformer |
| 5 | Voltmeter |
| 6 | Ammeter |
| 7 | Breadboard |
| 8 | CRO |
| 9 | Connecting wires |
| 10 | Simulation software – Proteus Design Suite |

## THEORY

A rectifier changes AC to DC and is an essential part of a power supply. The unique property of a diode, permitting current to flow in only one direction, is utilised in rectifiers.

### Half wave rectifier

Mains supply is applied to the primary of the step-down transformer. All the positive half cycles of the stepped-down AC supply pass through the diode and all the negative half cycles are eliminated. The peak value of the output voltage is less than the peak value of the input voltage by about 0.6 V because of the voltage drop across the diode. For a half wave rectifier, **Vrms = Vm/2** and **Vdc = Vm/π**, where Vrms is the RMS value of the output, Vdc is the average value of the output and Vm is the peak value of the output.

### Full wave bridge rectifier

During the positive half cycle of the secondary voltage, diodes D1 and D3 are forward biased and D2 and D4 are reverse biased, so current flows through the secondary winding, D1, the load resistor and D3. During the negative half cycle, D2 and D4 are forward biased and D1 and D3 are reverse biased, so current flows through the secondary winding, D2, the load resistor and D4. In both half cycles the current through the load resistor is in the same direction. The peak output voltage is less than the peak input voltage by about 1.2 V due to the drop across two diodes. For a full wave bridge rectifier, **Vrms = Vm/√2** and **Vdc = 2Vm/π**.

### Filters

All rectifier outputs contain a considerable amount of ripple in addition to the DC component. To remove the AC components, a filter is connected at the output of the rectifier. Capacitor input, choke input, RC, CRC, LC and CLC filters are commonly used; the capacitor input filter is the simplest and cheapest. A high-value capacitor C is connected in shunt with the load resistor RL. The capacitor charges to the peak voltage when a half cycle appears at the output. After the peak, the capacitor discharges slowly through RL, since the diode is reverse biased by the capacitor voltage. Before the capacitor voltage drops substantially, the next output cycle arrives and the capacitor recharges to the peak.

## PROCEDURE

1. Wire up the half wave rectifier circuit without capacitor after testing all the components.
2. Switch on the mains supply. Observe the transformer secondary voltage waveform and the output voltage waveform across the load resistor simultaneously on the CRO.
3. Connect the capacitor filter across the load and observe the waveforms. Repeat for different capacitor values.
4. Repeat the above steps for the full wave bridge rectifier.
5. Simulate both rectifiers, with and without filter, in Proteus and capture the input and output waveforms on the virtual oscilloscope.

## CIRCUIT DIAGRAMS

### Half wave rectifier without filter

<img width="1280" height="484" alt="WhatsApp Image 2026-12-05 at 8 49 52 PM" src="https://github.com/user-attachments/assets/3e41c55e-cefb-42ec-abd7-012d4bd874a6" />


**Figure 1:** Half wave rectifier without filter

### Half wave rectifier with filter

<img width="1221" height="493" alt="WhatsApp Image 2026-12-05 at 8 50 07 PM" src="https://github.com/user-attachments/assets/e203ecfd-e818-45fa-a3ab-db352dcc1bde" />

**Figure 2:** Half wave rectifier with filter

### Full wave bridge rectifier without filter

<img width="1275" height="384" alt="WhatsApp Image 2026-12-05 at 8 50 45 PM" src="https://github.com/user-attachments/assets/cdf58442-7b76-468d-92a6-d3c175ff8db5" />


**Figure 3:** Full wave bridge rectifier without filter

### Full wave bridge rectifier with filter

<img width="1272" height="553" alt="WhatsApp Image 2026-12-05 at 8 50 58 PM" src="https://github.com/user-attachments/assets/6372a5f7-29ab-4aa7-8d64-c294ddf4af94" />


**Figure 4:** Full wave bridge rectifier with filter

## TABULATION

### HALF WAVE RECTIFIER

<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/d02d9300-9174-4932-bb0e-5680dba2a813" />


### FULL WAVE RECTIFIER

<img width="1280" height="561" alt="image" src="https://github.com/user-attachments/assets/af35cc36-47cc-4789-95dc-49353b8130d1" />



## SIMULATION 


### Half Wave Rectifier without filter(simulation)

<img width="1080" height="545" alt="WhatsApp Image 2026-12-05 at 9 06 58 PM" src="https://github.com/user-attachments/assets/f4369d72-db7d-4fa9-bb95-d74c375cbb1f" />

### Half Wave Rectifier with filter(simulation)

<img width="911" height="540" alt="WhatsApp Image 2026-12-05 at 9 08 10 PM" src="https://github.com/user-attachments/assets/7d272f73-4df0-455d-a5ec-de192213edbd" />

### Full Wave Bridge Rectifier without filter(simulation)

<img width="918" height="523" alt="image" src="https://github.com/user-attachments/assets/86400dce-de70-4926-9ae0-44f6f4ece969" />

### Full Wave Bridge Rectifier with filter(simulation)

<img width="540" height="324" alt="WhatsApp Image 2026-12-05 at 9 15 12 PM" src="https://github.com/user-attachments/assets/6267650b-27d4-4127-8c1a-8acf1b10e2a2" />

## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

### Half wave rectifier without filter – waveform

<img width="540" height="265" alt="WhatsApp Image 2026-12-05 at 9 19 23 PM" src="https://github.com/user-attachments/assets/2b7a2038-0cfe-487a-b655-242ad83e978f" />


**Figure 5:** Proteus waveform – half wave rectifier without filter

### Half wave rectifier with filter – waveform

<img width="972" height="450" alt="WhatsApp Image 2026-12-05 at 9 18 25 PM" src="https://github.com/user-attachments/assets/88570949-1e0b-49f6-b24a-29944f4b0e9f" />


**Figure 6:** Proteus waveform – half wave rectifier with filter

### Full wave bridge rectifier without filter – waveform

<img width="539" height="283" alt="image" src="https://github.com/user-attachments/assets/e1cf320c-5ee5-40d0-8be3-54d5cc2e71a4" />


**Figure 7:** Proteus waveform – full wave bridge rectifier without filter

### Full wave bridge rectifier with filter – waveform

<img width="540" height="291" alt="image" src="https://github.com/user-attachments/assets/c439d8a9-6ded-461e-970f-b37781d8ac39" />


**Figure 8:** Proteus waveform – full wave bridge rectifier with filter

## FORMULAE

### A. Half wave rectifier

- Average (DC) voltage: **Vdc = Vm / π**
- Average (DC) current: **Idc = Im / π**
- RMS voltage: **Vrms = Vm / 2**
- RMS current: **Irms = Im / 2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 1.21**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 40.6 %**
- Form factor: **FF = Vrms / Vdc = 1.57**
- Peak factor: **PF = Vm / Vrms = 2**
- Peak inverse voltage: **PIV = Vm**

### B. Full wave bridge rectifier

- Average (DC) voltage: **Vdc = 2Vm / π**
- Average (DC) current: **Idc = 2Im / π**
- RMS voltage: **Vrms = Vm / √2**
- RMS current: **Irms = Im / √2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 0.482**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 81.2 %**
- Form factor: **FF = Vrms / Vdc = 1.11**
- Peak factor: **PF = Vm / Vrms = √2 = 1.414**
- Peak inverse voltage: **PIV = Vm**

### C. With capacitor filter

- Half wave: **γ = 1 / (2√3 f C RL)**
- Full wave bridge: **γ = 1 / (4√3 f C RL)**

### D. Regulation

- **% Regulation = (VNL − VFL) / VFL × 100**

Vm – peak output voltage; Im – peak load current (Im = Vm / RL); RL – load resistance; f – supply frequency (50 Hz); C – filter capacitance; VNL – no-load voltage; VFL – full-load voltage.

## RESULT

Thus, the input and output waveforms of the half wave and full wave bridge rectifiers with and without filter were observed using Proteus.
