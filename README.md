# EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

| **Name:** | Jebin Sundar S | **Reg. No.:** | 26019457 |
|---|---|---|---|
| **Date:** | 21-11-2026 | **Batch / Section:** | 260DJ102 |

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

<img width="1600" height="735" alt="WhatsApp Image 2026-12-05 at 9 14 22 PM" src="https://github.com/user-attachments/assets/2464b7f6-3399-46e5-b266-15c73e07275c" />


### Half wave rectifier with filter
<img width="1600" height="451" alt="WhatsApp Image 2026-12-05 at 9 14 22 PM (1)" src="https://github.com/user-attachments/assets/3d748d98-b591-4141-99bd-2ef3a4a82dd2" />

### Full wave bridge rectifier without filter

<img width="1600" height="618" alt="WhatsApp Image 2026-12-05 at 9 22 29 PM (1)" src="https://github.com/user-attachments/assets/6036352d-ebd2-4869-a219-181622cfefcb" />




### Full wave bridge rectifier with filter

<img width="1600" height="564" alt="WhatsApp Image 2026-12-05 at 9 22 30 PM" src="https://github.com/user-attachments/assets/a6a5b874-544a-463d-90e5-d82d7b339ad6" />

## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

### Half wave rectifier without filter – waveform

<img width="1111" height="821" alt="Screenshot 2026-12-05 223019" src="https://github.com/user-attachments/assets/ed1062f8-dbaf-47d9-a9e3-b61438e980ea" />

<img width="1298" height="812" alt="Screenshot 2026-12-05 223035" src="https://github.com/user-attachments/assets/7daad923-1457-4dd2-952b-cdd7ceb3fa38" />



### Half wave rectifier with filter – waveform

<img width="1065" height="842" alt="Screenshot 2026-12-05 223047" src="https://github.com/user-attachments/assets/6ea7d87a-bfd2-4cf3-8050-d3f5e878355a" />

<img width="1297" height="798" alt="Screenshot 2026-12-05 223102" src="https://github.com/user-attachments/assets/a11c6367-6f03-48c0-9120-e62534896049" />



### Full wave bridge rectifier without filter – waveform
<img width="1066" height="825" alt="Screenshot 2026-12-05 223116" src="https://github.com/user-attachments/assets/4cbe2a4c-7f66-47b8-8d4e-41a0bce5677e" />

<img width="1302" height="778" alt="Screenshot 2026-12-05 223140" src="https://github.com/user-attachments/assets/a5a6404c-3284-4f14-bbe3-9487973b07f4" />


### Full wave bridge rectifier with filter – waveform

<img width="1137" height="842" alt="Screenshot 2026-12-05 223155" src="https://github.com/user-attachments/assets/d4d02ad7-be17-4774-8d0c-6b8d1cee3b11" />

<img width="1297" height="810" alt="Screenshot 2026-12-05 223211" src="https://github.com/user-attachments/assets/427b3979-ea95-4150-881a-ebae0bc26c02" />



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
