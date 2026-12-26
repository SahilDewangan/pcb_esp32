# Custom ESP32-C3 PCB 

## Overview
A custom KiCad PCB built around the ESP32-C3-WROOM-02-H4 for IoT sensing and local storage. It features:

- USB-C power and programming
- Li-ion battery charging 
- Temperature, humidity, pressure, light and sound sensing
- microSD card and 4 MB flash storage

![3D view of the board](images/ESP32.png)

## Hardware Overview
### Power

* USB-C port (SS-52400-002): supplies 5 V and carries USB data. Only USB 2.0 is used.
* MCP73871: Li-ion battery charger with load sharing, so USB can power the board while charging the battery.
* LM1117MPX-3.3: voltage regulator that provides the 3.3 V rail.
* 0ZCH0110AF2E: resettable polyfuse that limits excess current from USB.
* B2B-PH-SM4-TB: 2-pin JST PH connector for the battery.

### Controller, USB and storage

* ESP32-C3-WROOM-02-H4: main microcontroller module with built-in Wi-Fi and Bluetooth.
* CP2102N: USB-to-UART bridge that lets a computer communicate with the ESP32.
* USBLC6-2SC6: protects the USB lines from electrostatic discharge.
* GSD090012SEU: push-push microSD card socket, connected over SPI.
* W25Q32JVSSIQ: 32 Mbit (4 MB) NOR flash memory, connected over SPI.

### Sensors

* BME280: measures temperature, humidity and pressure, and communicates over I²C.
* CMC-5042PF-AC: microphone that picks up sound.
* MAX4466EXK: amplifies the microphone signal.
* TEMT6000X01: phototransistor that senses ambient light.

### User interface

* USLPT2819DT2TR: two push buttons, for boot and reset.
* 4-pin header: connects an OLED display.
* 5-pin header: breaks out 3.3 V, GPIO8, GPIO18, GPIO19 and ground.

## Schematic

[View the schematic (PDF, 4 pages)](ESP32.pdf)

## PCB Layout

![PCB Layout](images/ESP32_LAYOUT.png)

## Files

| File | Description |
|---|---|
| [`ESP32.kicad_pro`](ESP32.kicad_pro) | KiCad project (open this first) |
| [`ESP32.kicad_pcb`](ESP32.kicad_pcb) | PCB layout |
| [`ESP32.kicad_sch`](ESP32.kicad_sch) | Main schematic |
| [`ESP32-C3-02.kicad_sch`](ESP32-C3-02.kicad_sch) | ESP32-C3 schematic sheet |
| [`sensors.kicad_sch`](sensors.kicad_sch) | Sensors schematic sheet |
| [`user_interface.kicad_sch`](user_interface.kicad_sch) | User interface schematic sheet |
| [`ESP32.pdf`](ESP32.pdf) | Schematic as PDF |
| [`ESP32.csv`](ESP32.csv) | Bill of materials |
| [`gerbers.zip`](gerbers.zip) | Manufacturing files |
| [`images/`](images/) | Board images |

## Tools Used

- **KiCad:** Schematic design, PCB layout and 3D rendering