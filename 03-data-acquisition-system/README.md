# 03 — Data Acquisition System

**Status: Planned**

> Proposal only: channel count, components, design files, simulations and measurements remain undecided or incomplete.

## Project Overview
Propose a modular acquisition board that accepts selected sensor signals, conditions them, digitizes them and transfers samples to a host or controller.

## Engineering Problem
Sensors can have different voltage/current ranges, bandwidths and source impedances. The analog front end, ADC, sampling plan, protection and communication interface must follow defined requirements.

## Design Objectives (Proposed)
- Specify sensor types, channel count, ranges, bandwidth, sample rate, resolution and accuracy target.
- Define input protection and single-ended or differential measurement needs.
- Establish anti-alias filtering and sampling from the signal bandwidth.
- Plan calibration, fault detection and data transfer.

## Proposed System Architecture
Sensor connectors → protection → per-channel conditioning/anti-alias filters → multiplexer or ADC channels → controller → defined host link. Reference, clock and power architecture depend on the final requirements.

## Key Components and Functions (Proposed)
| Component class | Function |
| --- | --- |
| Sensor connectors | Documented input pinout and return path |
| Protection network | Limits faults within front-end ratings |
| Signal-conditioning stage | Scales, buffers or level-shifts signals |
| Anti-alias filter | Limits out-of-band energy before sampling |
| ADC / analog multiplexer | Converts or routes analog channels |
| Controller/interface | Manages sampling and transfers data |
| Reference/power circuitry | Supports conversion and device supply requirements |

No sensor, ADC or controller part number is selected.

## Design Methodology
1. Specify channels, input ranges, bandwidths and timing.
2. Calculate gain, loading, ADC code step and filter requirements.
3. Compare simultaneous and multiplexed architectures.
4. Review protection, common-mode limits, reference and grounding guidance.
5. Capture in KiCad; simulate suitable analog stages in LTspice.
6. Document calibration and verification procedures.

## Simulation and Verification Plan
Simulate filter response, gain/headroom, settling and overload recovery for defined inputs. Calculate sampling/aliasing limits and check ADC drive requirements against its datasheet. If hardware becomes available, use a documented stimulus and record calibration/error results; do not infer measurements from simulation.

## Expected Deliverables
Channel specification; architecture and calculations; KiCad/LTspice files and results if completed; BOM; calibration procedure and evidence when performed.

## Current Status
**Planned.** This document describes a possible architecture only.

## Challenges and Future Improvements
Signal types/ranges, simultaneous sampling, resolution, isolation, protection and host format are open questions. Accuracy depends on the complete signal chain, not ADC bit count alone.
