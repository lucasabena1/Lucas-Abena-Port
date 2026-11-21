# 01 — Thermocouple Conditioner

**Status: Planned**

> Proposal only: no schematic, selected parts, simulation result, fabricated PCB or hardware measurement is claimed.

## Project Overview
Propose a board that conditions a thermocouple signal and provides a digitized temperature measurement. The design will account for cold-junction compensation and the small differential sensor signal.

## Engineering Problem
A thermocouple output depends on the temperature difference between its measurement and reference junctions. Measurement therefore requires a defined thermocouple type/range, a cold-junction temperature measurement, noise-aware conditioning and a documented conversion method.

## Design Objectives (Proposed)
- Define thermocouple type, range, accuracy target, update rate and environment before selecting parts.
- Compare an integrated thermocouple front end with a discrete amplifier/ADC approach.
- Create an error budget covering sensor, cold junction, analog front end, reference and conversion.
- Specify sensor, supply and digital-interface connectors.

## Proposed System Architecture
Thermocouple connector → protection/filter → low-noise differential front end or thermocouple AFE → ADC → MCU/host interface. A temperature sensor near the thermocouple terminals would provide the cold-junction measurement. Exact architecture is undecided.

## Key Components and Functions (Proposed)
| Component class | Function |
| --- | --- |
| Thermocouple connector | Defined sensor connection and polarity |
| Protection/filter network | Limits disturbances and unwanted input noise |
| Differential front end / AFE and ADC | Amplifies or digitizes the low-level signal |
| Cold-junction sensor | Measures terminal-block temperature |
| MCU/host interface | Applies conversion and communicates results |
| Power regulation/decoupling | Supplies sections within device requirements |

No manufacturer part numbers are selected.

## Design Methodology
1. Specify measurement requirements and assumptions.
2. Review sensor, AFE, ADC and cold-junction sensor datasheets.
3. Compare architectures; calculate gain, input range, resolution and an error budget.
4. Capture the schematic in KiCad and review input routing, connector pinout and protection.
5. Simulate suitable analog stages and filters in LTspice.
6. Review ERC/DRC and document limitations before changing status.

## Simulation and Verification Plan
Simulate defined input levels, filter response, amplifier headroom and relevant noise contributors. Document model source, assumptions and operating conditions. Hardware accuracy, calibration and environmental tests remain future work and require evidence.

## Expected Deliverables
Requirements/error-budget note; KiCad schematic and PCB source if designed; LTspice files/results if simulated; BOM with verified part numbers and datasheets; verification plan and evidence.

## Current Status
**Planned.** This brief is the current deliverable; no design or simulation is represented as complete.

## Challenges and Future Improvements
Cold-junction sensor placement, connector/lead effects, low-level noise, fault handling, linearization and calibration may constrain accuracy. Set measurable requirements before choosing an AFE.
