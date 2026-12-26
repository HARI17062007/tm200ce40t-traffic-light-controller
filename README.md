# Sensor-Actuated Traffic Light Controller (TM200CE40T)

Hybrid state-machine traffic light controller in **EcoStruxure Machine Expert – Basic** combining 10 s max-green caps (`%TM0`, `%TM2`), yellow clearance phases, and dedicated instant-bypass rungs for empty-lane handoffs.

## Status
- **Logic & build**: Simulation-verified (0 errors after splitting bypass branches off timer outputs)
- **Hardware commissioning:** Pending TM200CE40T bench wiring and live sensor tests

## Signal Map
- **State bits**: `%M0` (NS Green), `%M1` (NS Yellow), `%M2` (EW Green), `%M3` (EW Yellow)
- **Inputs**: `%I0.1` (`EW_SENSOR`), `%I0.4` (`NS_SENSOR`)
- **Outputs**: `%Q0.0`–`%Q0.5` (24 V DC sourcing transistor loads)

## Rung Architecture
- **Max-green rungs**: `%TM0` (NS) and `%TM2` (EW) cap green time when opposing traffic is waiting.
- **Instant-bypass rungs**: Dedicated helper rungs cut active green immediately via `S`/`R` coils when the active lane is empty (`NOT` sensor) and opposing demand is present, avoiding parallel-timer compiler errors.
# Sensor-Actuated Traffic Light Controller (TM200CE40T)

## Repository Contents
- `TRAFFIC LIGHT TM200CE40T.smbp` — EcoStruxure Machine Expert – Basic project file
- `RECORDING.mp4` — Simulation walkthrough
- `RUNG 0-4.png`, `RUNG 5-8.png`, `RUNG 9-12.png` — Ladder logic captures
- `DEVICE DESCRIPTION.png`, `DIGITAL INPUTS.png` — Target and input configuration captures
