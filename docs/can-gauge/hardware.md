# Hardware

| | |
|---|---|
| MCU | ESP32-S3-WROOM-1-N, 8 MB flash, 8 MB PSRAM |
| Display | 1.85" round LCD, 360 × 360, ST77916 (connector compatible with the Waveshare ESP32-S3-AUDIO-Board display, touch not used) |
| Sensor input | 0-5 V on an ADC channel (GPIO4), through a divider and an op-amp stage (gain 0.67) |
| CAN | on-board transceiver, 125-1000 kbit/s, switchable termination (TX GPIO48, RX GPIO47) |
| Backlight | PWM on GPIO6 |
| Power | 12 V from the car, with protection, 12 V → 5 V buck converter (LV3842) |
| Programming | USB-C (with auto-reset) for the first flash; then CAN |
| Connector | 8-way Molex: sensor signal, 5 V for the sensor, GND, ignition, CAN L, CAN H, +12 V |

In this revision the input is a classic 0-5 V sensor (no NTC) and the ignition
input is not used by the firmware yet.

The schematic and the PCB are in [`PCB/`](https://github.com/nicola-reat/CAN_GAUGE/tree/main/PCB), the enclosure in
[`3D/Case`](https://github.com/nicola-reat/CAN_GAUGE/tree/main/3D/Case).


!!! warning "Backlight at power on"
    Until the bootloader has finished, the backlight pin (GPIO6) floats and the
    display can flash white for a moment. A 10 kΩ pull-down from GPIO6 to GND
    removes it; it is planned for the next revision.

## Next revision

Pull-ups selectable by software, 5 V measurement, TVS on the sensor input,
pull-down on the backlight pin, termination switched by software, ignition
input, ambient light sensor for automatic brightness.
