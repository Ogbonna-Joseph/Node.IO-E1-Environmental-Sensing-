
# Node.IO E1 – IoT Environmental Sensing Board

**PCBMentor | Open Source Hardware Academy**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Hardware](https://img.shields.io/badge/Hardware-Open%20Source-blue)
![MCU](https://img.shields.io/badge/MCU-ESP32--C3-red)
![EDA](https://img.shields.io/badge/EDA-KiCad%2010-purple)
![Version](https://img.shields.io/badge/Version-1.0-orange)

<p align="center">
  <img src="Node.IO%20E1/Images/3D.png" width="700" alt="Node.IO E1 3D PCB Render">
</p>

## Project Overview

Node.IO E1 is an open-source IoT environmental sensing and data acquisition board designed for environmental monitoring, air quality analysis, motion sensing, and local data logging.

The board is built around the ESP32-C3 microcontroller and integrates environmental sensing, a six-axis inertial measurement unit (IMU), wireless communication, microSD card storage, and USB connectivity.

Node.IO E1 was originally developed as a practical hardware design project for the 2026 PCBMentor Hardware Design Bootcamp, where students were introduced to the complete hardware product design process, from system architecture and component selection to schematic design, PCB layout, and manufacturing preparation.

The project is now being made openly available to support practical electronics and hardware engineering education globally.

## Key Features

- ESP32-C3 microcontroller
- Wi-Fi and Bluetooth Low Energy connectivity
- BME688 environmental and gas sensing
- Temperature, humidity, and atmospheric pressure measurement
- Gas resistance measurement for air quality applications
- BMI323 six-axis inertial measurement unit
- Three-axis accelerometer
- Three-axis gyroscope
- MicroSD card interface for local data storage
- USB Type-C connectivity
- USB-to-UART programming and debugging
- Automatic firmware download circuitry
- Regulated 3.3V power supply
- External power input connector
- USB electrostatic discharge (ESD) protection components
- Boot and reset buttons
- GPIO expansion interface
- Four PCB mounting holes
- Open-source KiCad design files

## Major Hardware Components

| Reference | Component | Part Number | Function |
|---|---|---|---|
| U3 | Microcontroller Module | ESP32-C3-MINI-1-N4 | Processing and wireless connectivity |
| U4 | Environmental Sensor | BME688 | Gas, temperature, humidity and pressure sensing |
| IC1 | Inertial Measurement Unit | BMI323 | Six-axis motion sensing |
| U2 | USB-to-UART Converter | CP2102N | Firmware programming and serial communication |
| U1 | Linear Voltage Regulator | LDL1117S33R | 3.3V system voltage regulation |
| D4 | Schottky Diode | 1N5819HW-7 | USB power isolation |
| D1–D3 | ESD Protection Diodes | ESD9B5.0ST5G | USB interface transient protection |
| J3 | MicroSD Card Connector | MEM2085-00-115-00-A | Local data storage |
| J6 | USB Connector | USB Type-C | Power and USB communication |

## Technical Specifications

| Parameter | Specification |
|---|---|
| Microcontroller | ESP32-C3 |
| Processor Architecture | 32-bit RISC-V |
| Flash Memory | 4 MB |
| Wireless Connectivity | 2.4 GHz Wi-Fi and BLE |
| System Operating Voltage | 3.3V |
| Environmental Sensor | BME688 |
| Motion Sensor | BMI323 |
| Motion Sensing | Six-axis |
| Sensor Communication | I2C |
| MicroSD Communication | SPI |
| Programming Interface | UART |
| USB Interface | USB Type-C |
| External Power Input | Two-pin connector |
| PCB Design Software | KiCad 10 |
| Hardware Revision | V1.0 |
| Design Year | 2026 |

## System Architecture

The Node.IO E1 hardware architecture is divided into six major functional blocks.

### 1. Microcontroller and Wireless Communication

The ESP32-C3 serves as the central processing unit of the system, handling sensor communication, data acquisition, processing, storage management, and wireless communication.

Its integrated Wi-Fi and Bluetooth Low Energy capabilities enable the development of connected IoT applications.

### 2. Environmental and Gas Sensing

The BME688 is a multifunctional environmental sensor capable of measuring temperature, humidity, atmospheric pressure, and gas resistance.

The sensor communicates with the microcontroller through the I2C interface and supports the development of environmental monitoring and air quality assessment applications.

### 3. Motion Sensing

The BMI323 is a six-axis inertial measurement unit that integrates a three-axis accelerometer and a three-axis gyroscope.

It enables motion detection, orientation estimation, vibration monitoring, and movement analysis through appropriate firmware.

The sensor communicates with the ESP32-C3 using I2C and provides dedicated interrupt signals.

### 4. Data Storage

The microSD card interface provides local storage for environmental measurements, motion data, system events, and other application-specific information.

Communication between the microcontroller and the microSD card is implemented using the SPI protocol.

### 5. Power Management

The power supply section incorporates a USB power input, an external power connector, a Schottky diode, and the LDL1117S33R linear voltage regulator.

The regulator provides a stable 3.3V supply for the microcontroller, sensors, storage interface, and other system components.

### 6. Programming and Debugging

The CP2102N USB-to-UART converter provides an interface for firmware uploading, serial communication, and embedded software debugging.

The board also incorporates boot and reset buttons alongside an automatic programming circuit.

## Schematic Design

The schematic is organized into functional sections to simplify circuit understanding, design review, debugging, and future hardware modifications.

<p align="center">
  <img src="Node.IO%20E1/Images/sch.png" width="1000" alt="Node.IO E1 Schematic Design">
</p>

The schematic covers:

- Power supply and voltage regulation
- ESP32-C3 microcontroller circuitry
- BME688 environmental sensor
- BMI323 inertial measurement unit
- USB-to-UART communication
- MicroSD card interface
- Programming and debugging circuitry
- GPIO expansion

## PCB Layout

The PCB layout demonstrates the practical integration of multiple electronic subsystems into a single hardware platform.

The design provides practical exposure to component placement, signal routing, power distribution, grounding, decoupling, and design for manufacturing.

<p align="center">
  <img src="Node.IO%20E1/Images/layout.png" width="800" alt="Node.IO E1 PCB Layout">
</p>

## 3D PCB Visualization

<p align="center">
  <img src="Node.IO%20E1/Images/3D.png" width="750" alt="Node.IO E1 3D Visualization">
</p>

The 3D model provides a physical representation of the board, allowing designers to review component arrangement, connector placement, mechanical dimensions, and overall board structure before manufacturing.

## Potential Applications

- IoT environmental monitoring
- Indoor air quality assessment
- Smart home systems
- Smart agriculture
- Wireless sensor networks
- Environmental data logging
- Motion and vibration monitoring
- Weather monitoring stations
- Industrial sensing prototypes
- Embedded systems development
- Engineering education and research

## Educational Background

Node.IO E1 was developed as a practical learning project during the 2026 PCBMentor Hardware Design Bootcamp.

The project provides a structured example of how different electronic components, communication protocols, sensors, and power management circuits can be integrated to develop a complete hardware product.

Learners can study the entire hardware design process and use this board as a foundation for developing more advanced electronics and IoT products.

## Learning Objectives

By studying and recreating this project, learners can develop practical knowledge in:

- Hardware product development
- System architecture design
- Electronic component selection
- Datasheet and reference design interpretation
- ESP32-based hardware design
- Linear voltage regulator design
- Environmental and motion sensor integration
- I2C, SPI, UART, and USB communication
- MicroSD card interfacing
- USB interface protection
- Schematic capture using KiCad
- PCB component placement and signal routing
- Design for manufacturing (DFM)
- Hardware bring-up and testing

## Hardware Design Files

The hardware design files are available for learning, development, prototyping, and further design improvements.

[Access Node.IO E1 Hardware Design Files](./Node.IO%20E1/)

## Getting Started

1. Clone or download this repository.
2. Open the hardware design files using KiCad.
3. Review the system architecture and schematic.
4. Study the component datasheets.
5. Explore the PCB layout and routing techniques.
6. Develop firmware for sensor acquisition and data logging.
7. Modify the design to suit your intended application.

## Design and Validation Notes

This project is provided as an educational hardware reference design.

Before manufacturing or deploying the board, review the schematic, component ratings, USB Type-C configuration, power supply circuitry, and thermal limitations.

The external input voltage range must be validated against the regulator's thermal characteristics, connected components, and actual system current consumption.

Gas sensing and air quality interpretation may require additional calibration, algorithms, and application-specific firmware.

## About PCBMentor

PCBMentor is an Open Source Hardware Academy dedicated to making electronics, PCB design, and hardware engineering education accessible to everyone.

Our mission is to bridge the gap between theoretical knowledge and practical engineering skills through open-source hardware projects, educational resources, technical training, and community-driven learning.

We believe that access to quality hardware engineering education should not be limited by financial or geographical barriers.

## Contributing

Contributions from students, engineers, developers, researchers, and hardware enthusiasts are welcome.

You can contribute by:

- Improving the hardware design
- Developing firmware
- Creating additional documentation
- Reporting design issues
- Developing new applications
- Sharing your hardware implementation
- Submitting pull requests

## License

Copyright (c) 2026 Joseph Ogbonna | PCBMentor

This project is licensed under the MIT License.

You are free to use, modify, and distribute the design files for educational, personal, and commercial purposes, subject to the license terms.

See the [LICENSE](LICENSE) file for full details.

## Support PCBMentor

If you find this project valuable:

- Star this repository
- Share it with other engineers and students
- Contribute to the project
- Support open-source hardware education

Together, we can build a global community of skilled hardware engineers and make practical engineering education accessible to everyone.

---

**Designed by [Joseph Ogbonna](https://github.com/Ogbonna-Joseph)**

**PCBMentor – Open Hardware Academy**

*Learn. Design. Build. Share.*
