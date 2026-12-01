# Build and first flash

**Requirements**

- [ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/get-started/) 5.5,
  with the ESP-IDF extension of VS Code (or the command line)
- The board connected by USB-C


**With VS Code** (also the first time on a new PC):

1. Open the folder `FW/CanGauge`.
2. Connect the board by USB-C.
3. **ESP-IDF: Set Espressif Device Target** → choose **esp32s3**, then the
   board connected to the COM port.
4. **ESP-IDF: Full Clean**.
5. **ESP-IDF: Build**, then **Flash** and **Monitor**.

The target must be set before the first build: VS Code keeps its own target and
it wins over `CONFIG_IDF_TARGET` of `sdkconfig.defaults`. With the wrong target
(plain esp32) the build stops with errors like
`TEMPERATURE_SENSOR_CLK_SRC_DEFAULT undeclared`. After changing the target, or
after adding new source files, always do a **Full Clean**.

**From the command line:**

```bash
cd FW/CanGauge
idf.py set-target esp32s3
idf.py build
idf.py -p COMx flash monitor
```

`sdkconfig.defaults` already holds the settings of the project (CPU at 240 MHz,
8 MB flash, the two OTA partitions of `partitions.csv`, application rollback,
LVGL fonts). The file `sdkconfig` is generated and is not in git: after a change
of `sdkconfig.defaults`, delete `sdkconfig` and build again.
