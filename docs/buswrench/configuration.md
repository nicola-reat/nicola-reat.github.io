# Configuration

The Configuration page works on the board selected in the Devices page and
changes with the board: a CAN_PDM gets its own page, described in
[CAN_PDM › Configuration](../can-pdm/configuration.md). For a gauge it has
five tabs:

| Tab | What it sets |
|-----|--------------|
| **Sensor** | calibration table with a curve graph, filter time, fault limits, live value and voltage |
| **Display** | name, unit, icon, decimals, brightness (live), what to show on a sensor fault |
| **Alarms** | low, very low and high alarm, startup time; live state from the board |
| **CAN** | node ID, bus speed, period of the sensor frame, live view of the frame |
| **Input** | source of the value (sensor or CAN signal), ring scale, big number, peak memory |

## Buttons

- Select a gauge card in the Devices page, then open **Configuration**: the
  page works on the selected board.
- **Read from board** reads all the values, **Send to board** checks
  them and sends them (the board uses them at once), **Save on board**
  writes them in the permanent memory, **Factory** restores the factory
  values (it asks for a confirmation first).
- If a value is not valid nothing is sent and a message tells which one.
- **Change the node ID** in the *CAN* tab: the new ID is saved in the board,
  the board restarts, and the app scans again. Change the ID with only one
  board at a time on the bus: two boards with the same ID disturb each other.
  A new board has the default ID `0x45`.
- **Take the value from the bus** in the *Input* tab: choose *CAN*, pick the
  ID from the list (or type it, tick *Extended ID* for a 29-bit one), click
  the first byte of the value and set length, order, sign, factor and offset
  until the preview shows the right number. Then **Send to board**, check the
  display, and **Save on board**.

## Input tab

The Input tab reads the value from another device on the bus. Step by step
guide: [Value from the CAN bus](../can-gauge/can-input.md).

Boards with a firmware older than 1.1.0 do not know these settings: BusWrench
detects it and disables the tab.
