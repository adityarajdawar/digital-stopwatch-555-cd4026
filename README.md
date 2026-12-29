# 99-Second Digital Stopwatch (NE555P + CD4026BE)

**Project by Adityaraj Dawar**

A discrete two-digit digital stopwatch and counter (00–99) built without a microcontroller. An **NE555P** astable oscillator generates the clock signal, driving two cascaded **CD4026BE** decade counter/7-segment decoder ICs connected directly to dual **FJ5161AH** common-cathode seven-segment LED displays on a custom 4" × 4" single-layer PCB.

![Assembled Hardware PCB](docs/images/hardware-assembled-pcb.jpg)

## Key Specifications

| Parameter | Details |
|---|---|
| **Count Range** | `00` to `99` (two cascaded decade stages) |
| **Clock Generator** | NE555P in astable mode ($R_1 = 68\,\text{k}\Omega$, $R_2 = 68\,\text{k}\Omega$, $C_4 = 10\,\mu\text{F}$) |
| **Clock Period / Frequency** | $T \approx 1.41\,\text{s}$ ($f \approx 0.707\,\text{Hz}$); full 00–99 cycle $\approx 141\,\text{s}$ |
| **Counter / Decoder ICs** | 2 × CD4026BE (Johnson decade counter + built-in 7-segment decoder) |
| **Display** | 2 × FJ5161AH 0.56" red common-cathode 7-segment LED displays |
| **User Controls** | 3 momentary push-buttons: `STOP/START`, `RESET`, `DISPLAY ENABLE` |
| **PCB** | 4" × 4" single-layer manually etched board with 2-pin screw terminal (`VBAT` / `GND`) |

## Architecture & Working Principle

```
[NE555P Astable Clock] --(CLOCK_SIGNAL)--> [U2: CD4026BE (Units)] --(CARRY_SIGNAL)--> [U3: CD4026BE (Tens)]
         ^                                         |                                           |
   SW1 (STOP/START)                          LED1 (FJ5161AH)                             LED2 (FJ5161AH)
                                                   ^                                           ^
                                            SW2 (RESET) & SW3 (DISPLAY ENABLE) ----------------+
```

1. **Clock Generation (`U1` — NE555P):** Configured in astable mode with $R_1 = R_2 = 68\,\text{k}\Omega$ and $C_4 = 10\,\mu\text{F}$, plus a $10\,\text{nF}$ control-voltage bypass capacitor (`C5`) on pin 5 for noise immunity.
2. **Decade Counting & Cascading (`U2`, `U3` — CD4026BE):** Each IC combines a 5-stage Johnson decade counter with a 7-segment decoder, eliminating external BCD-to-7-segment decoders. `U2` counts the units digit (`0`–`9`) and feeds its `CARRY_OUT` (pin 5) into `U3`'s `CLOCK` (pin 1) to increment the tens digit on every rollover.
3. **Display & Control Logic:** Decoded segment outputs (`A`–`G`) directly drive two common-cathode `FJ5161AH` displays. Three push-buttons with $10\,\text{k}\Omega$ pull-up/pull-down resistors control counting, reset, and display blanking.

## Timing Calculation

For an NE555P in astable mode:

$$T = 0.693 \times (R_1 + 2R_2) \times C_4$$

Substituting $R_1 = 68\,\text{k}\Omega$, $R_2 = 68\,\text{k}\Omega$, and $C_4 = 10\,\mu\text{F}$:

$$T = 0.693 \times (68\,\text{k}\Omega + 2 \times 68\,\text{k}\Omega) \times 10\,\mu\text{F} \approx 1.41\,\text{s}$$

$$f = \frac{1}{T} \approx 0.707\,\text{Hz}$$

> **Tip for 1.00 s calibration:** Replace $R_2$ with a $47\,\text{k}\Omega$ resistor (or a $100\,\text{k}\Omega$ trimpot) to tune the clock period to exactly $1.00\,\text{s}$.

## User Controls

| Switch | Function | Default Bias | Behavior When Pressed |
|---|---|---|---|
| **SW1** | `STOP / START` | Pulled high (`VBAT` via $10\,\text{k}\Omega$ `R3`) | Pulls NE555P `RESET` (pin 4) low to pause clock pulses without clearing the count; releasing resumes counting. |
| **SW2** | `RESET` | Pulled low (`GND` via $10\,\text{k}\Omega$ `R4`) | Pulls `RESET` (pin 15) on both `CD4026BE` ICs high, immediately clearing the display to `00`. |
| **SW3** | `DISPLAY ENABLE` | Pulled low (`GND` via $10\,\text{k}\Omega$ `R5`) | Pulls `DISPLAY_EN_IN` (pin 3) on both `CD4026BE` ICs high to illuminate the 7-segment displays (blank by default to save power). |

## Schematics & PCB

- **555 Clock Generation:** `docs/images/schematic-555-clock.png`
- **Counter & Display Schematic:** `docs/images/schematic-counter-display.png`
- **Power Input:** `docs/images/schematic-power-supply.png`
- **PCB Layout (4" × 4"):** `docs/images/pcb-layout.png`
- **Fabricated Hardware:** `docs/images/hardware-etched-pcb.jpg` & `docs/images/hardware-assembled-pcb.jpg`

For component-level details, net descriptions, and PCB partitioning notes, see [docs/circuit_and_design.md](docs/circuit_and_design.md).

## Bill of Materials

Full BOM in [docs/bom.csv](docs/bom.csv):

| Qty | Component | Function |
|---:|---|---|
| 1 | NE555P Timer IC | Astable clock generator |
| 2 | CD4026BE Counter/Decoder IC | Units & tens decade counter + 7-segment decoder |
| 2 | FJ5161AH 0.56" 7-Segment Display | Common-cathode red LED numerical displays |
| 2 | 68 kΩ Resistor | 555 astable timing network (`R1`, `R2`) |
| 3 | 10 kΩ Resistor | Pull-up / pull-down bias for switches (`R3`–`R5`) |
| 1 | 10 µF Capacitor | Main 555 timing capacitor (`C4`) |
| 3 | 100 nF Capacitor | Local IC supply decoupling (`C1`–`C3`) |
| 1 | 10 nF Capacitor | 555 `CONT` pin filtering (`C5`) |
| 3 | Momentary Push-Button Switch | `STOP/START`, `RESET`, `DISPLAY ENABLE` |
| 1 | 2-Pin Screw Terminal | `VBAT` / `GND` power input (`J1`) |
| 1 | 4" × 4" Copper-Clad PCB | Single-layer etched circuit board |

## References & Datasheets

- Texas Instruments — [NE555P Precision Timer Datasheet](https://www.ti.com/lit/ds/symlink/ne555.pdf)
- Texas Instruments — [CD4026B / CD4033B CMOS Decade Counter/Divider Datasheet](https://www.ti.com/lit/ds/symlink/cd4026b.pdf)
- ZHIHAO — FJ5161AH 0.56" Red Common-Cathode 7-Segment Display Datasheet

---
*Designed and built by Adityaraj Dawar.*
