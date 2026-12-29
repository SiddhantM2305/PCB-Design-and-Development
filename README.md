
# Custom ESP32-S3 SMD PCB Design and Development

A custom two-layer Surface Mount Device (SMD) Printed Circuit Board designed around the ESP32-S3-WROOM module, covering circuit design, component selection, schematic development, PCB layout, routing, verification and manufacturing preparation.

## Overview

This project focuses on the design and development of a custom ESP32-S3-based PCB rather than relying on a commercially available development board.

The board integrates the essential hardware infrastructure required to power, program, reset, test and interface with the ESP32-S3 module.

The design process covers the complete PCB development workflow, from initial circuit understanding and schematic capture to component footprint assignment, PCB routing, design verification and manufacturing preview.

## Hardware Architecture

The PCB incorporates the following functional sections:

- **Microcontroller:** ESP32-S3-WROOM module.
- **USB Interface:** USB Type-C connector for power and communication.
- **Power Supply:** AMS1117-3.3 linear voltage regulator for 5 V to 3.3 V conversion.
- **USB Protection:** TVS protection components and input power-path diode.
- **Reset Circuit:** Dedicated reset switch with RC network.
- **Boot Circuit:** GPIO0-based boot control switch.
- **GPIO Expansion:** External GPIO connections for peripheral interfacing.
- **Indicator Circuitry:** 3.3 V power indicator and ESP32 test LED.
- **Decoupling:** Multiple capacitor values for supply filtering and power stability.

## Design Specifications

| Parameter | Description |
|---|---|
| Controller | ESP32-S3-WROOM |
| PCB Type | Two-layer PCB |
| Component Technology | SMD |
| Input Interface | USB Type-C |
| Input Supply | 5 V |
| Regulated Output | 3.3 V |
| Voltage Regulator | AMS1117-3.3 |
| Passive Component Package | 0603 |
| Design Tools | KiCad / eSim ecosystem |
| Verification | ERC and DRC |

## PCB Design Workflow

### 1. Circuit Understanding and Component Selection

- Analysed the ESP32-S3 hardware requirements.
- Identified power, USB, reset, boot and GPIO interfaces.
- Selected electronic components based on electrical requirements and availability.
- Conducted a component market survey at Lamington Road.
- Selected practical SMD footprints, including 0603 passive components.

### 2. Schematic Development

Developed the complete circuit schematic with the following functional blocks:

- USB Type-C interface.
- USB protection circuitry.
- 5 V to 3.3 V voltage regulation.
- ESP32-S3 module connections.
- Reset and boot circuitry.
- GPIO expansion.
- LED indicators and decoupling capacitors.

### 3. PCB Layout and Component Placement

Designed a two-layer PCB with considerations for:

- Component orientation and accessibility.
- Power supply placement.
- Decoupling capacitor positioning.
- USB connector accessibility.
- Reset and boot switch placement.
- Signal routing and board dimensions.

### 4. Routing and Grounding

- Implemented top and bottom copper routing.
- Used appropriate trace widths for power and signal connections.
- Minimized unnecessary vias and routing lengths.
- Implemented ground copper polygons.
- Considered clearances and manufacturing constraints.

### 5. Design Verification

Performed design verification using:

**Electrical Rules Check (ERC)**
- Reviewed schematic electrical connections.
- Investigated power-related warnings and connection issues.

**Design Rules Check (DRC)**
- Checked track and pad clearances.
- Verified track widths and via dimensions.
- Checked board-edge clearance.
- Reviewed unconnected nets and copper-zone clearances.

### 6. Manufacturing Preparation

- Generated PCB manufacturing files.
- Prepared Gerber and drill outputs.
- Uploaded manufacturing files to an online PCB fabrication interface.
- Reviewed the manufacturing preview and estimated fabrication cost.

## PCB Design Gallery

The following views document the developed PCB:

### 2D PCB Layout

- Front copper layer.
- Back copper layer.
- Component placement and routing.

### 3D PCB Visualization

- Front-side 3D view.
- Rear-side 3D view.
- Component placement and board structure.

### Manufacturing Preview

- Gerber-based board visualization.
- Fabrication preview and cost estimation.

## Key Design Considerations

The project involved practical engineering decisions regarding:

- SMD component selection and footprint compatibility.
- Power distribution and voltage regulation.
- Decoupling capacitor selection and placement.
- Reset and boot configuration.
- PCB trace width and via selection.
- Ground polygon implementation.
- Silkscreen-based component identification.
- Electrical and manufacturing design constraints.

## Project Documentation

The complete technical report is available in the `docs/` directory.

It contains detailed explanations of the circuit architecture, component selection, schematic development, PCB layout, routing methodology, verification and manufacturing preview.

## Tools and Technologies

- KiCad
- eSim
- Ngspice
- PCB Layout and Routing
- SMD Component Design
- Gerber Generation
- Electronic Rules Verification

## Author

**Siddhant Monde**

Electronics and Telecommunication Engineering  
St. Francis Institute of Technology  
University of Mumbai

- GitHub: [SiddhantM2305](https://github.com/SiddhantM2305)
- LinkedIn: [Siddhant Monde](https://www.linkedin.com/in/siddhant-monde-4a60502b7/)

---

**Project:** Custom ESP32-S3 SMD PCB Design and Development  
**Academic Year:** 2025–26
