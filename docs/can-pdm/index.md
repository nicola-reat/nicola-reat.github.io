# CAN_PDM

![status](https://img.shields.io/badge/status-v1%20on%20the%20car-F5A524)
![MCU](https://img.shields.io/badge/MCU-STM32F446-E8266E)

## What is it?

A power distribution module: it replaces fuses and relays with protected
electronic outputs, switched over CAN and from a keypad. Two identical boards
run on the car, one at the front and one at the rear; each one gets its own
identity in the firmware.

## Features

- **9 outputs** with Infineon PROFET smart switches: 3 high current
  (BTS7002), 2 medium (BTS7004), 4 low (BTS7008, dual channel)
- **Protections**: overcurrent, inrush, short circuit, temperature,
  undervoltage. A fault switches the output off; sending the command again
  resets it.
- **Blink Marine keypad** over CAN: every button drives an output, the keypad
  LEDs show the state
- **One bicolor LED per output** on the board: green when the output is on and
  OK, red when there is a problem, with a different number of blinks for each
  fault
- **Status on the bus** every 100 ms: state, currents, voltages, temperatures
  and faults of every output
- Drives fuel pumps, fans, heating, cabin fans and lights

## Status

Version 1 is tested on the race car with two modules. Next steps:

- [ ] Parameters saved in the on-board FRAM instead of the firmware
- [ ] Configuration from [BusWrench](../buswrench/index.md)
- [ ] Firmware update over CAN (bootloader)

## Source

Schematic, PCB, thermal simulations, enclosure, DBC and firmware:
[github.com/nicola-reat/CAN_PDM](https://github.com/nicola-reat/CAN_PDM).
