# Solar-MPPT-Boost-Converter
Solar PV power optimization using Adaptive Incremental Conductance MPPT and a DC-DC Boost Converter with comparative P&amp;O analysis in MATLAB/Simulink.

# Solar PV MPPT Optimization Using Adaptive Incremental Conductance

## Project Overview

This project focuses on enhancing the performance of solar photovoltaic systems using an Adaptive Incremental Conductance (AIC) Maximum Power Point Tracking algorithm integrated with a DC-DC Boost Converter.

The proposed algorithm is compared with the conventional Perturb and Observe (P&O) method using MATLAB/Simulink.

## Project Objectives

- Extract maximum available power from solar PV panels.
- Implement adaptive step-size MPPT control.
- Reduce steady-state power oscillations.
- Improve maximum power point tracking response.
- Reduce output noise using a digital low-pass filter.
- Compare conventional and adaptive MPPT algorithms.

## System Architecture

Solar PV Panel
        |
Voltage and Current Sensors
        |
MPPT Algorithm
        |
PWM Generation
        |
DC-DC Boost Converter
        |
       Load

## Technical Specifications

| Parameter | Value |
|---|---|
| Converter Type | DC-DC Boost |
| Inductance | 1 mH |
| Capacitance | 470 uF |
| Load Resistance | 10 Ohm |
| Minimum Duty Cycle | 0.1 |
| Maximum Duty Cycle | 0.9 |
| Minimum Adaptive Step | 0.001 |
| Maximum Adaptive Step | 0.02 |
| Adaptive Gain | 0.05 |

## Algorithms Implemented

### 1. Perturb and Observe (P&O)

The conventional MPPT algorithm adjusts the duty cycle based on changes in PV voltage and power to locate the maximum power point.

### 2. Adaptive Incremental Conductance (AIC)

The adaptive algorithm uses changes in PV voltage and current to determine the operating point relative to the maximum power point.

The adaptive step size enables larger adjustments when operating far from the maximum power point and smaller adjustments when approaching it.

## Additional Features

- Adaptive step-size control
- Digital low-pass filtering
- Duty-cycle limiting
- Startup protection
- Real-time voltage and current feedback within simulation
- PWM-based MOSFET switching

## Repository Contents

| File | Description |
|---|---|
| MPPT_Conventional_PO.slx | Conventional P&O simulation model |
| MPPT_Adaptive_INC.slx | Adaptive Incremental Conductance simulation model |

## Simulation Results

The performance of both algorithms is evaluated using:

- PV power output
- Output voltage
- Duty-cycle response
- PWM signals
- Steady-state oscillations

Actual simulation waveforms will be included in the Results section.

## How to Run the Project

1. Download or clone this repository.
2. Open MATLAB.
3. Ensure Simulink and Simscape Electrical are installed.
4. Open either of the provided SLX models.
5. Run the simulation.
6. Observe the voltage, current and power waveforms using the Scope blocks.

## Software and Technologies

- MATLAB
- Simulink
- Simscape Electrical
- Power Electronics
- Solar Photovoltaic Systems
- Control Systems

## Future Scope

- Hardware implementation using STM32 or ESP32
- Integration with battery energy storage systems
- Real-time solar monitoring
- Testing under dynamic irradiance and temperature
- Experimental validation of converter efficiency

## Author

Ahil

Bachelor of Engineering - Electrical and Electronics Engineering

Kumaraguru College of Technology, Coimbatore

## Project Status

Simulation models developed. Comparative performance evaluation and hardware validation are future development activities.
