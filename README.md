
# FPGA-Based PWM Generator for Motor Speed Control

## Project Overview

This project focuses on controlling the speed of a DC motor using Pulse Width Modulation (PWM) generated through a Xilinx Spartan-6 FPGA.

The PWM signal is designed using Verilog HDL. By changing the duty cycle through input switches, the average power supplied to the motor can be varied, allowing motor speed control.

## Objectives

- Generate PWM signals using Verilog HDL.
- Control DC motor speed by varying the PWM duty cycle.
- Implement the design on a Spartan-6 FPGA.
- Interface the FPGA with a DC motor using the TB6612FNG motor driver.
- Verify PWM generation through simulation and hardware waveform observation.

## Hardware Components

- Mimas V2 Spartan-6 FPGA Board (XC6SLX9)
- TB6612FNG Motor Driver
- 3–6V DC Motor
- Connecting wires
- Breadboard

## Software and Technologies

- Verilog HDL
- Xilinx ISE Design Suite
- FPGA-based digital design
- PWM (Pulse Width Modulation)

## Working Principle

The FPGA generates a PWM signal using counter-based logic.

Input switches are used to select the required duty cycle. The generated PWM signal is supplied to the TB6612FNG motor driver, which interfaces with the DC motor.

Different duty-cycle settings produce different motor speeds.

| Switch Input | Duty Cycle |
|---|---:|
| 00 | 100% |
| 01 | 75% |
| 10 | 50% |
| 11 | 25% |

A higher duty cycle increases the average power supplied to the motor, while a lower duty cycle reduces it.

## Results and Observations

- PWM generation was implemented using Verilog HDL on the Spartan-6 FPGA.
- Different duty cycles were obtained using the input switches.
- PWM simulation waveforms were observed using the Xilinx ISE testbench.
- Hardware PWM output was observed using a Digital Storage Oscilloscope (DSO).
- The motor driver was used to interface the FPGA with the DC motor.

## Applications

- Robotics
- Industrial automation
- Conveyor systems
- CNC machines
- Motor control applications

## Future Scope

- Closed-loop motor speed control using feedback sensors.
- Wireless monitoring and control using Bluetooth or Wi-Fi.
- Control of multiple motors.
- Integration with IoT-based systems.

## Project Report

The original academic project report, including circuit diagrams, block diagrams, simulation waveforms, RTL views, and hardware implementation details, is available in the repository.

**File:** `PWM_Generator_Project_Report.pdf`

## Academic Details

- **Institution:** Don Bosco Institute of Technology, Mumbai
- **Department:** Electronics and Telecommunication Engineering
- **Semester:** VI
- **Academic Year:** 2025–2026
