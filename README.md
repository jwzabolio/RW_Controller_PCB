# Reaction Wheel Controller PCB

A 4-layer, 50 × 50 mm reaction wheel controller board designed in Altium Designer as a follow-up to a PocketQube ADCS reaction wheel prototype. The board integrates an STM32F401 microcontroller, a DRV8313 three-phase motor driver, an ICM-42688-P IMU, an LIS2MDL magnetometer, and protected 12 V to 3.3 V power, providing the hardware for single-axis closed-loop attitude control.

![3D render](images/pcb_3d.png)

## Status

| Stage | Status |
|---|---|
| Schematic capture and ERC | Complete |
| PCB layout and routing | Complete |
| Design rule check | Clean (0 clearance, short-circuit, unrouted, or width violations) |
| Fabrication files | Generated and verified in the JLCPCB Gerber viewer |
| Fabrication and bring-up | Not yet started |
| Firmware | Planned |

## Background

The original prototype was a two-person PocketQube ADCS reaction wheel project built from an STM32 development board, off-the-shelf motor drivers, and hand-wired sensors. Wiring reliability and I2C timing issues on that prototype motivated this board: a single, compact PCB that puts the MCU, motor driver, sensors, and power conditioning together with proper decoupling, grounding, and protection.

## Block Diagram

```mermaid
flowchart LR
    VIN["12 V input<br/>J1"] --> PROT["Fuse, reverse-polarity<br/>P-FET, TVS"]
    PROT --> BUCK["AP63203<br/>3.3 V buck"]
    PROT --> DRV["DRV8313<br/>3-phase driver"]
    BUCK --> MCU["STM32F401RET6"]
    BUCK --> IMU["ICM-42688-P<br/>IMU"]
    BUCK --> MAG["LIS2MDL<br/>magnetometer"]
    MCU -- "PWM, EN, control" --> DRV
    DRV --> MOTOR["BLDC motor<br/>J5"]
    MCU -- SPI --> IMU
    MCU -- I2C --> MAG
    MCU -- I2C --> EXP["I2C expansion<br/>J6"]
    MCU -- UART --> UART["UART header<br/>J7"]
    MCU -- SWD --> DBG["SWD header<br/>J4"]
```

## Key Specifications

| Parameter | Value |
|---|---|
| Board size | 50 × 50 mm, four M3 mounting holes |
| Layers | 4 (Top signal / GND plane / 3.3 V plane / Bottom signal) |
| Input voltage | 12 V nominal |
| Logic supply | 3.3 V from AP63203 synchronous buck (2 A rated) |
| MCU | STM32F401RET6, ARM Cortex-M4F, 84 MHz, LQFP-64 |
| Motor driver | TI DRV8313, three-phase, 2.5 A peak per phase |
| IMU | TDK ICM-42688-P, 6-axis, SPI |
| Magnetometer | ST LIS2MDL, 3-axis, I2C |
| Clock | 8 MHz external crystal |
| Programming | SWD, pinout matches the Nucleo ST-LINK CN4 header |

## Hardware Overview

### Power (Sheet 1)
- **Input protection:** 2.5 A fuse (F1), P-channel MOSFET reverse-polarity protection (Q1) with a 10 V Zener gate clamp (D1) and gate pull-down (R1), and an SMBJ15A TVS diode (D2) for transient suppression.
- **Bulk capacitance:** 100 µF electrolytic and 10 µF ceramic on the protected input rail.
- **3.3 V regulation:** AP63203 synchronous buck converter with a 3.3 µH inductor and 2 × 22 µF output capacitors. A buck was chosen over an LDO because dropping 12 V to 3.3 V linearly would waste most of the input power as heat.
- **Status and test:** power LED on 3.3 V; test points for VIN, 3.3 V, and GND.

### Microcontroller (Sheet 2)
- STM32F401RET6 with 100 nF decoupling on every VDD pin, 10 µF bulk, separate VDDA filtering, and a 4.7 µF VCAP1 capacitor for the internal core regulator.
- 8 MHz crystal with 10 pF load capacitors.
