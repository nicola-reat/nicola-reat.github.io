# Sensor frame

A gauge board sends its value by itself, every 100 ms by default (the period
can be changed, 20 to 500 ms). The frame has 6 bytes and no command byte. It
is not sent while a firmware update is running.

| Byte | Content |
|------|---------|
| 0-1 | value × 10 (i16, `FF FF` = no valid value yet). `C8 00` = 20.0 |
| 2-3 | voltage at the connector, in mV (u16) |
| 4 | flags: bit 0 no valid value (sensor fault, or no CAN signal), bit 1 low alarm, bit 2 high alarm, bit 3 very low alarm, bit 4 no CAN signal |
| 5 | counter, grows at every frame (0..255): it stops if the board stops |

Example: `0x545  C8 00  D0 07  00  2A` = 20.0, 2000 mV, no flags, frame 42.
While the sensor is in fault, or has no valid value, all the alarms are off
and only bit 0 is set (bit 0 and bit 4 when the CAN signal is missing). The
value can be negative: whether it is valid is told by bit 0, not by `FF FF`.

With the CAN source the value comes from the chosen frame, and bytes 2-3 still
carry the voltage of the 0-5 V input.
