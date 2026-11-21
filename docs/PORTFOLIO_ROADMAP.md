# Portfolio Roadmap

**Status: Proposed plan — no calendar dates set**

This roadmap reconstructs the simulation-first PCB portfolio plan discussed in earlier chats. The earlier plan suggested a ten-week sequence for six projects. Treat the timing as a planning option, not a deadline or a claim that any project is complete. The current project names and scopes in the repository take precedence over older brainstorm wording.

## Portfolio Goals

- Build engineering visibility by sharing documented design work on X and GitHub.
- Work without relying on physical PCB fabrication.
- Show requirements, calculations, KiCad design files, design-rule review and suitable LTspice simulations.
- Use real design and simulation evidence. A CAD view is a design visualization, not a fabricated or tested board.
- Keep all project status labels evidence-based.

## Proposed Ten-Week Sequence

| Timing | Project | Suggested milestone |
| --- | --- | --- |
| Weeks 1–2 | [Thermocouple conditioner](../01-thermocouple-conditioner/README.md) | Week 1: requirements, architecture and initial schematic. Week 2: review and document the design package, calculations and any completed simulation. |
| Week 3 | [ESP32 development board](../02-esp32-development-board/README.md) | Define the exact device and interfaces, then document the schematic/layout work and verification evidence completed. |
| Weeks 4–5 | [Data acquisition system](../03-data-acquisition-system/README.md) | Week 4: channel requirements and architecture. Week 5: design review and document calculations/simulations. |
| Weeks 6–7 | [Automotive CAN analyzer](../04-automotive-can-analyzer/README.md) | Week 6: operating mode, interface requirements and schematic. Week 7: review the design and document verification evidence. |
| Weeks 8–9 | [Industrial control board](../05-industrial-control-board/README.md) | Week 8: define the application and I/O schedule. Week 9: document the design and review evidence. |
| Week 10 | [MPPT solar controller](../06-mppt-solar-controller/README.md) | Define PV and output requirements, document the proposed power architecture, and review the portfolio for consistency. |

This sequence adapts older chat milestones such as “completed” to mean a documented design milestone, not a manufactured or hardware-tested project. The data-acquisition channel count, industrial application, parts, ratings and technical acceptance criteria remain open until requirements are written.

## Suggested Evidence Package per Project

Choose only what applies to the project and what has actually been completed:

- Requirements, constraints and assumptions with sources.
- Block diagram, calculations and architecture decisions.
- KiCad schematic and PCB files, when designed.
- ERC/DRC results with unresolved issues explained.
- LTspice model, setup and plots when a suitable simulation has been run.
- BOM with verified manufacturer part numbers and datasheets after selecting parts.
- CAD views clearly identified as design previews, not physical boards.
- Verification plan and separate records for simulated and measured results.

## Sharing Progress

A project can be shared as a small series of posts: the problem and requirements, architecture choices, a schematic or layout decision, a calculation or simulation, and a concise review of limitations and next steps. Publish only actual project artifacts. Label proposed, designed, simulated and hardware-verified work using the status rules in the [portfolio README](../README.md).

## Status Discipline

All six project briefs currently remain **Planned**. A schedule entry, README, CAD preview or proposed test plan does not by itself change a project's status. Use the evidence criteria in [Design Standards](DESIGN_STANDARDS.md) and the [project template](PROJECT_TEMPLATE.md) before advancing a label.
