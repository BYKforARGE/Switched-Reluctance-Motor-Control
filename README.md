\# Switched Reluctance Motor (SRM) Speed Control and Analysis



This repository contains a \*\*MATLAB/Simulink\*\* simulation for the closed-loop speed control of a \*\*Switched Reluctance Motor (SRM)\*\*. The project focuses on utilizing hysteresis current control to analyze dynamic performance, torque characteristics, and speed regulation.



\## Key Features

\- \*\*Control Strategy:\*\* Closed-loop speed control with Hysteresis Current Control.

\- \*\*Power Stage:\*\* Asymmetric Bridge Converter.

\- \*\*Feedback System:\*\* Position sensor-based speed and current feedback.

\- \*\*Objective:\*\* Achieving reference speed (200 rad/s) with high steady-state stability.



\## Project Structure

\- `SRM\_Simulation.slx`: The main Simulink model file.

\- `srm64\_60kw.mat`: Data file containing the characteristic motor parameters.

\- `SRM\_Parameters.m`: MATLAB script for initializing simulation variables.

\- `images/`: Folder containing simulation waveforms and the control schematic.



\## Simulation Results



\### 1. Control System Schematic

The advanced SRM control architecture featuring the hysteresis band and position sensor integration.

!\[Control Schematic](images/srm\_schematic.png)



\### 2. Speed Performance

The transient and steady-state response of the motor reaching the reference speed.

!\[Speed Response](images/srm\_speed.png)



\### 3. Electromagnetic Torque Analysis

Analysis of the instantaneous torque produced by the motor and its characteristic torque ripple.

!\[Torque Analysis](images/srm\_torque.png)



\### 4. Phase Currents

Phase currents ($I$) switched by the hysteresis controller, showing the switching logic between phases.

!\[Phase Currents](images/srm\_current.png)



\### 5. Magnetic Flux Variation

The variation of magnetic flux ($\\psi$) during the motor operation, illustrating the magnetic characteristics.

!\[Magnetic Flux](images/srm\_flux.png)



---

\*\*Developed by BYK for ARGE\*\* \*Electrical \& Electronics Engineer | Power Electronics \& Motor Drives Specialist\*

