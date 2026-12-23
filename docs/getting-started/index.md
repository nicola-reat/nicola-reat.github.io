# Getting started

## What is this?

A set of boards for a race car that all live on one CAN bus, plus a Windows
app to manage them:

| Project | What it is |
|---------|------------|
| [CAN_GAUGE](../can-gauge/index.md) | Round display gauge: a 0-5 V sensor or any CAN signal |
| [CAN_PDM](../can-pdm/index.md) | Power distribution module: protected outputs instead of fuses and relays |
| [BusWrench](../buswrench/index.md) | Windows app: bus scan, firmware update over CAN, configuration |

The boards share one [protocol](../protocol/index.md): any board that answers
the same few frames can be found, updated and configured by BusWrench.

## What you need

- A board, for example a CAN_GAUGE
- 12 V supply and a CAN bus with 120 Ω termination at both ends
- A Windows PC with [BusWrench](../buswrench/install.md)
- A USB-CAN adapter, see [USB-CAN adapters](adapters.md)

## Quick start

1. With a PCAN-USB install the PEAK driver (CANable, WeAct and CAN_PDM need
   none), and
   [download BusWrench](https://github.com/nicola-reat/BusWrench/releases/latest).
2. Wire the board: 12 V, GND, CAN H, CAN L.
3. Connect the adapter to the bus and start BusWrench: the status box in the
   sidebar turns green.
4. Press **Scan**: the board appears as a card. A new CAN_GAUGE is node `0x45`
   at 500 kbit/s.
5. If needed, [update the firmware](../buswrench/usage.md) to the latest
   release.
6. Open **Configuration**, change the settings, press **Send to board** and
   check the result.
7. Press **Save on board** to keep the settings after a power off.

!!! tip "The board does not answer"
    It is almost always at another bus speed. The start-up screen of a gauge
    shows it (`FW 1.1.0   ID 0x45   500k`): set the same speed in the
    BusWrench settings and scan again.

## Disclaimer

!!! warning "Hobby projects"
    These are hobby designs built for a race car, for track and off-road use.
    They are shared as they are, without any warranty: use them at your own
    risk. The author is not responsible for damage or injury caused by their
    use.
