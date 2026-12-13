
# Free-Space Optical Communication System

## Project Title
Design and Implementation of a Free-Space Optical (FSO) Communication System with Atmospheric Attenuation and Performance Analysis.

## Overview
This project implements a short-range Free-Space Optical Communication System to transmit digital data through an optical beam.

The system uses OOK modulation at the transmitter and a photodiode-based receiver to recover the transmitted data.

The project also investigates the effect of atmospheric attenuation, distance, alignment and noise on communication performance.

## Objectives
- Design an optical transmitter and receiver.
- Implement OOK modulation.
- Model atmospheric attenuation.
- Recover transmitted digital data.
- Calculate Signal-to-Noise Ratio (SNR).
- Evaluate Bit Error Rate (BER).
- Compare simulation and hardware results.

## System Architecture
Digital Data → OOK Modulator → Optical Transmitter → Free-Space Channel → Photodiode → TIA → Comparator → Data Decoder

## Technologies Used
- Python
- NumPy
- SciPy
- Matplotlib
- Arduino IDE
- VS Code
- Git and GitHub

## Hardware Components
- Optical transmitter module
- BPW34 photodiode
- Transimpedance amplifier
- Comparator
- Microcontroller
- Optical mounts and beam stop

## Repository Structure
- docs/       - Project documentation
- simulation/ - Python simulation
- hardware/   - Transmitter and receiver circuits
- tests/      - Simulation tests
- results/    - Graphs and experimental data
- presentation/ - Project PPT

## Performance Parameters
- Received optical power
- Received voltage
- SNR
- BER
- Maximum reliable data rate
- Distance and alignment tolerance

## Expected Outcome
A working short-range optical communication prototype supported by simulation, experimental measurements and performance analysis.

## Team
Add team members and guide details here.

## Safety
Use only a suitable certified low-power optical transmitter. Follow its safety instructions and use an enclosed beam path and beam stop.

## License
MIT License
