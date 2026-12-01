# Value from the CAN bus

!!! info "New in firmware 1.1.0"
    Needs CAN_GAUGE 1.1.0 and BusWrench 1.0.0 or newer.

Instead of the 0-5 V sensor, the gauge can show a value that another device
already sends on the bus: the coolant temperature of the ECU, a pressure read
by the PDM, the value of another gauge.

- **Source chosen from BusWrench**: the 0-5 V sensor (default) or a signal
  inside a CAN frame sent by another device (ECU, PDM, another gauge).
- **Standard and extended IDs**: 11-bit and 29-bit frames (for example a
  MegaSquirt ECU). The board keeps talking to BusWrench on 11-bit IDs.
- **Signal described like in a DBC file**: start bit, length (1 to 32 bits),
  byte order Intel (little endian) or Motorola (big endian), signed or
  unsigned, then `value = raw × factor + offset`.
- **Timeout**: when the frame stops for longer than the timeout (50 ms to 10 s,
  default 500 ms) the display shows `NO SIGNAL` and the alarms are off.
- **Scale of the ring**: the values of the empty and of the full ring are set
  freely, also the other way round (the ring fills while the value goes down).
- Alarms, decimals, unit and icon work as with the sensor.

## Set it up in BusWrench

1. Open **Configuration** and the **Input** tab, choose **CAN**.
2. Type the ID of the frame, or pick it from the list of IDs seen on the bus.
   For a 29-bit ID tick **Extended ID**.
3. The 8 data bytes of that frame are shown live. Click the **first byte** of
   the value.
4. Set **length**, **byte order**, **sign**, **factor** and **offset** until the
   **preview** shows the right number.
5. Set the values of the **empty** and **full ring**.
6. **Send to board**, check the display, then **Save on board**.

## Where the value is in the frame

A CAN frame carries up to 8 bytes. A value can take one byte, two bytes, or a
few bits; the DBC way to describe it is:

| Field | Meaning |
|-------|---------|
| Start bit | where the value starts (0..63) |
| Length | how many bits (1..32): 8 = one byte, 16 = two bytes |
| Byte order | **Intel** (little endian): low byte first. **Motorola** (big endian): high byte first |
| Signed | the value can be negative (two's complement) |
| Factor, offset | `value = raw × factor + offset` |

Example: the bytes `03 84` read as Motorola give `0x0384 = 900`; with factor
`0.1` the value is `90.0`. Read as Intel the same bytes give `0x8403 = 33795`,
so if the preview shows a strange number, try the other byte order.

!!! note "Byte numbering"
    In BusWrench you click bytes; the board stores the DBC start bit
    (Intel: `byte × 8`, Motorola: `byte × 8 + 7`). Values that do not start at
    the beginning of a byte are kept as they are ("bit mode").

| Setting | Default |
|---------|---------|
| Source | 0-5 V sensor |
| Timeout | 500 ms |
| Ring | 0.0 to 100.0 |
| Factor / offset | 1 / 0 |
