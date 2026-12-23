# Changelog

## 1.2.0 (planned)

- Keypad page: the settings of the Blink Marine keypad, shared by both PDMs.
- CAN_PDM 1.2.0: digital and analog inputs and output modes on the
  configuration page.

## 1.1.0

- STM32 boards: firmware update over the CAN bootloader, Details page with
  the flash slots, **Enter bootloader**, rollback.
- CAN_PDM configuration page: outputs, protection, keypad, node, telemetry
  and CAN speed; outputs switched from the PC; FRAM state and erase on the
  Details page.
- Values of the PDM checked while typing, with the same rules as the
  firmware: wrong field in red with the reason, nothing sent until it is
  fixed.
- USB-CAN adapters: besides the PEAK PCAN-USB, the slcan adapters (CANable,
  WeAct USB2CANFD) and the USB port of a CAN_PDM. Choice in Settings.
- After **Reboot** the board is looked for again by itself; the update
  progress bar and the save counter of the FRAM are refreshed at once.
- Version of BusWrench and of Qt in Settings.
- Window size fixed.

## 1.0.0

First release: PCAN-USB, bus scan, firmware update of the ESP32-S3 boards
(CAN_GAUGE) with rollback, Details page, gauge configuration with the Input
tab, English and Italian, Windows zip.

Download: [latest release](https://github.com/nicola-reat/BusWrench/releases/latest) · [all versions](https://github.com/nicola-reat/BusWrench/releases).
