# Arm Joint Control PCB  
**Modular Embedded Control Board for Robotic Arm Actuation**
<img width="889" height="858" alt="image" src="https://github.com/user-attachments/assets/0514c7e5-90e4-4d17-90a4-ed753f4249b5" />

---

## 1. System Overview  
The Arm Joint Control PCB is a compact, modular embedded system designed for distributed control of robotic arm joints. Each board is mounted directly behind an actuator, enabling localized processing, sensing, and actuation.

The architecture follows a **per-joint control philosophy**, where each PCB operates as an independent node responsible for motor control and feedback acquisition, while communicating with a central compute unit (Jetson).

---

## 2. Processing Unit  
- **Microcontroller:** STM32F103C8T6  

The microcontroller is responsible for:
- Acquiring position feedback from the encoder  
- Generating control signals for motor drivers  
- Managing communication with the Jetson via USB  
- Handling peripheral interfaces (UART, I²C, GPIO)
<img width="514" height="741" alt="image" src="https://github.com/user-attachments/assets/76c47325-3d68-48b8-bc09-35b8116ec42f" />

---

## 3. Position Sensing  
- **Sensor:** AS5600 Magnetic Encoder  
- **Interface:** I²C  

The encoder is positioned directly behind the motor shaft to provide:
- Absolute angular position feedback  
- Contactless operation for improved reliability and lifespan  
<img width="770" height="460" alt="image" src="https://github.com/user-attachments/assets/b9a769ad-802e-45b9-aa8b-43e17b949e6f" />
<img width="959" height="883" alt="image" src="https://github.com/user-attachments/assets/d1acd822-0af4-49dd-a553-a9d6367de721" />


---

## 4. Motor Control Interfaces  

### 4.1 Stepper Motor Driver Interface  
The PCB supports external high-power stepper motor drivers such as:
- DMA860H  
- TB6600  

Available control signals :
- PWM (pulse input for speed control)  
- DIR (direction control)  
- ENABLE 
- 5V
**control signals are level shifter using TXS0108E**
- (link for stepper code)
---

### 4.2 Smart Servo Interface  
- **Protocol:** Half-duplex UART  
- **Compatibility:** Dynamixel servos (We used Dynamixel Protocol 1.0)
- 
Features:
- Direction control for half-duplex communication  
- Integrated level shifting (TXS0108E) for voltage compatibility  
(servo code link)
---

## 5. Communication Architecture  

### 5.1 Primary Communication (Implemented System)  
- **Interface:** USB (CDC – Virtual COM Port)  

Each PCB communicates directly with the Jetson using USB. The system leverages virtual serial communication for command and telemetry exchange.

**Data Path:**
- Jetson → USB → STM32 (control commands)  
- STM32 → USB → Jetson (encoder feedback)

---

### 5.2 USB Isolation  
- **Isolator:** ADuM4160  

The USB interface is electrically isolated to:
- Eliminate ground loops  
- Reduce noise coupling from motor power stages  
- Protect the Jetson and control electronics from transients  

---

### 5.3 Future Communication Provisioning  
The PCB includes hardware support for CAN communication:
- **Transceiver:** MCP2551  

Due to hardware limitations of the STM32F103 (simultaneous USB and CAN constraints), CAN communication was not utilized in the current implementation.

Future revisions plan to:
- Employ CAN-based daisy chaining of multiple joint controllers  
- Interface with the Jetson through a CAN-to-USB converter  

---

## 6. Power Architecture  

### 6.1 Input Sources  
- 5V via USB
- <img width="551" height="546" alt="image" src="https://github.com/user-attachments/assets/38fe7323-5b72-4e82-a2db-52547137befb" />

- 12V external input  
<img width="340" height="286" alt="image" src="https://github.com/user-attachments/assets/1fbe3a31-e1da-46ca-9027-e0964ccb0efb" />

### 6.2 Voltage Regulation  
- Dual **AMS1117 linear regulators**  
  - 5V rail  
  - 3.3V rail  
<img width="666" height="199" alt="image" src="https://github.com/user-attachments/assets/e102af46-fd37-4b84-aef6-9887ee7922f7" />

### 6.3 Configurable Power Routing  
- Solder bridges are incorporated to:
  - Select power sources  
  - Configure voltage domains  
  - Enable flexible debugging and modular deployment  

---

## 7. Protection and Reliability  

The PCB incorporates basic protection features to enhance operational safety and robustness:

- **Polyfuses** on power input lines for overcurrent protection  
- Electrical isolation via the **ADuM4160 USB isolator**  

These measures improve fault tolerance and reduce the risk of damage during operation and testing.
<img width="857" height="788" alt="image" src="https://github.com/user-attachments/assets/a1bb83de-3ad0-4ce0-ab8b-3d1051e38d27" />

---

## 8. Signal Level Compatibility  
An onboard logic level shifter is included to bridge voltage differences between:
- STM32 logic (3.3V)  
- Motor drivers and servos (5V)  

This ensures reliable communication and signal integrity across all interfaces.

---

## 9. Debugging and Development Features  

The PCB includes multiple provisions for development, testing, and quick diagnostics:

- **SWD interface with SWO** for programming and real-time debugging  
- **Test points** for probing key signals and power rails  
- **Expansion (dummy) pins** for prototyping  
<img width="307" height="219" alt="image" src="https://github.com/user-attachments/assets/6ff1e93f-806e-48f1-8c09-c59c51573c6f" />

### Status Indicators  
To assist with rapid debugging and verification:
- One **12V power LED**  
- One **5V power LED**  
- One **user/debug LED connected to PC13** of the STM32  

---

## 10. PCB Design and Assembly  

- All passive components are implemented in **0603 SMD packages**, ensuring:
  - Compact layout  
  - Ease of assembly and rework  
  - Good balance between manufacturability and density  

---

## 11. Mechanical Integration  
The board is designed for direct mounting behind motors, resulting in:
- Reduced wiring complexity  
- Compact assembly  
- Improved maintainability  

---

## 12. System-Level Advantages  

### 12.1 Modular Architecture  
Each joint operates as an independent control node, simplifying:
- System scalability  
- Fault isolation  
- Maintenance  

### 12.2 Robust Communication  
- USB-based communication ensures ease of integration  
- Electrical isolation improves system reliability  

### 12.3 Flexible Actuation Support  
The PCB supports multiple actuator types:
- High-power stepper motors  
- Smart servos (Dynamixel)

### 12.4 Configurability and Expandability  
- Solder bridges enable adaptable hardware configuration  
- CAN interface provides a clear upgrade path  

---

## 13. Data Flow Summary  

**Current Implementation (USB-based):**  
- Jetson → STM32: Control commands  
- STM32 → Jetson: Encoder feedback  

**Planned Architecture (Future CAN-based system):**  
- Jetson → CAN interface → Distributed joint controllers  

---
