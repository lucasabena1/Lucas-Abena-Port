# 04 — Automotive CAN Analyzer

**Status: Planned**

> Proposal only: no vehicle connection, CAN capture, component selection, PCB or hardware test is claimed.

## Project Overview
Propose a tool that interfaces a controller to a CAN bus and displays or logs frames for engineering analysis. Intended use, bit rates and connector must be defined first.

## Engineering Problem
A CAN analyzer needs a controller-side interface, a suitable physical-layer transceiver, connector and host path. Vehicle power and bus transients, grounding, termination and isolation depend on intended use.

## Design Objectives (Proposed)
- Define CAN variant, bit-rate range, connector pinout, host interface and log format.
- Default the initial proposal to receive-only until transmit behavior and safeguards are specified.
- Decide whether isolation is required and how the tool is powered.
- Do not add bus termination by default; make it optional only if the intended topology calls for it.
- Derive protection needs from the selected transceiver and connection environment.

## Proposed System Architecture
CAN connector → bus-side protection → CAN transceiver → MCU/CAN controller → USB/serial host interface → logging/display software. An isolated bus interface and automotive supply input are optional proposal branches, not selected decisions.

## Key Components and Functions (Proposed)
| Component class | Function |
| --- | --- |
| CAN connector | Exposes CAN_H, CAN_L and documented reference/power pins |
| CAN transceiver | Converts logic signals to/from differential bus signaling |
| Bus protection | Addresses specified ESD/transient requirements |
| Isolation (optional) | Separates bus and controller grounds if required |
| MCU/CAN controller | Receives frames and manages configuration/timestamps |
| USB/serial interface | Transfers frames/settings to a host |
| Power stage | Supplies the tool from a defined source; vehicle supply is not assumed |

Exact parts and connector are not selected.

## Design Methodology
1. Define operating mode, CAN type, data rates and connector.
2. Review transceiver datasheet and relevant physical-layer guidance.
3. Establish power, isolation, protection and termination requirements.
4. Design the bus/controller interfaces and label pins/test points.
5. Capture in KiCad; review layout and run ERC/DRC.
6. Plan bench verification with a controlled test setup before any vehicle evaluation.

## Simulation and Verification Plan
Use calculations/models where suitable to review bus loading, termination options and protection limits. Verify frame parsing with documented sample frames or a simulator before live-bus use. Bench-check behavior only after design review; document setup and observations. No automotive test has been performed.

## Expected Deliverables
Interface/mode specification; KiCad files if designed; protection/termination rationale; BOM with datasheets; host logging documentation; bench plan and evidence if tested.

## Current Status
**Planned.** No analyzer hardware or CAN capture results are available.

## Challenges and Future Improvements
Target network, transients, isolation, common-mode range, connector pinout and safe transmit policy remain open. Do not claim vehicle compatibility without verification.
