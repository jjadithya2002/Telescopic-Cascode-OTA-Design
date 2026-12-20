# Design and Layout of a Single-Stage Telescopic Cascode OTA

## Project Overview

This project focuses on the transistor-level design, simulation, and physical layout of a single-stage CMOS Telescopic Cascode Operational Transconductance Amplifier (OTA) using Cadence Virtuoso.

The project follows a complete analog IC design workflow, starting from theoretical modelling and hand calculations to circuit implementation, simulation, physical layout, and verification.

## Design Specifications

| Parameter | Value |
|---|---:|
| Technology | CMOS |
| Supply Voltage | 1.8 V |
| Target DC Gain | 85 dB |
| Simulated DC Gain | ~81 dB |
| Gain-Bandwidth Product | 1 MHz |
| Load Capacitance | 40 pF |
| Maximum Current Specification | 100 µA |
| Output Swing | 0.7–1.3 V |
| Tail Current | 62.832 µA |

## Design Methodology

**1. Transistor Sizing and Biasing**
- Performed transistor sizing using the gm/ID methodology.
- Calculated transistor dimensions, bias currents, and operating conditions.
- Established bias voltages to maintain transistor operation in the saturation region.

**2. Circuit Design and Simulation**
- Designed the differential input pair, NMOS cascode transistors, PMOS cascode loads, and tail current source.
- Conducted DC, AC, and transient simulations.
- Evaluated open-loop gain, bandwidth, and slew-rate characteristics.
- Analysed frequency response using Bode plots.

**3. Physical Layout and Verification**
- Developed the physical layout using Cadence Virtuoso.
- Applied symmetry and common-centroid placement techniques for improved device matching.
- Performed Design Rule Check (DRC) and Layout Versus Schematic (LVS) verification.
- Obtained a clean LVS result confirming schematic-to-layout consistency.

## Tools and Technologies

- Cadence Virtuoso
- Analog CMOS Circuit Design
- MOSFET Transistor Sizing
- gm/ID Methodology
- DC, AC and Transient Analysis
- Physical Layout Design
- DRC and LVS Verification

## Key Results

- Achieved approximately 81 dB simulated open-loop gain against an 85 dB target.
- Completed transistor-level design and circuit simulation.
- Developed the physical layout with emphasis on symmetry and matching.
- Successfully completed LVS verification.

## Project Documentation

The complete technical report, including theoretical calculations, circuit design, simulation results, Bode plots, physical layout, and verification, is available below.

📄 **[View Complete Project Report](Telescopic_OTA_Report_Final.pdf)**

## Author

**Jyothiradithya Jayam**

M.Sc. Electromobility-ACES | FAU Erlangen-Nürnberg

Electronics and Communication Engineering | VLSI & Semiconductor Design
