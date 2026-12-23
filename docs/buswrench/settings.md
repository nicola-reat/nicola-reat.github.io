# Settings

- **Adapter**: *Automatic* (PEAK first, then the slcan adapters it knows),
  *PEAK PCAN-USB*, or one COM port. See
  [USB-CAN adapters](../getting-started/adapters.md).
- **CAN speed**: choose the bitrate and press **Apply and reconnect**.
  The same speed must be used by all the boards on the bus. With a CAN_PDM as
  adapter the bus runs at the speed saved in the PDM, and a note says so.
- **Known nodes**: give a name and an icon to each node ID. A board that is not
  in the list is shown as "Node 0xNN". The list only gives names and icons: the
  boards found by the scan are always shown.
- **Custom icons**: press **Open icon folder** and copy your SVG/PNG files
  there; they appear in the icon picker by themselves.
- **Language**: English or Italian, applied at once.
- At the bottom of the page: the version of BusWrench and of Qt.
