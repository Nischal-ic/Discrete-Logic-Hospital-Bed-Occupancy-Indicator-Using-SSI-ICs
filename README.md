# Discrete-Logic Hospital Bed Occupancy Indicator Using SSI ICs

*The purpose of this project is to design a discrete-logic system to indicate hospital bed occupancy in real time using small-scale integration (SSI) digital logic circuits.*

---

## Overview
This project implements a **bed occupancy indicator** for a hospital using **discrete-logic gates and SSI ICs**. Each bed is mapped to an individual **LED indicator**, which lights up when the bed is occupied. The design uses **basic combinational logic** to manage inputs from push-buttons or sensors corresponding to each bed.

---

## Design Methodology
- Designed the **digital logic schematic** using standard SSI ICs  
- Mapped **four beds** to individual LED outputs  
- Implemented logic to indicate **occupied vs empty status**  
- Built a **low-cost breadboard prototype** to demonstrate real-time operation  
- Verified functionality through **manual testing of input states**  

---

## Tools & Technologies
- **Logic ICs:** 7400 series (AND, OR, NOT gates)  
- **Hardware:** Breadboard, LEDs, push-buttons  
- **Concepts Used:** Combinational logic, digital indicators, SSI IC design  

---

## System Description
- Each bed has a corresponding **push-button input**  
- When a bed is occupied, the input signal turns on the **associated LED**  
- Unoccupied beds keep the LED **off**  
- The design can be **easily scaled** for more beds by adding additional logic gates  

---

## Circuit Details
- Logic implemented using:
  - **AND gates:** 7408  
  - **OR gates:** 7432  
  - **NOT gates (inverter):** 7404  
- Breadboard-level prototype demonstrates **4-bed monitoring**  

---

## Output Results
- LEDs successfully indicate bed occupancy in real time  
- System responds immediately to input changes  
- Demonstrates practical application of **digital combinational logic**  

---

## Implementation Steps & IC Details
1. Connect **push-buttons** to represent each bed on the breadboard  
2. Wire **logic gates** according to the circuit schematic:
   - **AND gates (7408)** for combining inputs  
   - **OR gates (7432)** to aggregate occupancy signals  
   - **NOT gates (7404)** to invert signals as needed  
3. Connect each output to an **LED** through a current-limiting resistor  
4. Test by pressing buttons and observing corresponding LED indicators  
5. To expand for more beds, replicate the logic with additional ICs  

---

## Future Work
- Extend system to **monitor more beds** in larger wards  
- Integrate with **microcontroller or FPGA** for automated logging  
- Add **alarm system** for real-time occupancy alerts  
- Implement **IoT integration** for remote monitoring  

---

## Author
**Nischal Agarwal**  
Electronics and Communication Engineering  
Birla Institute of Technology, Mesra
