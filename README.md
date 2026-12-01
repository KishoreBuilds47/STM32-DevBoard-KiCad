# STM32-DevBoard-KiCad
Designed a custom STM32F103C8T6 development board using KiCad ,featuring power regulation ,reset and boot controls ,SWD programming interface ,and GPIO headers. Completed schematic design ,PCB layout ,ERC and DRC validation

# Custom STM32F103C8T6 Development Board

A custom STM32-based development board designed from scratch using **KiCad**, featuring schematic design, component footprint assignment, PCB layout, and routing.

This project demonstrates a complete PCB development workflow, from circuit design to a routed PCB layout, with a focus on embedded systems hardware design and practical electronics engineering.

---

## 1. Project Overview

The **Custom STM32F103C8T6 Development Board** is a microcontroller development platform built around the STM32F103C8T6 ARM Cortex-M3 microcontroller.

The board is designed to provide essential hardware interfaces required for embedded system development, including regulated 3.3V power, reset and boot controls, an SWD programming/debugging interface, and accessible GPIO headers.

The complete design was developed using KiCad, covering:

- Schematic capture and circuit design
- Component selection and footprint assignment
- PCB component placement
- PCB routing and layout optimization
- Electrical Rule Check (ERC)
- Design Rule Check (DRC)

## 2. Key Features

- **Microcontroller:** STM32F103C8T6 (ARM Cortex-M3)
- **Power Regulation:** 3.3V regulated power supply
- **Reset Control:** Dedicated RESET push button
- **Boot Configuration:** BOOT0 push button
- **Programming Interface:** SWD (Serial Wire Debug) interface
- **GPIO Accessibility:** Dedicated GPIO headers for external interfacing
- **PCB Design:** Custom-designed PCB with completed component placement and routing

## 3. Hardware Components

| Component | Description |
|---|---|
| STM32F103C8T6 | Main microcontroller |
| Voltage regulator | Provides regulated 3.3V supply |
| RESET push button | Resets the microcontroller |
| BOOT0 push button | Controls boot mode selection |
| SWD interface | Programming and debugging connectivity |
| GPIO headers | External peripheral and sensor interfacing |
| Passive components | Resistors, capacitors, and supporting circuitry |

## 4. Design and Development Tools

| Tool | Purpose |
|---|---|
| KiCad | Schematic capture and PCB design |
| KiCad PCB Editor | Component placement and PCB routing |
| KiCad 3D Viewer | Three-dimensional PCB visualization |
| ERC | Electrical connectivity and schematic rule checking |
| DRC | PCB design rule verification |
| Git & GitHub | Version control and project documentation |

## 5. Schematic Design

The schematic was developed in KiCad, defining the electrical connections between the STM32 microcontroller, power regulation circuit, reset and boot controls, SWD interface, and GPIO headers.

All component symbols were assigned their corresponding PCB footprints before proceeding to PCB layout.

![STM32 Development Board Schematic](Schematic.png)

## 6. PCB Layout and Routing

The PCB layout was developed based on the completed schematic.

Component placement and routing were carried out to establish the required electrical connections while maintaining a structured and organized board layout.

The PCB design was completed with all intended connections routed.

![STM32 Development Board PCB Layout](pcb_Layout.png)

## 7. 3D PCB Visualization

KiCad's integrated 3D Viewer was used to inspect the three-dimensional representation of the designed PCB.

This visualization provides a better understanding of component placement, board organization, and the overall physical appearance of the proposed design.

![STM32 Development Board 3D View](pcb_3D_View.png)

## 8. Design Validation

The schematic and PCB layout were checked using KiCad's built-in electrical and design rule checking tools.

| Validation | Result |
|---|---|
| Electrical Rule Check (ERC) | 0 Errors, 0 Warnings |
| Design Rule Check (DRC) | 0 Violations |
| Schematic Design | Completed |
| Footprint Assignment | Completed |
| PCB Placement | Completed |
| PCB Routing | Completed |

**Design Status:** The schematic and PCB layout pass the reported ERC and DRC checks.

*Note: These results represent KiCad design-rule verification. Physical PCB fabrication, assembly, and hardware-level functional testing have not been claimed.*

## 9. Repository Structure

```text
Custom-STM32-Development-Board/
│
├── Images/
│   ├── Schematic.png
│   ├── PCB_Layout.png
│   └── PCB_3D_View.png
│
├── Hardware/
│   ├── STM32_Development_Board.kicad_sch
│   ├── STM32_Development_Board.kicad_pcb
│
└── README.md
│
└── geber.zip
```

*The directory and file names above are a suggested repository organization. Adjust them to match the actual files in your project.*

## 10. Future Improvements

Potential improvements and extensions for this project include:

- Fabricate and assemble the designed PCB.
- Perform hardware-level power supply and voltage measurements.
- Test STM32 programming and debugging through the SWD interface.
- Verify GPIO functionality using external peripherals.
- Develop and test embedded firmware applications.
- Optimize the PCB layout based on hardware testing and feedback.

## 11. Author

**Designed and developed by:** S. Kishore Naik

Electronics and Communication Engineering (ECE) Student

**Areas of Interest:**
- PCB Design and Hardware Development
- Embedded Systems
- Microcontrollers and Digital Electronics
- Electronics Circuit Design

**Tools:** KiCad | STM32 | GitHub

---

*This project represents my practical experience in schematic design, PCB layout, routing, and design-rule verification using KiCad as part of my journey in electronics and embedded systems engineering.*
