# Protocol

The protocol shared by BusWrench and every board.

Standard 11-bit CAN IDs, 500 kbit/s (configurable), little endian. (Only the
protocol of BusWrench uses 11-bit IDs: a gauge can read its value from a 29-bit
frame of another device.) Each node
has an ID (for example `0x45`), and the IDs of the protocol are derived from it:

| ID | Direction | Content |
|----|-----------|---------|
| `0x500 + node` | board → all | Sensor value, sent by the board by itself (default every 100 ms) |
| `0x600` | PC → all | Broadcast. Only `SCAN` is accepted |
| `0x600 + node` | PC → board | Commands |
| `0x680 + node` | board → PC | Replies and heartbeat |
| `0x700 + node` | PC → board | File data, 8 bytes per frame |

The first data byte of every frame tells what it is (a command or a message);
the other bytes are its parameters. Commands are accepted only on the ID of the
node, never in broadcast (only `SCAN` is), so a command can never reach all the
boards at the same time. The sensor frame is the exception: it has no command
byte (see below).

## Pages

- [Commands and replies](commands.md): scan, update, details, actions
- [Sensor frame](sensor-frame.md): the value sent by a gauge
- [Parameters](parameters.md): every setting that can be read and written

## Files

- [`can_update_proto.h`](https://github.com/nicola-reat/CAN_GAUGE/blob/main/FW/CanGauge/main/can_update_proto.h):
  IDs and codes, shared by PC and firmware
- [`Can_gauge_DB.dbc`](https://github.com/nicola-reat/CAN_GAUGE/blob/main/FW/Can_gauge_DB.dbc):
  DBC file for [SavvyCAN](https://www.savvycan.com/) with every frame and parameter
