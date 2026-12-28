# Sensor-Actuated Traffic Light Controller (TM200CE40T)

Hybrid state-machine traffic light controller in **EcoStruxure Machine Expert – Basic** combining 10 s max-green caps (`%TM0`, `%TM2`), yellow clearance phases, and dedicated instant-bypass rungs for empty-lane handoffs.

## Status
- **Logic & build:** Simulation-verified (`0` errors after splitting bypass branches off timer outputs)
- **Hardware commissioning:** Pending TM200CE40T bench wiring and live sensor tests

## Signal Map
- **State bits:** `%M0` (NS Green), `%M1` (NS Yellow), `%M2` (EW Green), `%M3` (EW Yellow)
- **Inputs:** `%I0.6` (start switch), `%I0.1` (`EW_SENSOR`), `%I0.4` (`NS_SENSOR`)
- **Outputs:** `%Q0.0`–`%Q0.5` (24 V DC sourcing transistor loads)

## Sensor & Timing Behavior

This controller uses two lane-occupancy inputs—`%I0.1` (`EW_SENSOR`) and `%I0.4` (`NS_SENSOR`)—alongside the startup switch (`%I0.6`) so green time adapts instead of running blindly:

- **10 s Max-Green Cap (`%TM0` / `%TM2`):** When a phase is active (for example, `%M0` NS Green) and opposing traffic is waiting (`%I0.1` for EW), the timer counts up to 10 s before forcing a transition out of green. This prevents one street from holding green forever during heavy cross-traffic.
- **Instant Bypass (Empty-Lane Handoff):** Dedicated helper rungs check whether the active lane has no vehicle (`NOT` active sensor) while the opposing lane has demand. When that condition holds, `S`/`R` coils hand off immediately instead of waiting out the full 10 s cap, keeping parallel-timer branches out of the main timer rungs.
- **Clearance:** Transitions out of green go straight into the yellow clearance phase (`%M1` / `%M3`) before granting green (`%M2` / `%M0`) to the opposite direction.

## Rung Architecture
- **Max-green rungs:** `%TM0` (NS) and `%TM2` (EW) cap green time when opposing traffic is waiting.
- **Instant-bypass rungs:** Dedicated helper rungs cut active green immediately via `S`/`R` coils when the active lane is empty (`NOT` sensor) and opposing demand is present, avoiding parallel-timer compiler errors.

## Repository Contents
- `TRAFFIC LIGHT TM200CE40T.smbp` — EcoStruxure Machine Expert – Basic project file
- `RECORDING.mp4` — Simulation walkthrough
- `CIRCUIT LABELLED.png` — Labelled circuit and I/O wiring diagram
- `RUNG 0-4.png`, `RUNG 5-8.png`, `RUNG 9-12.png` — Ladder logic captures
- `DEVICE DESCRIPTION.png`, `DIGITAL INPUTS.png` — Target and input configuration captures
