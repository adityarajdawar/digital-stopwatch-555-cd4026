# Circuit & PCB Design Notes

**Author:** Adityaraj Dawar

## 1. Functional Partitioning

The circuit is divided into three schematic blocks sharing a common `VBAT` power rail and `GND` return:

1. **Power Supply (`J1`):** A 2-pin screw terminal feeds `VBAT` and `GND` across the board. Each IC (`U1`, `U2`, `U3`) has a local `100 nF` decoupling capacitor (`C1`, `C2`, `C3`) placed adjacent to its supply pins to suppress switching transients.
2. **555 Clock Generator (`U1`):**
   - `TRIG` (pin 2) and `THRES` (pin 6) are tied together across the `10 uF` timing capacitor (`C4`).
   - `R1` (`68 kOhm`) and `R2` (`68 kOhm`) form the charge/discharge network with `DISCH` (pin 7).
   - `CONT` (pin 5) is bypassed to `GND` through `C5` (`10 nF`).
   - `RESET` (pin 4) is pulled up to `VBAT` through `R3` (`10 kOhm`) and grounded via `SW1` (`STOP/START`) to pause oscillation without losing the current count.
   - `OUT` (pin 3) outputs the `CLOCK_SIGNAL` square wave.
3. **Counter & Display Stage (`U2`, `U3`, `LED1`, `LED2`):**
   - `CLOCK_INHIBIT` (pin 2) on both `CD4026BE` ICs is tied directly to `GND` so counting is enabled on every rising clock edge.
   - `U2` receives `CLOCK_SIGNAL` on pin 1 (`CLOCK`) and routes `CARRY_OUT` (pin 5) to `U3` pin 1 (`CLOCK`).
   - `RESET` (pin 15) on both ICs connects to `RESET_NET`, biased low via `R4` (`10 kOhm`) and pulled to `VBAT` by `SW2`.
   - `DISPLAY_EN_IN` (pin 3) on both ICs connects to `DISPLAY_EN`, biased low via `R5` (`10 kOhm`) and pulled to `VBAT` by `SW3`.
   - Decoded outputs `A`–`G` drive the corresponding pins of `LED1` (units) and `LED2` (tens), whose common-cathode pins (pins 3 and 8) tie directly to `GND`.

## 2. PCB Layout & Hardware Implementation

- **Physical Partitioning:** The 4" × 4" single-layer PCB places the analog NE555P timing block on the left, the two `CD4026BE` counter ICs across the center, the dual `FJ5161AH` displays centered along the lower edge for readability, and the push-buttons and screw terminal around the perimeter.
- **Fabrication:** Manually etched single-layer copper board with through-hole IC sockets, passive components, jumper links where required for single-layer routing, and verified power/ground continuity across all IC supply rails.

## 3. Verification Summary

- Verified reliable cascaded counting from `00` to `99` with an observed clock period matching the calculated $\approx 1.41\,\text{s}$ ($f \approx 0.707\,\text{Hz}$).
- Confirmed independent operation of `STOP/START` (pause/resume without count loss), `RESET` (instant clear to `00`), and `DISPLAY ENABLE` (blanking/illumination toggle).
