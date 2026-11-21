# Electrical Design Standards and Review Checklist

These working practices support project consistency. They do not replace applicable safety requirements, manufacturer datasheets or fabrication-house capabilities. Set project-specific requirements first and record assumptions and review decisions.

## 1. Schematic Readability

- Organize sheets by function and show signal, power and interface flow clearly.
- Use descriptive net names, connector pin numbers, units, reference designators and readable values.
- Identify supply rails, ground references, test points, external interfaces and optional components.
- Make connector pinouts and polarity explicit; annotate intentionally unconnected pins.
- Run KiCad ERC and review every violation. ERC finds common electrical-consistency issues; it does not prove that a circuit functions.

## 2. Component Selection and Datasheet Verification

- Select parts from documented requirements, not only nominal values or availability.
- Check the manufacturer's datasheet and application guidance for operating and absolute-maximum ratings, tolerance, temperature range, package, pinout, startup behavior and layout guidance.
- Verify that the exact orderable part matches the symbol, footprint, pin map and BOM.
- Check voltage/current/power derating, thermal conditions, fault behavior and interface compatibility across expected cases.
- Record source links, datasheet revision/access date and lifecycle or sourcing concerns. Verify third-party footprints against the package drawing.

## 3. PCB Layout Considerations

- Set constraints from the selected fabrication process and electrical requirements: layer stack, track/space, via, annular ring, edge clearance and any controlled-impedance needs.
- Place connectors and functional blocks to support direct signal paths and service access.
- Keep high-current and fast-switching loops compact; control switch-node area as recommended for the converter.
- Place decoupling near relevant supply pins with short connections to the intended return, following device guidance.
- Plan thermal spreading from calculated dissipation and manufacturer guidance.
- Preserve continuous return paths under signals where practical; avoid routing across plane splits or creating unnecessary return detours.
- Follow module, antenna, differential-pair and high-speed layout rules for the selected parts. Do not claim controlled impedance without stack-up and fabrication assumptions.

## 4. Grounding and Power Distribution

- Treat grounding as a return-current and impedance problem. Identify signal and switching current paths and their returns.
- Do not split analog and digital ground planes by habit. Follow IC guidance and maintain low-impedance return paths.
- If ground regions or isolation boundaries are separated, document why, where connections are made, signal crossings and safety/EMC implications.
- Budget each rail for steady-state and transient current, tolerance, ripple, dropout, fault conditions and thermal dissipation.
- Place sensitive analog returns away from noisy switching/load paths through component placement and routing; review the complete circuit and datasheets.
- Place input filtering/protection with the connector and protected circuit in mind; check ratings against expected faults.

## 5. Signal Integrity and Noise

- Define signal bandwidth, edge rate, source impedance, load and sampling needs before setting filter/routing constraints.
- Keep sensitive, high-impedance or low-level analog paths short and away from switch nodes, clocks and high-current paths.
- Design anti-alias filters from the signal bandwidth and sampling plan; document cutoff assumptions and tolerances.
- Route differential pairs to the selected device's guidance for coupling, spacing, reference plane and length/skew where applicable.
- Consider protection leakage, bias currents, common-mode range, cable pickup and connector/return arrangement for sensors.
- Check that filtering and series impedance preserve settling time, edge rate and interface thresholds.

## 6. Design-Rule Checks and Review

- Configure KiCad rules to match intended fabrication capability and project electrical constraints.
- Run ERC and PCB DRC after meaningful changes and before releasing design artifacts.
- Resolve violations or record a specific, justified exception with reviewer/date. Passing DRC is not proof of functional correctness or manufacturability beyond configured rules.
- Review outline, slots, copper zones, mask, silkscreen, drill, connector orientation and edge clearance in fabrication outputs.
- Keep KiCad project, schematic, board, custom rules and relevant source/library files under version control.

## 7. Simulation and Verification

- State each simulation question, analysis type, initial/boundary conditions, model source/version and known limitations.
- Check calculations independently where practical; examine worst cases or sensitivity, not only a nominal plot.
- Distinguish calculated, simulated and measured values. Simulation does not prove hardware behavior.
- Tie verification methods to requirements. Preserve plots, logs, setup notes and acceptance criteria for completed work.
- Do not mark **Simulated** without setup and results, or **Hardware Verified** without measurement evidence.

## 8. BOM Documentation

- Include reference designators, quantity, description, manufacturer, exact manufacturer part number, package, datasheet link and selection notes.
- Track optional/not-fitted components explicitly and explain their purpose.
- Check symbol/footprint/part consistency and pin numbering before release.
- Note source and access date for price/availability; availability can change and does not qualify a part technically.

## 9. Version Control and Release Records

- Commit source design files, documentation, simulation setups and custom KiCad rules needed to reproduce the work.
- Use focused commit messages; exclude generated/cache files unless needed for reproducibility.
- Record status, revision, assumptions and evidence links in the project README.
- Review diffs for accidental temporary, generated or sensitive files before publishing.
- Tag/archive only when included files and review state are clear. Preserve prior revisions.

## References

- [KiCad Schematic Editor documentation](https://docs.kicad.org/10.0/en/eeschema/eeschema.html) — ERC checks common schematic issues; review violations manually.
- [KiCad PCB Editor documentation](https://docs.kicad.org/master/en/pcbnew/pcbnew.html) — board setup, constraints and DRC.
- [Analog Devices MT-031](https://www.analog.com/media/en/training-seminars/tutorials/MT-031.pdf) — grounding mixed-signal data converters; grounding choices depend on the complete layout and device guidance.
- [Microchip CAN transceiver guidance](https://onlinedocs.microchip.com/oxy/GUID-EE00BF20-2F37-4A8A-B685-B91173F8915D-en-US-14/GUID-036D1B66-9735-414E-B3A7-3567872563D1.html) — transceiver and optional bus-termination example.
