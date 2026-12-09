<div align="center">

# Consola Air Planter · LPC1769

**Embedded firmware for a pneumatic seed drill control console**

A production-grade, bare-metal control unit built around an NXP LPC1769 (ARM Cortex-M3), featuring a 20x4 LCD user interface, J1939-style CAN networking, PID motor control and real-time seed / fertilizer dosing.

[**Español**](README.es.md) &nbsp;·&nbsp; English

![Language](https://img.shields.io/badge/language-C-00599C?style=flat-square)
![MCU](https://img.shields.io/badge/MCU-NXP%20LPC1769-02699C?style=flat-square)
![Core](https://img.shields.io/badge/core-ARM%20Cortex--M3-blue?style=flat-square)
![Protocol](https://img.shields.io/badge/CAN-2.0B%20%2F%20J1939--style-orange?style=flat-square)
![Build](https://img.shields.io/badge/build-LPCXpresso%20%2F%20MCUXpresso-lightgrey?style=flat-square)

</div>

---

## Overview

**Consola Air Planter** is the embedded firmware that runs the operator console of an **air seeder (pneumatic seed drill)**. It reads machine state from speed, pressure, RPM and fertilizer sensors, drives seed and fertilizer dosing motors and valves, enforces safety limits, and gives the operator a clear interface through a monochrome LCD and a matrix keypad.

The codebase is deliberately **modular and product-oriented**: a small cooperative scheduler, a signal dictionary shared with the CAN layer, a hardware-abstraction layer (HAL) generated from configuration tables, and a set of dedicated application processes. Everything runs **bare-metal** on the LPC1769 with soft timers and a watchdog.

> ~29,500 lines of C across 70 source and 92 header files.

---

## Key Features

| Area | Highlights |
| --- | --- |
| **Control loop** | Deterministic cooperative scheduler (inputs → process → outputs) with a fully non-blocking main loop and watchdog supervision |
| **Networking** | CAN 2.0B with 29-bit identifiers, J1939-style PGN/SPN signal model, address claiming, keep-alive, request/response, ACK/NACK, fast-packet and multi-packet transports |
| **Speed sensing** | Dual source selection (radar **or** wheel sensor), distance-based calibration, configurable pulses-per-revolution (compatible with Parker motors) |
| **Signal conditioning** | Median, Kalman and running-average filters, spike rejection (15 km/h cap), configurable rate limiting to reject noise |
| **Dosing control** | Seed and fertilizer dose computation from live ground speed, with motor current and RPM feedback and PID regulation |
| **Diagnostics & alarms** | Central alarm manager (sensor disconnection, low-dose, flash errors, …) with audible/visual indicators and ACK-driven alarm sequencing |
| **Configuration** | Persistent parameters in on-chip flash (IAP) / SPI flash: dose, calibration, brightness, volume, sensor inversion, forced values |
| **HMI** | HD44780-compatible 20x4 LCD with a custom window manager, boot splash, calibration wizards and menu screens driven by a matrix keypad |
| **Hardware layer** | Table-driven I/O abstraction (digital, analog, pulse/frequency, PWM) mapped to physical pins via generated HAL tables |
| **Reusability** | The `Commons/` layer (CAN, dictionary, timers, HAL, filtering, PID) is application-agnostic and shared across products |

---

## Architecture

```
                    ┌───────────────────────────────────────────┐
                    │              Application                  │
                    │  Pantallas · Dosing · Speed · Alarms       │
                    │  Motor control · Fertilizer · Diagnostics  │
                    └───────────────────┬───────────────────────┘
                                        │
        ┌───────────────────────────────┼───────────────────────────────┐
        │                               │                               │
┌───────▼────────┐            ┌─────────▼─────────┐           ┌─────────▼─────────┐
│  Process Manager│            │   Dictionary /    │           │   Alarm Manager    │
│  (cooperative   │◄──────────►│   Global Vars     │◄─────────►│   (priorities,     │
│   scheduler)    │            │   (signals/vars)  │           │    ACK sequencing) │
└───────┬────────┘            └─────────┬─────────┘           └─────────┬─────────┘
        │                               │                               │
┌───────▼───────────────────────────────▼───────────────────────────────▼─────────┐
│                         Communication / IO / HAL layer                           │
│   CAN network manager · ECU message manager · PDU · I/O manager · HAL tables     │
└───────┬─────────────────────────────────────────────────────────────────────────┘
        │
┌───────▼─────────────────────────────────────────────────────────────────────────┐
│                             Low-level drivers                                     │
│   CAN · ADC · PWM · Capture/Frequency · GPIO IRQ · SPI · UART · RTC · WDT · IAP   │
└───────┬─────────────────────────────────────────────────────────────────────────┘
        │
┌───────▼─────────────────────────────────────────────────────────────────────────┐
│                NXP LPC1769 (Cortex-M3) + LPCOpen chip/board libraries             │
└─────────────────────────────────────────────────────────────────────────────────┘
```

**Main loop** (`App/main.c`): `systemInit → initMain → init drivers → initDefaultMem → flash → CAN → IO → dictionary → processes`, then a non-blocking loop that reads inputs, runs and post-processes the process list, refreshes outputs and serves the CAN TX/RX queues.

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| Language | C (C99), GNU ARM toolchain |
| MCU | NXP LPC1769 — ARM Cortex-M3 @ 120 MHz |
| SDK | LPCOpen — `lpc_chip_175x_6x` + `lpc_board_nxp_lpcxpresso_1769` |
| IDE | LPCXpresso / MCUXpresso (Eclipse CDT project) |
| Networking | CAN 2.0B, J1939-style protocol (PGN/SPN, 29-bit IDs) |
| Display | HD44780 20x4 character LCD |
| Storage | On-chip flash (IAP) + SPI flash |
| Debug | UART debug console, J-Link |

---

## Repository Structure

```
ConsolaAirPlanter1769/
├── App/
│   ├── main.c                 # Entry point and cooperative main loop
│   ├── appProcess.c           # Application process registration
│   ├── appConfigDef.h         # Feature flags (diagnostics, TX buffer, …)
│   ├── appProcessDef.h        # Common app definitions and defaults
│   ├── Admin/                 # Generated config tables (CAN, IO, vars, alarms)
│   └── AppProcess/            # Screens, dosing, speed, motor, fertilizer, alarms
├── Commons/                   # Reusable, product-agnostic framework
│   ├── Communication/         # CAN base, ECU message & network managers, PDU
│   ├── Dictionary/            # Signal/variable dictionary, diagnostics
│   ├── Processes/             # Generic process framework & scheduler
│   ├── SpecificFunctions/     # PID, filters, keypad, buzzer, window manager
│   ├── LowIOTypes/            # I/O manager and I/O type definitions
│   ├── Hal/ Timers/ Utils/    # HAL, soft timers, flash memory, debug, types
│   └── AlarmManager/          # Alarm engine and tables
└── Drivers/
    ├── LowDrivers/            # CAN, ADC, PWM, capture, GPIO IRQ, SPI, UART, RTC, WDT, IAP
    ├── IOConfig/              # Pin mapping, PWM/frequency configuration, system init
    ├── lcd.c/.h               # HD44780 LCD driver
    ├── expanderIO.c/.h        # I/O expander driver
    └── flashSpi.c/.h          # SPI flash driver
```

---

## CAN Communication

The device speaks a **J1939-inspired** protocol over classical CAN:

- **29-bit identifiers** with priority, PGN and source address.
- **Address claiming** and **keep-alive** for node discovery and liveness.
- **Request / response** pattern plus **ACK/NACK** handshaking.
- **Signal dictionary** where every PGN/SPN is described once and reused by the CAN, I/O and GUI layers.
- **Fast-packet** and **multi-packet** transports for payloads larger than 8 bytes.
- Groups covered include ECU info/version, dosing, motor data, pressure/RPM/speed sensors, alarms, calibration commands, forced values and diagnostics.

---

## Getting Started

### Prerequisites

- **LPCXpresso IDE** or **MCUXpresso IDE** (Eclipse-based).
- LPCOpen libraries for the LPC175x/6x family:
  - `lpc_chip_175x_6x`
  - `lpc_board_nxp_lpcxpresso_1769`
- A **J-Link / LPC-Link** debug probe and the LPC1769 board.

### Build

1. Import the `ConsolaAirPlanter1769` project into LPCXpresso/MCUXpresso.
2. Make sure the LPCOpen chip and board library projects above are in the workspace and linked.
3. Select the **Debug** configuration and build.
4. Flash the generated `.hex` / `.bin` via J-Link (`script.jlink`) or your preferred programmer.

Configuration flags (diagnostics, CAN TX buffer, test mode, bootloader, debug traces) live in `App/appConfigDef.h`.

---

## Status & Roadmap

- [x] Cooperative scheduler and process framework
- [x] CAN J1939-style stack with address claiming and ACK/NACK
- [x] Speed sensing from radar and wheel, with calibration and filtering
- [x] Seed / fertilizer dosing with motor feedback
- [x] Alarm management and persistent configuration
- [x] 20x4 LCD window manager and menu-driven HMI
- [ ] Automated host-side unit tests for the `Commons/` layer
- [ ] Screenshots and a short demo video

---

## Author

**Mauro Pivetta** — Embedded firmware & industrial automation

- GitHub: [@maurop25984](https://github.com/maurop25984)
- Email: [maurofpivetta@gmail.com](mailto:maurofpivetta@gmail.com)
- **GitHub:** [maurop25984](https://github.com/maurop25984)

---

## License

Copyright © LEAF Agrotonic SRL. All rights reserved.
This repository is shared for **portfolio and demonstration purposes**. The firmware is proprietary; contact the author for licensing or collaboration.
