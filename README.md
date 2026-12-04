# EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

| **Name: Sabarathinam S** | | **Reg. No.:26018193** | |
|---|---|---|---|
| **Date:25-11-2026** | | **Batch / Section: 260DJ21** | |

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

<img width="1357" height="645" alt="WhatsApp Image 2026-12-02 at 9 40 16 PM" src="https://github.com/user-attachments/assets/6d18f503-d75b-4b7c-8ad0-3a672f0f411c" />


**Figure 1:** Half wave rectifier without filter

### Half wave rectifier with filter

<img width="1600" height="764" alt="WhatsApp Image 2026-12-02 at 9 38 10 PM" src="https://github.com/user-attachments/assets/ad54d8a2-e10e-4137-ab11-2bc86781d2de" />


**Figure 2:** Half wave rectifier with filter

### Full wave bridge rectifier without filter

<img width="1548" height="678" alt="WhatsApp Image 2026-12-02 at 9 38 16 PM" src="https://github.com/user-attachments/assets/2c2e6b3b-3bb9-4e62-a2d7-3a09a82024b1" />


**Figure 3:** Full wave bridge rectifier without filter

### Full wave bridge rectifier with filter

<img width="1402" height="711" alt="WhatsApp Image 2026-12-02 at 9 38 17 PM" src="https://github.com/user-attachments/assets/8246cefa-0265-40aa-81f6-5ceb67a6493b" />


**Figure 4:** Full wave bridge rectifier with filter

## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

### Half wave rectifier without filter – waveform

<img width="1057" height="512" alt="WhatsApp Image 2026-12-04 at 7 57 02 PM" src="https://github.com/user-attachments/assets/d5070c76-7728-4f50-aad8-b1d180dd730f" />
<img width="1600" height="781" alt="WhatsApp Image 2026-12-04 at 7 56 46 PM" src="https://github.com/user-attachments/assets/ef226ce1-2e35-4d91-a029-6f278b10dcbb" />


**Figure 5:** Proteus waveform – half wave rectifier without filter

### Half wave rectifier with filter – waveform

<img width="868" height="488" alt="WhatsApp Image 2026-12-04 at 7 56 46 PM (1)" src="https://github.com/user-attachments/assets/4e373d45-cb33-4dfd-869d-38660202c5bf" />
<img width="1592" height="760" alt="WhatsApp Image 2026-12-04 at 7 57 02 PM (2)" src="https://github.com/user-attachments/assets/56d3390b-5cb9-40d6-85c4-35cbfe25e143" />
<img width="1473" height="782" alt="WhatsApp Image 2026-12-02 at 9 38 13 PM" src="https://github.com/user-attachments/assets/f3c9aac8-9c05-4e65-be29-3ce3c3e899ce" />

**Figure 6:** Proteus waveform – half wave rectifier with filter

### Full wave bridge rectifier without filter – waveform

<img width="906" height="498" alt="WhatsApp Image 2026-12-04 at 7 57 02 PM (3)" src="https://github.com/user-attachments/assets/36f44d14-afd9-4771-a875-61e975da5ea2" />
<img width="750" height="396" alt="WhatsApp Image 2026-12-04 at 7 57 02 PM (4)" src="https://github.com/user-attachments/assets/bc618fb8-5dbf-4a56-acd0-74d437e3713e" />

**Figure 7:** Proteus waveform – full wave bridge rectifier without filter

### Full wave bridge rectifier with filter – waveform

<img width="905" height="530" alt="WhatsApp Image 2026-12-04 at 7 57 02 PM (1)" src="https://github.com/user-attachments/assets/6585b795-c701-4831-af67-fd9c7e28535e" />
<img width="757" height="406" alt="WhatsApp Image 2026-12-04 at 7 57 02 PM (5)" src="https://github.com/user-attachments/assets/8635120e-ba74-4ea5-8121-06090e5bcc2f" />
<img width="1465" height="891" alt="WhatsApp Image 2026-12-02 at 9 38 19 PM" src="https://github.com/user-attachments/assets/efe4ff84-d028-4284-849c-40428023eee2" />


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
