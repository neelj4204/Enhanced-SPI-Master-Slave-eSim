# Enhanced 8-Bit SPI Master–Slave Communication System

An eSim 2.5 project that extends an SPI Mode 0 master–slave link with a selectable clock, even-parity checking, and controlled fault injection.

## Features

- SPI Mode 0 operation (CPOL = 0, CPHA = 0).
- Selectable clock periods: 5 ms and 10 ms.
- 8 data bits plus one even-parity bit per protected frame (9 clocked bits).
- MOSI-side fault injection for testing different error patterns.
- A latched `frame_err` indication from the parity checker.
- Simulation-based evaluation using eSim and Ngspice.

## Verification

The supplied test cases include clean frames, single-bit errors, and multi-bit or burst errors. A single even-parity bit detects odd-weight error patterns, but it cannot detect even-weight error patterns. The project tests and documents both detected and missed cases at the two clock settings.

## Project files

Download `SPI_Fault_Injection_and_Error_Detection.zip` from this repository and extract it. The archive contains:

- The eSim project file (`.proj`).
- The KiCad schematic (`.kicad_sch`) and generated netlist (`.net`).
- The Ngspice circuit and simulation output files (`.cir`, `.cir.out`, and `.raw`).
- Simulation plot data and waveform evidence.
- The project report in PDF and editable DOCX formats.

## Open and simulate

1. Install eSim 2.5 with its supported Ngspice setup.
2. Download and extract the project ZIP.
3. Open the `.proj` file in eSim.
4. Review the schematic and simulation files before running the simulation.
5. Refer to the included report for the circuit description, test cases, and results.

## Tools

- eSim 2.5
- Ngspice
- KiCad schematic format

## Notes

This is an academic simulation project. The parity checker provides error detection, not error correction. Even-parity checking does not detect every possible multi-bit error pattern.
