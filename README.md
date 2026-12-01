
# Analog Signal Conditioning Board

<p align="center">
  <strong>Analog Electronics | Circuit Simulation | PCB Design</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Domain-Analog%20Electronics-blue?style=for-the-badge" alt="Analog Electronics">
  <img src="https://img.shields.io/badge/PCB%20Design-KiCad-314CB0?style=for-the-badge" alt="KiCad">
  <img src="https://img.shields.io/badge/Simulation-eSim%20%7C%20Ngspice-orange?style=for-the-badge" alt="eSim and Ngspice">
  <img src="https://img.shields.io/badge/Project-PCB%20Development-success?style=for-the-badge" alt="PCB Development">
</p>

---

## 1. Project Overview

The **Analog Signal Conditioning Board** is an electronics hardware design project focused on analog circuit development, schematic capture, circuit simulation, and printed circuit board (PCB) design.

This project was undertaken as part of the **FOSSEE eSim Research Migration Project at IIT Bombay**, using open-source Electronic Design Automation (EDA) tools.

The project involves analog circuit design, component selection, schematic development, circuit simulation, PCB layout design, and preparation of manufacturing files.

### Project Objectives

- Design an analog signal conditioning circuit.
- Perform schematic capture and component selection.
- Analyse circuit behaviour using circuit simulation.
- Develop the corresponding PCB layout.
- Generate Gerber files for PCB manufacturing.
- Document the hardware design workflow.

---

## 2. Design Workflow

The following diagram illustrates the overall hardware development workflow.

```mermaid
flowchart TD
    A["Circuit Requirements"] --> B["Schematic Design"]
    B --> C["Component Selection"]
    C --> D["Circuit Simulation"]
    D --> E["Simulation Analysis"]
    E --> F["PCB Layout Design"]
    F --> G["Design Rule Check"]
    G --> H["Gerber File Generation"]
    H --> I["Technical Documentation"]
```

---

## 3. Hardware Design and Visual Documentation

### 3.1 Circuit Schematic

The circuit schematic represents the analog signal conditioning design and its electronic component connections.

<p align="center">
  <img src="./Analog_Signal_Conditioning__board/Images/Schematic.jpg"
       alt="Analog Signal Conditioning Circuit Schematic"
       width="950">
</p>

### 3.2 PCB Layout

The PCB layout illustrates the physical placement and routing of components on the designed circuit board.

<table>
  <tr>
    <td align="center">
      <strong>PCB Top View</strong><br><br>
      <img src="./Analog_Signal_Conditioning__board/Images/PCB_top.jpg"
           alt="PCB Top View"
           width="450">
    </td>
    <td align="center">
      <strong>PCB Bottom View</strong><br><br>
      <img src="./Analog_Signal_Conditioning__board/Images/PCB_bottom.jpg"
           alt="PCB Bottom View"
           width="450">
    </td>
  </tr>
</table>

### 3.3 PCB Footprint and Copper Layers

The following views illustrate the component footprint representation and copper-layer design.

<table>
  <tr>
    <td align="center">
      <strong>Footprint View</strong><br><br>
      <img src="./Analog_Signal_Conditioning__board/Images/Footprint.jpg"
           alt="PCB Footprint"
           width="450">
    </td>
    <td align="center">
      <strong>Top Copper Layer</strong><br><br>
      <img src="./Analog_Signal_Conditioning__board/Images/Footprint_Top_copper.jpg"
           alt="PCB Top Copper Layer"
           width="450">
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <strong>Bottom Copper Layer</strong><br><br>
      <img src="./Analog_Signal_Conditioning__board/Images/Footprint_Cu_Bottom.jpg"
           alt="PCB Bottom Copper Layer"
           width="450">
    </td>
  </tr>
</table>

### 3.4 Design Rule Check (DRC)

The Design Rule Check (DRC) output provides a visual reference for PCB design-rule verification.

<p align="center">
  <img src="./Analog_Signal_Conditioning__board/Images/DRC.jpg"
       alt="PCB Design Rule Check"
       width="850">
</p>

---

## 4. Tools and Technologies

| Tool | Application |
|---|---|
| KiCad | Schematic capture and PCB layout design |
| eSim | Electronic circuit design and simulation workflow |
| Ngspice | Circuit simulation and analysis |

### Technical Areas

- Analog Electronics
- Signal Conditioning
- Schematic Capture
- Electronic Component Selection
- PCB Layout Design
- Circuit Simulation
- Design Rule Checking
- Gerber File Generation
- Open-Source EDA Workflows

---

## 5. Repository Structure

```text
Analog-Signal-Conditioning-Board/
│
├── README.md
│
└── Analog_Signal_Conditioning__board/
    │
    ├── Documentation/
    │
    ├── Drill_file/
    │
    ├── Gerber_files/
    │
    ├── Images/
    │   ├── Schematic.jpg
    │   ├── PCB_top.jpg
    │   ├── PCB_bottom.jpg
    │   ├── Footprint.jpg
    │   ├── Footprint_Top_copper.jpg
    │   ├── Footprint_Cu_Bottom.jpg
    │   └── DRC.jpg
    │
    ├── PCB_Design/
    │
    └── Schematic_files/
```

---

## 6. Project Deliverables

| Deliverable | Description |
|---|---|
| Circuit Schematic | Analog signal conditioning circuit schematic |
| PCB Layout | PCB design and component placement |
| Footprint Design | Component footprint representation |
| Copper Layers | Top and bottom copper-layer views |
| DRC Output | PCB design-rule check documentation |
| Gerber Files | PCB manufacturing output files |
| Drill Files | PCB drilling information |
| Project Report | Technical documentation |

---

## 7. Learning Outcomes

The project provided practical exposure to:

- Analog circuit design and analysis.
- Schematic development using open-source EDA tools.
- PCB layout and component footprint development.
- Circuit simulation and debugging workflows.
- PCB design-rule checking.
- Generation and organisation of Gerber manufacturing files.
- Technical documentation of electronic hardware projects.

---

## 8. Acknowledgement

This work was undertaken as part of the **FOSSEE eSim Research Migration Project at IIT Bombay**.

I acknowledge the FOSSEE team for providing the opportunity to work on an electronics design and simulation project using open-source EDA tools.

This is a personal project repository maintained by the contributor. It is not an official FOSSEE or IIT Bombay repository and does not imply their endorsement.

---

## 9. Author

**Bharanidharan R**

B.E. Electrical and Electronics Engineering  
Karpagam College of Engineering, Coimbatore

<p>
  <a href="https://github.com/Bharani-dev">GitHub</a> |
  <a href="https://www.linkedin.com/in/bharanidharan-tech">LinkedIn</a>
</p>

---

<p align="center">
  <strong>Analog Electronics | Circuit Simulation | PCB Design</strong>
</p>

<p align="center">
  Built using open-source electronic design tools.
</p>

---

## License and Redistribution

Project files, documentation, schematics, and manufacturing outputs are subject to the applicable FOSSEE project terms and permissions.

No redistribution rights are granted by this README. Obtain the necessary authorisation from the relevant rights holders before publicly sharing project materials.
