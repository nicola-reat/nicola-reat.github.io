# USB-CAN adapters

BusWrench talks to the bus through a USB-CAN adapter connected to the PC.

| Adapter | Status | Driver | Notes |
|---------|--------|--------|-------|
| PEAK PCAN-USB | :material-check: supported | [PEAK driver](https://www.peak-system.com/) (PCAN-Basic) | Tried first by the automatic search |
| CANable 1.0 / 2.0 | :material-check: supported | none (COM port) | slcan firmware |
| WeAct USB2CANFD V1 / V2 | :material-check: supported | none (COM port) | slcan firmware |
| [CAN_PDM](../can-pdm/index.md) on its USB port | :material-check: supported | none (COM port) | The PDM is the adapter *and* a board |
| Any other slcan adapter | :material-check: supported | depends | Choose its COM port by hand |

The *candleLight* (gs_usb) firmware of the CANable creates no COM port and is
not supported: flash the slcan firmware.

## Choosing the adapter

**Settings › Adapter** opens the list:

- **Automatic** (default): a PEAK PCAN-USB first, then the slcan adapters
  BusWrench knows by their USB IDs (CANable, WeAct, CAN_PDM).
- **PEAK PCAN-USB**: only the PEAK.
- **A COM port**: the slcan adapter on that port, also one BusWrench does not
  know.

The choice is saved. BusWrench connects by itself and reconnects if the cable
is unplugged; the status box in the sidebar shows the adapter in use, for
example `CANable 2.0 · COM5 | 500 kbit/s`.

## Speed

Choose the bus speed in **Settings › Speed** (125, 250, 500 or 1000 kbit/s)
and press **Apply and reconnect**.

!!! note
    The speed must be the same for the adapter and every board on the bus.
    With a CAN_PDM as adapter the bus runs at the speed saved in the PDM.

## Cheap slcan adapters

The cheap adapters keep only 16 to 32 frames to send and confirm nothing on
the serial line, while one block of a firmware update is 33 frames. So
BusWrench keeps at most 3 frames waiting in the adapter, timed on the bus
speed, and turns on the automatic retransmission (`A1`). If frames are sent
and nothing comes back for 300 ms the channel is closed and opened again: some
adapters stop when a frame is never acknowledged.

## The CAN_PDM as adapter

The USB port of the CAN_PDM is a COM port that speaks slcan: with one USB
cable BusWrench reaches that PDM and every other board on the bus (the other
PDM, the gauges). The PDM confirms every frame, so the next one goes as soon
as the previous ones are taken.

- The bus runs at the speed saved in the PDM.
- That PDM cannot be updated through its own USB: its bootloader has no USB.
  BusWrench says so; update it through another adapter, or through the USB of
  the other PDM.
