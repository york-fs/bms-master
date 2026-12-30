# Battery Management System Master Board

![Revision](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fyork-fs.github.io%2Fbms-master%2Finfo.json&query=%24.revision&label=Revision)
![Pad Count](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fyork-fs.github.io%2Fbms-master%2Finfo.json&query=%24.pad_count&label=Pad%20Count)
![Via Count](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fyork-fs.github.io%2Fbms-master%2Finfo.json&query=%24.via_count&label=Via%20Count)
![ERC Status](https://img.shields.io/endpoint?url=https%3A%2F%2Fyork-fs.github.io%2Fbms-master%2Ferc.json)
![DRC Status](https://img.shields.io/endpoint?url=https%3A%2F%2Fyork-fs.github.io%2Fbms-master%2Fdrc.json)

The BMS master (AMS) board. It reads the Rev F segments through an isolated daisy chain ring, measures pack current, and
holds the AMS and IMD shutdown latches that used to be on the Latching Board. It has the same 140 x 60 mm outline and
mounting holes as the Bender IR155 IMD, so the two can be stacked.

## Features

* **Isolated Daisy Chain Ring to the Segments** (BQ79600-Q1 and Wurth 74942302)
* **AMS and IMD Shutdown Latches**
  * Separate relays. After a trip, reset with the reset buttons
  * 2.4 s hardware light test at power-up, which also closes each latch if its OK signal is high
  * The IMD latch works without the microcontroller
* **STM32G474 Microcontroller with Hardware Watchdog**
  * 16 MHz crystal. Rev B used 8 MHz, so set `HSE_VALUE` and the PLL to match
* **14-pin STDC14 Programming Header**, the same as on charger-distribution
* **Two CAN Buses**: car CAN (CAN FD capable) and IVT-S shunt
* **Two Hall Effect Current Sensor Inputs** as a backup to the shunt
* **eFuse and TVS Protected 12 V Input**

This board must be conformal coated to meet EV 4.3.6.

![Render Preview](docs/render.jpg)

## Cloning

A recursive clone must be used to download the `kicad-library` repository:

    git clone --recursive https://github.com/york-fs/bms-master.git
