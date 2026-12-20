# Solar PV Performance Enhancement Using Adaptive Incremental Conductance MPPT

**MATLAB | Simulink | Simscape Electrical | Power Electronics | Renewable Energy**

![MATLAB](https://img.shields.io/badge/MATLAB-Simulation-orange)
![Simulink](https://img.shields.io/badge/Simulink-System_Modeling-blue)
![Domain](https://img.shields.io/badge/Domain-Power_Electronics-green)
![Status](https://img.shields.io/badge/Status-Simulation_Completed-brightgreen)

## 1. Project Overview

This project focuses on enhancing the performance of solar photovoltaic (PV) systems using an Adaptive Incremental Conductance (AIC) Maximum Power Point Tracking (MPPT) algorithm integrated with a DC-DC Boost Converter.

The proposed adaptive algorithm is compared with the conventional Perturb and Observe (P&O) algorithm to evaluate maximum power point tracking, efficiency response and overall system performance.

The system is developed and simulated using MATLAB/Simulink and Simscape Electrical.

## 2. Key Achievements

| Performance Metric | Conventional P&O | Adaptive INC |
|---|---:|---:|
| Final MPPT Efficiency | 97% | **98.5%** |
| Final Overall Efficiency | 90.7% | **92.3%** |
| MPPT Efficiency Improvement | Baseline | **+1.5 percentage points** |
| Overall Efficiency Improvement | Baseline | **+1.6 percentage points** |

The values are approximate readings obtained from actual simulation scope waveforms near the end of the 1-second simulation.

## 3. Project Objectives

- Extract maximum available power from solar PV panels.
- Implement conventional and adaptive MPPT algorithms.
- Improve maximum power point tracking response.
- Reduce steady-state oscillations.
- Implement adaptive duty-cycle adjustment.
- Reduce measurement noise using digital low-pass filtering.
- Evaluate MPPT and overall system efficiency.
- Compare conventional P&O and Adaptive INC performance.

## 4. System Architecture

```mermaid
flowchart TD
    A[Solar PV Panel] --> B[DC-DC Boost Converter]
    B --> C[DC Load]
    A --> D[Voltage and Current Sensors]
    D --> E[Signal Processing and Filtering]
    E --> F[MPPT Controller]
    F --> G[PWM Generator]
    G --> B
```

The voltage and current sensors measure the solar PV operating conditions.

The MPPT controller processes the measured signals and generates an appropriate duty cycle. The PWM generator controls the MOSFET switching operation of the boost converter.

## 5. Complete Simulink Model

![Adaptive INC Simulink Model](Adaptive_INC_Model.png)

The simulation model integrates:

- Solar photovoltaic source
- Voltage sensor
- Current sensor
- DC-DC boost converter
- MATLAB Function block
- Digital low-pass filter
- PWM generator
- MOSFET switching circuit
- Resistive load
- Efficiency measurement blocks

## 6. Technical Specifications

| Parameter | Value |
|---|---|
| Converter Topology | DC-DC Boost Converter |
| Inductance | 1 mH |
| Capacitance | 470 µF |
| Load Resistance | 10 Ω |
| Initial Duty Cycle | 0.5 |
| Minimum Duty Cycle | 0.1 |
| Maximum Duty Cycle | 0.9 |
| Minimum Adaptive Step Size | 0.001 |
| Maximum Adaptive Step Size | 0.02 |
| Adaptive Gain | 0.05 |
| Simulation Duration | 1 second |
| Control Method | PWM |
| Simulation Platform | MATLAB/Simulink |

## 7. Conventional Perturb and Observe Algorithm

The Perturb and Observe algorithm periodically perturbs the operating point of the solar PV panel and observes the corresponding change in power.

The direction of the next perturbation is determined using the measured changes in voltage and power.

### Working Principle

1. Measure PV voltage and current.
2. Calculate instantaneous PV power.
3. Calculate the change in power and voltage.
4. Determine the direction of the duty-cycle adjustment.
5. Apply the updated duty cycle to the PWM generator.
6. Repeat the process continuously.

### P&O MATLAB Function Code

![PO Algorithm Part 1](P%26O%20Algorithm%20code1.png)

![PO Algorithm Part 2](P%26O%20Algorithm%20code2.png)

### Limitations

- Fixed perturbation step size.
- Possible oscillations around the maximum power point.
- Trade-off between tracking speed and steady-state stability.
- Potential tracking errors during rapid irradiance variations.

## 8. Adaptive Incremental Conductance Algorithm

The Adaptive Incremental Conductance algorithm determines the position of the solar PV operating point using the relationship between voltage, current and power.

The PV output power is expressed as:

$$P = VI$$

Differentiating with respect to voltage:

$$\frac{dP}{dV}=I+V\frac{dI}{dV}$$

At the maximum power point:

$$\frac{dP}{dV}=0$$

Therefore:

$$\frac{dI}{dV}=-\frac{I}{V}$$

### Operating Conditions

| Condition | Operating Region |
|---|---|
| dP/dV > 0 | Left of maximum power point |
| dP/dV = 0 | At maximum power point |
| dP/dV < 0 | Right of maximum power point |

### Adaptive Step-Size Control

Unlike conventional P&O, the proposed algorithm dynamically adjusts the perturbation step size.

- Larger step size when operating far from the maximum power point.
- Smaller step size when approaching the maximum power point.
- Duty-cycle limiting between 0.1 and 0.9.
- Startup protection against invalid calculations.
- Voltage and current tolerance handling.

### Adaptive INC MATLAB Function Code

![Adaptive INC Code Part 1](AIC_Code_1.png)

![Adaptive INC Code Part 2](AIC_Code_2.png)

## 9. Digital Low-Pass Filter

A digital low-pass filter is incorporated into the proposed model to reduce high-frequency measurement noise.

### Purpose

- Improve measured signal quality.
- Reduce unwanted high-frequency components.
- Support stable MPPT calculations.
- Improve controller response to measured signals.

![Digital Low Pass Filter Parameters](LPF_Parameters.png)

## 10. Solar Irradiance Profile

The solar irradiance profile represents the input conditions applied to the photovoltaic system during simulation.

![Solar Irradiance Profile](Solar_Irradiance.png)

## 11. Adaptive INC Simulation Results

### 11.1 Duty-Cycle Response

The duty cycle is dynamically adjusted by the adaptive MPPT controller according to the PV operating conditions.

![Adaptive Duty Cycle](Duty_Cycle.png)

### 11.2 Solar PV Power

The waveform represents the electrical power extracted from the solar photovoltaic source.

![Adaptive INC PV Power](AIC_PV_Power.png)

### 11.3 DC-DC Boost Converter Output Voltage

The waveform represents the output voltage response of the boost converter.

![Output Voltage](Output_Voltage.png)

### 11.4 Converter Output Power

The waveform represents the electrical power delivered to the load.

![Output Power](Output_Power.png)

### 11.5 Adaptive INC MPPT Efficiency

![Adaptive INC MPPT Efficiency](MPPT_Efficiency.png)

**Observed final MPPT efficiency: Approximately 98.5%.**

The displayed efficiency waveform shows a rapid initial rise and relatively small deviations during the later simulation period.

### 11.6 Adaptive INC Overall System Efficiency

![Adaptive INC Overall Efficiency](System_Efficiency.png)

**Observed final overall efficiency: Approximately 92.3%.**

## 12. Conventional P&O Simulation Results

### 12.1 P&O Solar PV Power

![Conventional PO PV Power](PO_PV_Power.png)

### 12.2 P&O MPPT Efficiency

![Conventional PO MPPT Efficiency](P%26O%20MPPT%20efficiency.png)

**Observed final MPPT efficiency: Approximately 97%.**

### 12.3 P&O Overall System Efficiency

![Conventional PO Overall Efficiency](P%26O%20Overall%20efficiency.png)

**Observed final overall efficiency: Approximately 90.7%.**

## 13. Comparative Efficiency Analysis

The efficiency performance of both algorithms is evaluated using the actual MATLAB/Simulink scope waveforms.

### Numerical Comparison

| Performance Parameter | Conventional P&O | Adaptive INC | Improvement |
|---|---:|---:|---:|
| Final MPPT Efficiency | 97% | **98.5%** | +1.5 pp |
| Final Overall Efficiency | 90.7% | **92.3%** | +1.6 pp |
| MPPT Efficiency at 0.4 s | 94.4% | **97.1%** | +2.7 pp |
| Overall Efficiency at 0.4 s | 88% | **90.5%** | +2.5 pp |

pp = percentage points.

All values are approximate readings obtained from the displayed simulation waveforms.

### MPPT Efficiency Comparison

| Conventional P&O | Adaptive INC |
|---|---|
| ![PO MPPT Efficiency](P%26O%20MPPT%20efficiency.png) | ![AIC MPPT Efficiency](MPPT_Efficiency.png) |
| **97%** | **98.5%** |

### Overall System Efficiency Comparison

| Conventional P&O | Adaptive INC |
|---|---|
| ![PO Overall Efficiency](P%26O%20Overall%20efficiency.png) | ![AIC Overall Efficiency](System_Efficiency.png) |
| **90.7%** | **92.3%** |

## 14. Technical Performance Comparison

| Parameter | Conventional P&O | Adaptive INC |
|---|---|---|
| Tracking Principle | Power and voltage variation | Incremental conductance |
| Perturbation Step Size | Fixed | Adaptive |
| Efficiency Response | Relatively slower | Relatively faster |
| Efficiency Deviations | More noticeable | Smaller |
| Dynamic Response | Conventional | Improved in displayed simulation |
| Computational Complexity | Low | Moderate |
| Final MPPT Efficiency | 97% | 98.5% |
| Final Overall Efficiency | 90.7% | 92.3% |

## 15. Efficiency Calculations

### MPPT Efficiency

$$\eta_{MPPT}=\frac{P_{PV}}{P_{MPP}}\times100$$

Where:

- P_PV = Extracted photovoltaic power
- P_MPP = Maximum available photovoltaic power

For dynamic energy-based evaluation:

$$\eta_{MPPT,dynamic}=\frac{\int P_{PV}(t)dt}{\int P_{MPP}(t)dt}\times100$$

### Converter Efficiency

$$\eta_{converter}=\frac{P_{out}}{P_{in}}\times100$$

Where:

- P_out = Converter output power
- P_in = Converter input power

### Overall System Efficiency

When referenced to the maximum available PV power:

$$\eta_{overall}=\frac{P_{load}}{P_{MPP}}\times100$$

### MPPT Efficiency Improvement

98.5 - 97 = **1.5 percentage points**

### Overall Efficiency Improvement

92.3 - 90.7 = **1.6 percentage points**

The implemented efficiency measurement blocks must be verified against the corresponding definitions before precise quantitative reporting.

## 16. Key Findings

- Adaptive INC achieved approximately 98.5% final MPPT efficiency.
- Conventional P&O achieved approximately 97% final MPPT efficiency.
- The proposed model achieved approximately 92.3% overall system efficiency.
- The conventional model achieved approximately 90.7% overall system efficiency.
- Adaptive INC demonstrated smaller visible efficiency deviations around 0.3 seconds.
- The adaptive model exhibited a faster initial efficiency response in the displayed simulations.
- Adaptive step-size control provides a mechanism for balancing tracking response and operating-point stability.
- Digital low-pass filtering supports improved measurement signal quality.

## 17. Applications

The proposed MPPT control approach can be explored for:

- Residential rooftop solar systems
- Solar battery charging systems
- Renewable energy microgrids
- Solar-powered electric vehicle charging
- Standalone photovoltaic systems
- Solar energy storage systems
- Smart energy management systems

## 18. Repository Contents

| File | Description |
|---|---|
| MPPT_Adaptive_INC.slx | Adaptive Incremental Conductance simulation model |
| MPPT_Conventional_PO.slx | Conventional P&O simulation model |
| Adaptive_INC_Model.png | Complete Simulink model |
| AIC_Code_1.png | Adaptive algorithm code part 1 |
| AIC_Code_2.png | Adaptive algorithm code part 2 |
| Duty_Cycle.png | Duty-cycle response |
| AIC_PV_Power.png | Adaptive PV power waveform |
| Output_Voltage.png | Converter output voltage |
| Output_Power.png | Converter output power |
| MPPT_Efficiency.png | Adaptive MPPT efficiency |
| System_Efficiency.png | Adaptive overall efficiency |
| LPF_Parameters.png | Digital filter parameters |
| Solar_Irradiance.png | Solar irradiance profile |
| P&O Algorithm Screenshots | Conventional algorithm implementation |
| P&O Efficiency Screenshots | Conventional efficiency results |
| README.md | Complete project documentation |

## 19. How to Run the Project

1. Download or clone this GitHub repository.
2. Open MATLAB or MATLAB Online.
3. Ensure Simulink and Simscape Electrical are available.
4. Open the required SLX model.
5. Verify the converter and simulation parameters.
6. Check the required model dependencies.
7. Run the simulation for 1 second.
8. Open the Scope blocks to observe the results.
9. Compare the efficiency waveforms under identical operating conditions.

### Clone Repository

```bash
git clone https://github.com/ahilak122-akh/Solar-MPPT-Boost-Converter.git
```

## 20. Software and Technical Skills

- MATLAB
- Simulink
- Simscape Electrical
- Power Electronics
- DC-DC Converter Design
- Solar Photovoltaic Systems
- Maximum Power Point Tracking
- Digital Signal Filtering
- Control Systems
- PWM Switching
- Efficiency Analysis
- Renewable Energy Systems

## 21. Future Scope

- Hardware implementation using STM32 microcontroller.
- Integration with lithium-ion battery energy storage.
- Real-time IoT-based solar monitoring.
- Integration with intelligent battery management systems.
- Partial shading analysis.
- Testing under varying temperature conditions.
- PCB design for hardware implementation.
- Experimental validation of converter performance.
- Real-time energy management and optimization.

## 22. Conclusion

This project demonstrates the implementation and comparative evaluation of conventional Perturb and Observe and Adaptive Incremental Conductance MPPT algorithms using a DC-DC boost converter in MATLAB/Simulink.

The displayed simulation results indicate that the Adaptive INC model achieved approximately 98.5% final MPPT efficiency and 92.3% final overall efficiency, compared with 97% and 90.7% respectively for the conventional P&O model.

The proposed model demonstrated an improvement of approximately 1.5 percentage points in MPPT efficiency and 1.6 percentage points in overall efficiency.

Adaptive step-size control and digital low-pass filtering provide a foundation for further development of efficient solar energy conversion systems.

## 23. Validation and Limitations

- All numerical results are approximate readings from actual MATLAB/Simulink scope screenshots.
- The reported final efficiency values are not time-averaged efficiency values.
- Exact numerical validation requires exported simulation data.
- Both models must be tested under identical operating conditions for a controlled comparison.
- Filtering and converter configurations must be verified before attributing improvements solely to the MPPT algorithm.
- Hardware implementation and experimental validation remain future work.

## 24. Author

**Ahil**

Bachelor of Engineering - Electrical and Electronics Engineering

Kumaraguru College of Technology

Coimbatore, Tamil Nadu, India.

### Areas of Interest

Power Electronics | Solar Energy | Battery Management Systems | Embedded Systems | Renewable Energy

### GitHub Profile

[Ahil - GitHub](https://github.com/ahilak122-akh)

---

**Project Status:** Simulation Completed | Hardware Validation Planned

**Developed using MATLAB/Simulink for renewable energy and power electronics research and learning.**
