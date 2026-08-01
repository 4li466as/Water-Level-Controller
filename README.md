<div align="center">
  <h1>🚰 Automatic Water Level Indicator & Motor Controller</h1>
  <p>A Digital Logic Design (DLD) simulation built in Proteus Design Suite.</p>

  [![Software: Proteus](https://img.shields.io/badge/Software-Proteus-blue.svg)]()
  [![Logic: DLD](https://img.shields.io/badge/Logic-Digital_Hardware-green.svg)]()
  [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
</div>

---

> [!NOTE]
> **Hardware Simulation Project**
> This repository contains a fully functional Digital Logic Design circuit simulated in Proteus. It demonstrates how to automate a water pump motor based on 10 discrete water levels (00 to 100) using purely combinational and sequential logic ICs, without relying on any microcontrollers (no Arduino/PIC).

## 📖 Table of Contents
- [About the Circuit](#about-the-circuit)
- [How It Works](#how-it-works)
- [Circuit Schematic](#circuit-schematic)
- [Getting Started](#getting-started)
- [License](#license)

## 🕵️‍♂️ About the Circuit

This project automates the filling and draining of a water tank. It features a bidirectional motor control system that dynamically reacts to the current water level. 

The system reads 10 distinct input levels (representing 0% to 100% capacity). The current level is converted and displayed in real-time on dual 7-segment displays. Based on this level, the hardware logic determines whether the motor should turn on to fill the tank, reverse to drain it, or stop completely to prevent overflow.

## ✨ How It Works

The circuit relies on standard TTL/CMOS logic ICs:
- **Level Sensing (Logic Inputs)**: 10 logic toggles simulate water touching sensors at different heights in the tank.
- **Priority Encoding (`74HC147`)**: Converts the active high/low sensor inputs into Binary Coded Decimal (BCD).
- **7-Segment Decoding (`4511`)**: Translates the BCD data to visually drive the 7-segment LED displays (showing 00 to 99/100).
- **Motor Control Logic (AND/OR/NOT Gates)**: Combinational logic monitors the extreme bounds. 
  - **Fill Mode**: If the level is at `00`, the logic triggers the motor to run forward, filling the tank until the sensors read `100`, at which point it automatically halts.
  - **Drain Mode**: If switched to the opposite mode, the motor runs in reverse (draining) until the level drops from `100` back to `00`, preventing the pump from running dry.
- **Motor Driver (`L293D`)**: An H-Bridge IC that takes the low-current logic signals and provides the high current needed to drive the DC motor forwards or backwards.

## 📐 Circuit Schematic

Below is a snapshot of the working simulation in Proteus:

![Water Level Controller Circuit](assets/circuit_schematic.png)

## 🚀 Getting Started

### Prerequisites
You need **Proteus Design Suite** (Version 8.0 or higher recommended) installed on your Windows machine to open and run the `.pdsprj` file.

### Running the Simulation
1. Clone the repository to your local machine:
   ```bash
   git clone https://github.com/your-username/Water-Level-Controller.git
   ```
2. Open the `Water_Level_Controller.pdsprj` file using Proteus.
3. Click the **Play (▶)** button in the bottom left corner of the Proteus interface to start the simulation.
4. Toggle the logic states (the blue `0` and `1` boxes on the far left) to simulate water rising and falling, and watch the 7-segment displays update and the motor spin!

## 📝 License

Distributed under the MIT License. See `LICENSE` for more information.
