# CAN_GAUGE

![firmware](https://img.shields.io/badge/firmware-1.1.0-22C55E)
![MCU](https://img.shields.io/badge/MCU-ESP32--S3-1E7BFF)
![status](https://img.shields.io/badge/status-testing%20on%20the%20car-F5A524)

## What is it?

A small board with a 1.85" round display that shows one value of the car and
puts it on the CAN bus. The value comes from a 0-5 V sensor wired to the board,
or from a signal that another device already sends on the bus.

It was built for the fuel tank of the E36. The tank sits in the boot, and the
anti-slosh foam inside it made it hard to see how much fuel was left every
time. Now the gauge is fixed **on the inside of a window** and the level is
read from outside at a glance. Several gauges can live on the same bus (fuel, oil pressure, ...):
every board has its own node ID, name, unit and icon.

<div class="grid" markdown>
![Level OK](../images/gauge55.png){ width="230" }
![Low level alarm](../images/gauge30.png){ width="230" }
</div>

!!! info "New in 1.1.0"
    The value can be read from **any CAN frame**, 11 or 29-bit ID: for example
    the coolant temperature sent by the ECU. See
    [Value from the CAN bus](can-input.md).

## Features

- [0-5 V sensor](sensor.md) with a calibration table of 2 to 16 points,
  filter and fault detection
- [Value from the CAN bus](can-input.md), from 11 or 29-bit frames
- [Three alarms](alarms.md) with threshold, hysteresis and delay
- [Display](display.md): ring of 36 segments, icon, name, big number,
  peak memory
- Configuration and [firmware update over CAN](update.md) with
  [BusWrench](../buswrench/index.md), automatic rollback

**On the bus**

- **Speed** 125, 250, 500 or 1000 kbit/s (default 500), set from BusWrench.
- The value is sent every 100 ms by default (20 to 500 ms), together with the
  voltage, the alarm flags and a frame counter.
- **Configuration over CAN**: every setting of this page. Values work at once
  and can be saved in the permanent memory (NVS) or reset to the factory values.
- **Firmware update over CAN** with 256-byte blocks, an acknowledgement for each
  block, retries and a CRC32 check of the whole image. Two OTA partitions: the
  running firmware is never touched, and a new firmware that does not prove it
  works is **rolled back by itself** (see [Update over CAN](update.md)).
- **Diagnostics**: uptime, reset reason, CAN error counters, temperature,
  flash partitions and git commit of the running firmware, readable from the PC.
- **Remote actions**: reboot, identify and manual rollback.

## Quick setup

| Step | What to do |
|------|------------|
| 1 | Wire 12 V, GND, CAN H, CAN L and the sensor (see [Hardware](hardware.md)) |
| 2 | Open BusWrench, press **Scan**: the gauge appears as `0x45` |
| 3 | **Configuration › Sensor**: write the calibration points of your sensor |
| 4 | **Send to board**, check the display, then **Save on board** |

!!! warning "Two gauges, same ID"
    Every new board starts as `0x45`. Connect one new board at a time and
    change its node ID before adding the next.

## Source

Schematic, PCB, enclosure and firmware:
[github.com/nicola-reat/CAN_GAUGE](https://github.com/nicola-reat/CAN_GAUGE).
