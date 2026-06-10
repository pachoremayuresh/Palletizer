# MultiBox Palletizer — PLC Software Control

A fully functional software control system for a **MultiBox Palletizer Machine**, developed using structured automation software design patterns.

The palletizer automates the creation of multi-layer pallets — stacking boxes in alternating orientations across two layers of 14 boxes each, with cardboard separation between layers — coordinated across three mechanical units: **Feeder**, **Crane**, and **Pallet**.

## Features
- Custom HMI with full operator control panel
- Modular library architecture (input filtering, signal management, generalized axis & device control)
- Sensor noise filtering with both boolean (cyclic) and real-value (exponential smoothing) modes
- Fault detection, alarm management, and multi-level stop handling (Emergency / Immediate / On-Phase)
- Simulation bridge for sensor inputs and actuator outputs

## Complete Simulation

<!-- Add your GIF here -->
![Simulation Demo](assets/demo.gif)
