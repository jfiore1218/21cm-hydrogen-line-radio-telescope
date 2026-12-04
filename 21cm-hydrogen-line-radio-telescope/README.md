# Motorized 21 cm Hydrogen-Line Radio Telescope

An interdisciplinary student engineering project to design, build, and test a motorized radio telescope for observing neutral hydrogen emission near 1420.405 MHz.

> **Project status:** Initial research and design  
> **Planned construction:** Summer 2027  
> **Team:** Electrical Engineering (UIC), Astrophysics (UIUC), and Mechanical Engineering

## Project overview

The team is exploring the design of a parabolic radio telescope with a suitable 21 cm feed, low-noise receiver chain, software-defined radio (SDR), and motorized azimuth/elevation mount.

The goal is to develop a working instrument and, if sensitivity and observing conditions permit, collect and analyze hydrogen-line measurements from the Milky Way.

## Team

- Jack Fiore — Electrical Engineering, UIC
- Dev — Mechanical Engineering
- Saif — Astrophysics, UIUC

## Objectives

- Research radio astronomy and 21 cm hydrogen-line observing.
- Select and characterize a suitable parabolic reflector.
- Design or adapt a feed antenna for approximately 1420.405 MHz.
- Develop the receiver chain, including amplification, filtering, and SDR.
- Design and build a stable, motorized mount.
- Implement pointing, data acquisition, calibration, and analysis software.
- Document tests, limitations, and observational results.

## Project phases

| Phase | Planned timing | Status |
|---|---|---|
| Research and preliminary design | Winter 2026–Spring 2027 | In progress |
| Construction and integration | May–July 2027 | Planned |
| Testing and calibration | July–August 2027 | Planned |
| Observations and final documentation | By August 20, 2027 | Planned |

Dates and milestones may change as the design develops.

## Repository structure

- `research/` — background, literature, requirements, and references
- `mechanical/` — reflector, feed supports, mount, CAD, and drawings
- `electrical/` — feed design, RF chain, schematics, PCB files, and parts
- `software/` — SDR, control, acquisition, and analysis code
- `testing/` — test plans, calibration, measurements, and results
- `media/` — project photos, diagrams, and demonstrations
- `planning/` — schedule, meeting notes, decisions, and budget

## Important technical note

The 21 cm hydrogen line is a weak radio signal. Successful detection depends on the complete system: reflector efficiency, feed illumination, receiver noise, frequency stability, calibration, integration time, and radio-frequency interference. A detection is a project goal, not a result being claimed at this stage.

## How to contribute

1. Discuss major design decisions with the team before changing shared specifications.
2. Use descriptive filenames and commit messages.
3. Record assumptions, units, sources, and revision dates in calculations.
4. Do not upload passwords, API keys, private personal information, or copyrighted material you do not have permission to share.
5. Keep raw measurements separate from processed data, and document processing steps.

## License

No license has been selected yet. Until the team chooses one, assume that reuse of this repository's original content is not granted by default.
