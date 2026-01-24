Switched Reluctance Motor (SRM) Speed Control and Analysis

This repository contains a comprehensive MATLAB/Simulink framework for the closed-loop speed control of a Switched Reluctance Motor (SRM). The project focuses on high-performance torque management and speed regulation using hysteresis current control strategies.


📂 Repository Contents

This repository includes all necessary files for the simulation and analysis of the SRM drive system:

Simulink Model: SRM_Simulation.slx - The core control architecture and motor model.

Parameters: SRM_Parameters.m - Initialization script for simulation variables and controller gains.

Motor Data: srm64_60kw.mat - Detailed characteristic parameters for a 60kW SRM.

Visuals: images/ - High-resolution waveforms and system schematics.


📘 Project Description

The system implements a robust closed-loop speed control for an SRM, targeting high steady-state stability and dynamic response. It utilizes position sensor-based feedback to manage commutation and current regulation.

Key Features:
Control Strategy: Hysteresis Current Control for precise phase current management.

Power Electronics: Asymmetric Bridge Converter topology for independent phase excitation.

Performance Goal: Rapid reaching of reference speed (200 rad/s) with minimized overshoot.


🚀 Technical Methodology Summary

Motor Type: 6/4 Switched Reluctance Motor.

Software: MATLAB/Simulink.

Analysis Type: Dynamic performance analysis, torque ripple evaluation, and magnetic flux variation.

Control Feedback: Position sensor-based speed and current feedback loops.

Purpose: To analyze the electromagnetic and mechanical behavior of SRM drives under varying load conditions.


📈 Simulation Results & Analysis

The following results demonstrate the system's efficiency:

Control System: Advanced architecture featuring hysteresis band integration.

Speed Response: Transient and steady-state performance reaching 200 rad/s.

Torque Analysis: Evaluation of instantaneous torque and characteristic ripple.

Phase Currents: Switching logic visualization via hysteresis controller.


⚙️ Reproducibility

Engineers and researchers can use this repository to:

Validate SRM control algorithms.

Analyze torque characteristics for electric vehicle or industrial applications.

Test different hysteresis band values to optimize switching frequency.


📬 Contact

For professional inquiries or technical collaboration:

Developer: BYKforARGE

Title: Electrical & Electronics Engineer / Power Electronics Engineer

LinkedIn: https://www.linkedin.com/in/mehmet-akif-baykal-29013121a/

Email: mabaykal78@gmail.com





