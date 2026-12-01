# Update over CAN

1. **Build** produces `build/CanGauge.bin`.
2. In BusWrench: **Scan**, select the board, **Update Firmware**, choose
   the `.bin` and **Start Update**. The display of the board shows the
   progress at full brightness.
3. The board restarts on the new firmware, which starts **on trial**: it is
   confirmed only when the CAN bus works (a frame received, controller
   running), the sensor task reads and the display is started. If this does not
   happen within 2 minutes, the board marks the new firmware invalid and the
   bootloader starts the previous one again.

If the transfer stops (cable unplugged, PC closed: 10 s without data, or
"Cancel" in BusWrench) the update is cancelled and the board keeps running its
firmware. The version is set by `PROJECT_VER` in `FW/CanGauge/CMakeLists.txt`.

**Flash layout (8 MB)**

| Partition | Address | Size |
|-----------|---------|------|
| nvs | `0x9000` | 24 KB |
| otadata | `0xF000` | 8 KB |
| phy_init | `0x11000` | 4 KB |
| ota_0 | `0x20000` | 3.5 MB |
| ota_1 | `0x3A0000` | 3.5 MB |

!!! tip "Downloads"
    Released firmware files are on the
    [CAN_GAUGE releases page](https://github.com/nicola-reat/CAN_GAUGE/releases).
