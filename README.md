# 5-Bit Universal Shift Register (Logisim) ⏱️

[![Logisim](https://img.shields.io/badge/Simulation-Logisim-red?style=flat-square)](http://www.cburch.com/logisim/)
[![Logic](https://img.shields.io/badge/Domain-Digital%20Logic%20Design-blue?style=flat-square)]()
[![Type](https://img.shields.io/badge/Circuit-Sequential%20Logic-green?style=flat-square)]()

A modular 5-bit Universal Shift Register (USR) digital circuit design simulated using **Logisim**. Combines five D-type Flip-Flops and 4-to-1 Multiplexers to support all four canonical shift register operation modes.

---

## 🔍 Circuit Architecture & Modes of Operation

The circuit uses 2 control selection pins (`S1`, `S0`) to determine the operation on every rising clock edge:

| `S1` | `S0` | Mode | Description |
| :---: | :---: | :--- | :--- |
| **0** | **0** | **Hold (No Change)** | Retains previous 5-bit register content via feedback loop. |
| **0** | **1** | **Shift Right** | Shifts bits toward LSB; new serial input bit enters MSB. |
| **1** | **0** | **Shift Left** | Shifts bits toward MSB; new serial input bit enters LSB. |
| **1** | **1** | **Parallel Load** | Simultaneously loads 5 parallel inputs ($I_4 \dots I_0$) into flip-flops. |

---

## 🖼️ Circuit Schematic

<p align="center">
  <img width="500" alt="5-bit Universal Shift Register Logisim Circuit" src="https://github.com/user-attachments/assets/8a5977b8-ce09-4593-917f-051c702be05b" />
</p>

---

## 🚀 How to Run in Logisim

1. Download and install [Logisim](http://www.cburch.com/logisim/) (or [Logisim-Evolution](https://github.com/logisim-evolution/logisim-evolution)).
2. Clone this repository:
   ```bash
   git clone https://github.com/BytePaladin/5-bit-Universal-Shift-Register-using-logisim.git
   ```
3. In Logisim, click **File > Open** and select `5 bit universal shift register.circ`.
4. Enable ticking: Press **Ctrl + K** or navigate to **Simulate > Ticks Enabled**.
5. Toggle input pins using the Poke tool (hand icon) to test operations!
