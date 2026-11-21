# 05 — Industrial Control Board

**Status: Planned**

> Proposal only: field levels, parts, design files and industrial tests are not yet defined or completed.

## Project Overview
Propose a modular controller board for a defined automation task, with field I/O, processing and communications. Application and interface requirements are open.

## Engineering Problem
Industrial interfaces may involve different signal levels, inductive loads, cable noise, grounding conditions and harsh environments. Circuit choices must follow the actual I/O and environmental requirements; a generic design is not universally compatible.

## Design Objectives (Proposed)
- Define application, sensors, actuators, voltage/current levels, timing and environment.
- Document field and logic domains and isolation boundaries where required.
- Provide protection/diagnostics appropriate to selected I/O.
- Specify communication, connector pins, power budget and fail-safe behavior.
- Exclude direct mains switching from initial scope unless specifically defined and reviewed.

## Proposed System Architecture
Field connectors → protection/input conditioning → isolated or non-isolated I/O modules → controller → communications interface. Controller → protected/isolated output drivers → actuator connectors. Isolation and I/O types are TBD.

## Key Components and Functions (Proposed)
| Component class | Function |
| --- | --- |
| Field connectors | Define sensor, actuator, power and communication terminals |
| Input conditioning | Adapts selected field signals to controller-compatible levels |
| Output drivers | Switch/regulate specified loads within rated limits |
| Isolation components (if required) | Separate field and logic domains |
| Controller | Executes specified control and diagnostics |
| Power conversion/protection | Supplies logic and field sections from defined sources |
| Communications interface | Connects to the selected network or host |

No components are selected.

## Design Methodology
1. Create an I/O schedule with levels, loads, timing, fault states and assumptions.
2. Define safety boundaries and whether high-energy interfaces are in scope.
3. Calculate thresholds, output drive, dissipation, protection and power.
4. Select circuits from datasheets and requirements.
5. Capture in KiCad; review isolation, returns, connectors and service access.
6. Run ERC/DRC and prepare a verification matrix.

## Simulation and Verification Plan
Simulate representative filters, drivers and power rails using suitable models. Check load/fault cases by calculation and simulation within component limits. Plan bench tests with current-limited supplies and representative loads after design review. No field deployment or industrial verification is claimed.

## Expected Deliverables
Application brief/I/O schedule; architecture and isolation diagram; KiCad files/calculations/simulations if developed; BOM; verification matrix and evidence if performed.

## Current Status
**Planned.** Application requirements and electrical interfaces remain undefined.

## Challenges and Future Improvements
I/O types, fault behavior, isolation, EMC environment, thermal limits and serviceability are unresolved. Narrow scope to one application before component selection.
