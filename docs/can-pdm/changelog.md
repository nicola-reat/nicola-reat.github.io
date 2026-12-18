# Changelog

## 1.1.0

- CAN bootloader (bootloader 1.0.0): firmware update from BusWrench,
  APP / DOWNLOAD / BACKUP slots with CRC32, rollback, repair after a power
  loss, outputs off while it runs.
- BusWrench protocol in the firmware: scan, heartbeat, details (uptime, reset
  reason, CAN errors, temperature, build date, slots), reboot, identify.
- Independent watchdog, refreshed only when every critical task is alive;
  firmware not started again after 3 crashes in a row.
- Robustness fixes.

## 1.0.0

First version, tested on the car with two boards: nine outputs with current
measurement, per-channel faults, load shedding, Blink Marine keypad, LEDs on
the board, CAN telemetry every 100 ms.

Source: [github.com/nicola-reat/CAN_PDM](https://github.com/nicola-reat/CAN_PDM).
