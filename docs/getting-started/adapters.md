# USB-CAN adapters

BusWrench talks to the bus through a USB-CAN adapter connected to the PC.

| Adapter | Status | Notes |
|---------|--------|-------|
| PEAK PCAN-USB | :material-check: supported | Needs the [PEAK driver](https://www.peak-system.com/) (PCAN-Basic) |
| slcan adapters (CANable and clones) | :material-progress-wrench: planned | Cheap open-source adapters that show up as a COM port |

## PEAK PCAN-USB

1. Install the PEAK driver.
2. Plug the adapter: BusWrench connects by itself and reconnects if the cable
   is unplugged.
3. Choose the bus speed in **Settings › CAN speed** (125, 250, 500 or
   1000 kbit/s) and press **Apply and reconnect**.

!!! note
    The speed must be the same for the adapter and every board on the bus.
