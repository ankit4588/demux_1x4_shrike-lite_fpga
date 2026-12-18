# demux_1x4_shrike-lite_fpga
multi-zone_alarm_selection_system
# Multi-Zone Alarm Selection System

** FPGA Programming for IoT (CSE 2596)**

A 1:4 Demultiplexer-based Multi-Zone Alarm Selection System implemented using Verilog HDL on the **Vicharak Shrike Lite FPGA Board**.

## 📌 Project Overview

The Multi-Zone Alarm Selection System demonstrates how a single alarm signal can be selectively directed to one of four security zones using a 1:4 Demultiplexer (DEMUX).

The system uses three digital inputs:
- **SW_DATA (D):** Main alarm data/activation input.
- **SW_S0:** Selection input 0.
- **SW_S1:** Selection input 1.

Four LEDs represent the four security zones, while a buzzer provides an audible alarm indication.

## ⚙️ Working Principle

The system uses a 1:4 DEMUX implemented in Verilog HDL.

- When `SW_DATA = 0`, all zone outputs remain LOW.
- When `SW_DATA = 1`, the selection inputs determine which zone is activated.
- The corresponding LED glows.
- The buzzer activates whenever an alarm output is HIGH.

### Zone Selection Table

| SW_S0 | SW_S1 | Selected Zone | Output |
|---|---|---|---|
| 0 | 0 | Zone 1 | LED0 |
| 0 | 1 | Zone 2 | LED1 |
| 1 | 0 | Zone 3 | LED2 |
| 1 | 1 | Zone 4 | LED3 |

## 🛠️ Hardware Requirements

- Vicharak Shrike Lite FPGA Board
- 3 Digital Input Switches
- 4 LEDs
- 1 Buzzer
- Current-limiting resistors
- Pull-down resistors
- Breadboard and jumper wires

## 💻 Software Requirements

- Verilog HDL
- Go Configure Software Hub
- Thonny IDE
- MicroPython (for board programming)

## 📁 Repository Contents

| File | Description |
|---|---|
| `main.v` | Verilog HDL implementation of the 1:4 DEMUX |
| `main.py` | Python script used for board programming |
| `.bin` files | FPGA bitstream/binary files used for hardware configuration |
| Go Configure project file | FPGA project and configuration settings |

*Refer to the actual filenames in the repository when identifying individual binary files.*

## 🔌 Hardware Connections

| Signal | FPGA Pin |
|---|---|
| SW_DATA | F9 |
| SW_S1 | F17 |
| SW_S0 | F18 |
| LED0 – Zone 1 | F13 |
| LED1 – Zone 2 | F1 |
| LED2 – Zone 3 | F14 |
| LED3 – Zone 4 | F7 |
| Buzzer | F0 |

## 🧪 Testing and Verification

The design was verified through simulation and hardware implementation.

Test cases covered:
1. Alarm data LOW – all LEDs OFF.
2. Selection `00` – Zone 1 activated.
3. Selection `01` – Zone 2 activated.
4. Selection `10` – Zone 3 activated.
5. Selection `11` – Zone 4 activated.

The hardware implementation was tested using the Vicharak Shrike Lite FPGA board.

## 🚀 Future Enhancements

- Integration of actual motion or intrusion detection sensors.
- Wireless security notifications.
- Real-time zone monitoring interface.
- Support for additional security zones.

## 👥 Project Team

**Group 13 – Section 25E1L2**

- Ankit Raj – Project Leader
- Satyajit De
- Omkar Chaudhary
- Anandani Kumari Sharma

**Faculty Mentors:**  
Dr. Biswaranjan Swain  
Dr. Anindita Chakraborty

**Institution:** ITER, Siksha 'O' Anusandhan (Deemed to be University)

---

*Developed as a mini-project for CSE 2596 – FPGA Programming for IoT.*
