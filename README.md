# 24V to 12V DC-DC Buck Converter for EV Auxiliary Systems

## Project Overview

This project focuses on the design of a 24V to 12V DC-DC buck converter intended for electric vehicle auxiliary power applications.

The converter steps down a 24V DC input supply to a regulated 12V output while maintaining high efficiency and stable operation. The design includes component selection, power stage calculations, circuit simulation, and PCB implementation considerations.

---

## Objectives

* Convert 24V DC input to regulated 12V DC output.
* Achieve efficient power conversion using switching techniques.
* Minimize output voltage ripple.
* Ensure reliable operation for automotive and embedded electronics applications.

---

## Applications

* Electric Vehicle Auxiliary Systems
* Automotive Electronics
* Battery Powered Embedded Systems
* Industrial Control Systems
* Low Voltage Power Distribution

---

## Design Specifications

| Parameter      | Value                         |
| -------------- | ----------------------------- |
| Input Voltage  | 24V DC                        |
| Output Voltage | 12V DC                        |
| Converter Type | Buck Converter                |
| Topology       | Step-Down Switching Converter |

---

## Design Methodology

1. Defined input and output requirements.
2. Selected buck converter topology.
3. Calculated duty cycle requirements.
4. Selected inductor and output capacitor values.
5. Designed switching and filtering stages.
6. Simulated converter operation.
7. Verified output voltage regulation and ripple performance.
8. Developed schematic and PCB layout.

---

## Key Concepts Applied

* PWM Control
* Duty Cycle Calculation
* Inductor Selection
* Capacitor Ripple Reduction
* Switching Power Electronics
* Voltage Regulation
* Efficiency Optimization
* PCB Design for Power Electronics

---

## Simulation and Analysis

The converter was analyzed to verify:

* Output voltage regulation
* Voltage ripple performance
* Converter efficiency
* Switching behavior
* Component stress conditions

---

## Skills Demonstrated

* Power Electronics
* DC-DC Converter Design
* Circuit Analysis
* KiCad PCB Design
* Electrical Simulation
* Component Selection
* Automotive Electronics Fundamentals

---

## Repository Contents



<img width="882" height="236" alt="image" src="https://github.com/user-attachments/assets/433650aa-a23b-4c15-bf13-cc3ae3a97d2f" />

<img width="1267" height="495" alt="image" src="https://github.com/user-attachments/assets/bc1a1587-a3b5-4a11-934b-c85c03531844" />

<img width="1007" height="497" alt="image" src="https://github.com/user-attachments/assets/b17f064e-a0da-43cd-8161-05e195c0f89d" />

<img width="1917" height="776" alt="image" src="https://github.com/user-attachments/assets/f1dc2acb-231e-4901-9096-79ebdc8bd649" />

## Simluation Results (LTspice)
* Normal operation (24 V → 12 V output).
<img width="1917" height="417" alt="image" src="https://github.com/user-attachments/assets/085c1d2f-69a0-412d-a877-73fc83c15353" />

* Reverse polarity test (-24 V input → 0 V output).
<img width="1917" height="430" alt="image" src="https://github.com/user-attachments/assets/1cffe8be-a7c3-4b51-a5a2-6d36513b94c2" />

* TVS protection test (showing the TVS conducting under overvoltage).
  <img width="1912" height="430" alt="image" src="https://github.com/user-attachments/assets/f97fa72c-eded-45eb-a859-c4e01073f76d" />



## Learning Outcomes

* Understanding buck converter operation.
* Practical exposure to switching power supplies.
* PCB design considerations for power circuits.
* Design trade-offs involving efficiency, ripple, and component sizing.
