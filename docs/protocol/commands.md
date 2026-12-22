# Commands and replies

## Commands (PC → board)

| Code | Name | Payload |
|------|------|---------|
| `0x01` | SCAN | |
| `0x10` | BEGIN | file size (u32) |
| `0x11` | CRC | CRC32 of the whole file (u32) |
| `0x12` | BLOCK_END | block number (u16), length (u16) |
| `0x13` | FINISH | |
| `0x14` | ABORT | |
| `0x15` | ENTER_BOOT | |
| `0x20` | DETAILS | |
| `0x21` | REBOOT | |
| `0x22` | IDENTIFY | |
| `0x23` | ROLLBACK | |
| `0x30` | PARAM_READ | parameter, index |
| `0x31` | PARAM_WRITE | parameter, index, value (u32) |
| `0x32` | PARAM_SAVE | |
| `0x33` | PARAM_RESET | |

## Replies (board → PC)

| Code | Name | Payload |
|------|------|---------|
| `0x80` | HEARTBEAT (every second) | state, firmware major/minor/patch |
| `0x81` | INFO_A | chip, hardware letter, firmware major/minor/patch |
| `0x82` | INFO_B | unique ID (6 bytes) |
| `0x90` | BEGIN_ACK | status |
| `0x92` | BLOCK_ACK | block number (u16), status |
| `0x93` | FINISH_ACK | status |
| `0x95` | BOOT_ACK | status |
| `0xA0` | DETAIL_A | uptime in seconds (u32), reset reason, CAN TX errors, CAN RX errors |
| `0xA1` | DETAIL_B | temperature (i8, `0x80` = not available), year-2000, month, day, hour, minute of the build |
| `0xA2` | DETAIL_C | git hash (u32), "uncommitted changes" flag |
| `0xA3` | PART_A | slot (0/1), flags, address/64 KB, size/64 KB, used KB (u16) |
| `0xA4` | PART_B | slot (0/1), firmware major/minor/patch (`0xFF` = none) |
| `0xA5` | ACTION_ACK | command, result (`0` ok, `1` failed) |
| `0xB0` | PARAM_VALUE | parameter, index, value (u32) |
| `0xB1` | PARAM_ACK | command, parameter, status |

Status: `0` OK, `1` RETRY, `2` TOO_BIG, `3` BUSY, `4` FLASH, `5` INVALID,
`6` UNKNOWN (the board does not know this parameter).

PART_A flags: bit 0 = running now, bit 1 = starts at next boot, bit 2 = valid
image found. Reset reasons: `1` power on, `2` external reset, `3` software,
`4` crash, `5` watchdog, `6` brown-out, `7` other, `0` unknown.

## Update sequence

1. `ENTER_BOOT` → `BOOT_ACK`
2. `BEGIN` (size) and `CRC` → the board prepares the spare partition → `BEGIN_ACK`
3. For every block: 32 data frames on `0x700 + node`, then `BLOCK_END` → `BLOCK_ACK`
4. `FINISH`: the board checks size, CRC and image, selects the new
   partition → `FINISH_ACK` → restart

If the cable is unplugged or the PC closes in the middle of an update, the
board cancels after 10 seconds and keeps its old firmware.

Every update goes to the partition that is **not** running, so `ota_0` and
`ota_1` alternate. The previous firmware stays in the other partition and can
be started again with the rollback action.

## Details

`DETAILS` is answered with 7 frames: `DETAIL_A`, `DETAIL_B`, `DETAIL_C`, and a
`PART_A` + `PART_B` pair for each of the two partitions. The Details page asks
for them every 2 seconds while it is open (never during an update).

A CAN_PDM adds one more frame, `DETAIL_FRAM` (`0xA6`): state of the two
parameter copies in its FRAM (`0` empty, `1` valid, `2` damaged), the copy in
use (`0` A, `1` B, `0xFF` none) and the save counter of each copy (16 bits
each, LSB first).


## Adding your own board

A board takes part in the update if its firmware:

1. uses a node ID of its own (`0x600/0x680/0x700 + node`);
2. answers `SCAN` with `INFO_A` and `INFO_B`, and sends the heartbeat;
3. implements `BEGIN`, `CRC`, `BLOCK_END`, `FINISH` and `ABORT`.

To also use the Details page and the actions, the board answers `DETAILS`
(frames `0xA0`...`0xA4`) and `REBOOT`, `IDENTIFY`, `ROLLBACK` (answer `0xA5`).
These are optional: a board that does not know them simply stays at "-".

To use the Configuration page, the board sends the sensor frame
(`0x500 + node`) and answers the parameter commands (`PARAM_READ`,
`PARAM_WRITE`, `PARAM_SAVE`, `PARAM_RESET`). A parameter the board does not
have is answered with status `6` (UNKNOWN).

[`can_node.c`](https://github.com/nicola-reat/CAN_GAUGE/blob/main/FW/CanGauge/main/can_node.c) in the CAN_GAUGE
firmware is a complete example for the ESP32-S3 (ESP-IDF).
