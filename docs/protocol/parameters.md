# Parameters

The Configuration page uses `PARAM_READ`, `PARAM_WRITE`, `PARAM_SAVE` and
`PARAM_RESET`:

- `PARAM_WRITE` is answered with `PARAM_ACK`; the value works at once but only
  in RAM, so it is lost at power off.
- `PARAM_SAVE` writes the current values in the permanent memory (NVS).
- `PARAM_RESET` restores the factory values and erases the saved ones. The
  node ID is not changed.
- The parameter commands are refused with `BUSY` while an update is running.

The table below is for the CAN_GAUGE. `0x04` NODE_ID and `0x0A` CAN_BITRATE
are common to every board; the CAN_PDM numbers its own parameters from `0x50`
(the CAN_PDM saves in FRAM, not NVS): see
[CAN_PDM › Configuration](../can-pdm/configuration.md#parameter-list).

| Param | Name | Index | Value |
|-------|------|-------|-------|
| `0x01` | FILTER_MS | | filter time, 50..10000 ms |
| `0x02` | LOW_MV | | fault limit, sensor below this voltage (mV), must be lower than HIGH_MV |
| `0x03` | HIGH_MV | | fault limit, sensor above this voltage (mV) |
| `0x04` | NODE_ID | | new node ID, 1..0x7F. Saved at once, active after a reboot |
| `0x05` | NAME | 0..2 | name of the gauge, 4 characters per frame, 12 bytes at most |
| `0x06` | UNIT | 0 | unit, 4 bytes (UTF-8, "°C" is 3 bytes) |
| `0x07` | DECIMALS | | digits after the point, 0..2 |
| `0x08` | FAULT_MODE | | on fault: `0` = "- - -" blinking, `1` = last valid value |
| `0x09` | SENSOR_PERIOD | | period of the sensor frame, 20..500 ms |
| `0x0A` | CAN_BITRATE | | bus speed in kbit/s (125, 250, 500, 1000). Saved at once, active after a reboot |
| `0x0B` | BRIGHTNESS | | backlight, 5..100 % |
| `0x0C` | ICON | | icon above the name (ID of an icon built into the firmware) |
| `0x0D` | MAIN_VALUE | | big number in the center: `0` = percentage, `1` = value with its unit |
| `0x0E` | PEAK_MODE | | peak shown on the display: `0` = none, `1` = highest, `2` = lowest |
| `0x10` | TABLE_N | | number of points of the calibration table, 2..16. Writing it applies the points sent before |
| `0x11` | TABLE_POINT | point | voltage in mV (low 16 bits) and value × 10 (high 16 bits, signed). Voltages must increase |
| `0x20` | ALARM_ENABLE | alarm 0..2 | `0` off, `1` on |
| `0x21` | ALARM_THRESHOLD | alarm | threshold × 10 |
| `0x22` | ALARM_HYST | alarm | hysteresis × 10 |
| `0x23` | ALARM_DELAY | alarm | delay in tenths of a second, 0..600 |
| `0x24` | ALARM_STARTUP | 0 | seconds after power on in which the alarms are ignored, 0..60 |
| `0x40` | INPUT_SOURCE | | `0` = 0-5 V sensor, `1` = signal of a CAN frame |
| `0x41` | INPUT_CAN_ID | | ID of the frame; bit 31 = 1 for a 29-bit (extended) ID |
| `0x42` | INPUT_LAYOUT | | byte 0 = start bit (0..63, DBC numbering), byte 1 = length (1..32), byte 2: bit 0 = Motorola, bit 1 = signed |
| `0x43` | INPUT_FACTOR | | `value = raw × factor + offset`; the 4 bytes are a float (IEEE 754) |
| `0x44` | INPUT_OFFSET | | float (IEEE 754) |
| `0x45` | INPUT_TIMEOUT | | no frame for this time (50..10000 ms) = "NO SIGNAL" |
| `0x46` | RING_MIN | | CAN source: value of the empty ring × 10 (i32) |
| `0x47` | RING_MAX | | CAN source: value of the full ring × 10 (i32) |
| `0x48` | PEAK | 0..1 | read: `0` = lowest, `1` = highest value × 10 since power on (`INVALID` if none yet). Write: reset both |

A firmware that does not know a parameter answers `UNKNOWN`: this is how
BusWrench sees an older gauge and disables the Input tab.

Alarms: `0` = low (value below the threshold), `1` = very low (below),
`2` = high (above). The hysteresis is the distance the value must go back
from the threshold before the alarm switches off: with threshold 12.0 and
hysteresis 1.0 the alarm is on below 12.0 and off above 13.0.
