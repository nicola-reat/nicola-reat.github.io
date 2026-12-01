# Changelog

## 1.1.0

- Value of the gauge from a signal of any CAN frame (11 or 29-bit ID),
  described like in a DBC: start bit, length, Intel/Motorola, signed, factor,
  offset. Timeout with `NO SIGNAL` on the display.
- Scale of the ring for the CAN source (empty / full ring), also inverted.
- Big number in the center: percentage or value with its unit.
- Lowest and highest value since power on, shown on the display and readable
  and resettable from BusWrench.
- Sensor frame: bit 4 = no CAN signal.
- New parameters `0x0D`, `0x0E`, `0x40`..`0x48`.

## 1.0.0

First release: 0-5 V sensor with calibration table and fault detection,
alarms, round display with ring, icons and start-up screen, configuration and
firmware update over CAN with automatic rollback, diagnostics.

All versions: [releases page](https://github.com/nicola-reat/CAN_GAUGE/releases).
