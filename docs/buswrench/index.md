# BusWrench

![BusWrench](../images/buswrench-logo.png){ width="420" }

Windows desktop tool (Qt 6 / QML) that talks to the boards of the car through a
USB-CAN adapter. It finds the boards on the bus, updates their firmware
entirely over CAN (no USB cable, no programmer), shows their details and lets
you change every setting without recompiling.

[Download :material-download:](https://github.com/nicola-reat/BusWrench/releases/latest){ .md-button .md-button--primary }
[Source on GitHub](https://github.com/nicola-reat/BusWrench){ .md-button }

## Features

- Bus scan: finds every node and shows chip, node ID, firmware version,
  hardware revision and unique ID. Online/offline status in real time.
- Firmware update over CAN for the ESP32-S3 (OTA, two application
  partitions, the running firmware is never touched while updating).
- Safe transfer: blocks of 256 bytes, an acknowledgement for each block,
  automatic retries, timeouts, CRC32 check of the whole image before the
  new firmware is activated.
- **Details page** for each board: identity (name, node, chip, hardware,
  firmware, UID, build date, git commit), state and bus (last contact,
  frames, uptime, last reset reason, CAN error counters, chip temperature)
  and the two OTA flash partitions (version, address, used space, which
  one is running).
- **Actions** on a board: reboot, identify (the board blinks its display to
  recognize it among several ones) and rollback to the firmware stored in
  the other partition.
- **Configuration page for the CAN_PDM**, opened automatically when the
  selected board is a PDM: outputs (limits, priority, key, live current and
  an ON / OFF button), protection thresholds, CAN (node, speed, telemetry),
  keypad. See [CAN_PDM › Configuration](../can-pdm/configuration.md).
- **Configuration page** for the gauge boards, with five tabs:
  - *Sensor*: calibration table (2 to 16 points, voltage to value) with a
    curve graph where the points can be dragged, live value and voltage,
    filter time and fault limits.
  - *Display*: name, unit, icon, decimals, brightness and what to show when
    the sensor is in fault (`- - -` or the last valid value).
  - *Alarms*: three alarms (low, very low, high), each with enable,
    threshold, hysteresis and delay, plus "ignore the alarms for the first
    seconds after power on". The live state comes from the board.
  - *CAN*: change the node ID and the bus speed of the board, period of the
    sensor frame, and a live view of the sensor frame byte by byte.
  - *Input*: where the value of the gauge comes from, the 0-5 V sensor or a
    signal of any CAN frame (11 or 29-bit ID). The ID is typed or picked from
    a list of the IDs seen on the bus; the 8 data bytes of that frame are
    shown live and a click on a byte chooses where the value starts. Length,
    byte order (Intel / Motorola), sign, factor, offset and timeout complete
    the signal, and a preview shows the value computed with the settings on
    screen next to the value shown by the gauge. Also: scale of the ring, big
    number in the center (percentage or value) and peak memory, with the live
    lowest/highest value and a reset button. Boards with an older firmware
    are detected and the tab is disabled.
  - Values are written to the board (they work at once), then saved in its
    permanent memory (NVS), or restored to the factory values.
- **Settings page**: CAN bitrate (125 / 250 / 500 / 1000 kbit/s, applied by
  reconnecting the adapter), automatic rescan after an update, the list
  of known nodes with their name and icon, and the language (English or
  Italian, applied at once; the first time it follows Windows).
- Custom icons: copy your own SVG/PNG files in the icon folder and pick them
  for each node.
- Notifications (toast) for settings, actions and the result of an update.
- DBC file for [SavvyCAN](https://www.savvycan.com/) to decode the frames
  while you watch the bus: it is in the CAN_GAUGE repository
  ([`FW/Can_gauge_DB.dbc`](https://github.com/nicola-reat/CAN_GAUGE/blob/main/FW/Can_gauge_DB.dbc)),
  with the sensor frame and every parameter.

## Supported boards

| Board | Update over CAN | Details and actions | Configuration |
|-------|-----------------|---------------------|---------------|
| [CAN_GAUGE](../can-gauge/index.md) | working | working | working |
| [CAN_PDM](../can-pdm/index.md) | working (bench) | working, with FRAM state and erase | working (bench) |

## Adapters

PEAK PCAN-USB, the cheap slcan adapters (CANable, WeAct USB2CANFD) and the
USB port of a CAN_PDM: see [USB-CAN adapters](../getting-started/adapters.md).

## Planned

- Keypad page: the settings of the Blink Marine keypad, shared by both PDMs.
- CAN_PDM 1.2.0: inputs and output modes (blinking, momentary key, retry) on
  the configuration page, together with the firmware.

See the [changelog](changelog.md).
