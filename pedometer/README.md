# 👣 Hip-Worn Pedometer: Power Subcircuit, PCB and Calibration

**Subject:** 41070 Embedded Mechatronics Studio (UTS, 2026) · **Team:** 4 students
**My role:** Team lead. Power subcircuit, PCB layout and design rules, calibration subroutine, and the accelerometer subcircuit.

![PCB 3D view](media/pcb-3d.png)
<!-- Suggested images: PCB 3D view (Fig. 11), power schematic (Fig. 9), the assembled board -->

## Overview
A battery-powered pedometer on a custom PCB that mounts onto an Arduino Uno. It reads an **ADXL335 accelerometer** through op-amp filtering, counts steps and pace, and shows them on an LCD.

## What I built

### Power subcircuit (Altium)
Converts a battery or lab supply into stable rails for the whole board:
- **2S 7.4 V 18650 Li-ion battery (1300 mAh)**, sized for a **6-hour battery life** requirement
- **Battery protection IC** (2S-specific) for overcurrent and over-discharge protection
- **Schottky diodes** for reverse-polarity protection on each power source
- **3-position switch** to select battery / off / lab supply
- **TVS diode** overvoltage protection before the regulators
- **5 V and 3.3 V linear regulators**: 5 V for the Arduino and LCD, 3.3 V for the accelerometer, op-amps and pace LED
- Indicator LEDs on each rail (resistors calculated for matching 10 mA current), plus **test points** on each source and rail

**Design trade-off:** I chose linear regulators over a buck converter. A buck converter would have allowed a smaller battery, but its switching noise could interfere with the accelerometer sitting right next to it.

### PCB layout
- Chose the board shape and **split it into areas** for each teammate's subcircuit
- Set the **design rules** to PCBWay's manufacturing specs, with **20 mil traces** for high-current power paths
- **Bottom-layer ground plane** to simplify routing and reduce EMI
- 0805 passives for easy hand assembly, sharing parts with teammates to cut down on unique components
- Fitted my whole subcircuit inside its assigned area (35 × 55 mm)

### Calibration subroutine (Arduino C++)
- Captures **baseline X, Y, Z accelerometer values** that step detection compares against
- Runs at start-up **and after every step**. Our first step counter kept counting when the user turned or sat down, so re-baselining after each step let it adapt to orientation changes.
- Runs in **under 50 ms**, so it doesn't disrupt step counting or pace tracking

### Team lead
- Planned the work, set the design rules and reviewed teammates' circuits
- When the accelerometer subcircuit wasn't delivered after repeated extensions, **I designed it myself**, from schematic to PCB placement to simulation

## Testing
I wrote a requirements table with a test method for each requirement, then verified the board in Altium and on hardware before connecting the rest of the system:

| Test | Result |
|---|---|
| 5 V and 3.3 V rails (multimeter at test points) | ✅ 5.0 V / 3.3 V |
| Raw battery voltage | ✅ 7.2 V |
| Power-source switch | ✅ |
| Rail LEDs, Arduino, LCD, external LED powered | ✅ |
| Calibration: reads all axes, updates baselines, runs on start-up, <50 ms, repeatable 20× | ✅ 7 of 8 passed |
| 6-hour battery life | ⚠️ Not tested (see below) |

**What went wrong and what I learnt:** During testing I accidentally shorted the battery circuit with a multimeter set to measure current. The **overcurrent protection tripped as designed** and sacrificed its MOSFET to protect the board. That confirmed the protection worked, but it meant the battery-life test couldn't be run. I came up with a temporary battery-to-power-jack connection so we could still demo. The lesson: double-check test equipment settings before probing a live circuit.

## Reflection
Looking back, choosing the Arduino Uno (for team familiarity) made the board, battery and power circuit bigger than they needed to be. An Arduino Nano or Mini would have given the same familiarity in a much more compact design.

## Tools
`Altium Designer` · `Arduino (C++)` · `ADXL335` · `Li-ion battery management` · `soldering` · `multimeter / bench testing`
