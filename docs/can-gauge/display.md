# Ring, texts and icons

Display: 1.85" round LCD, 360 × 360, ST77916, driven with LVGL 9.

<div class="grid" markdown>
![Level OK](../images/gauge55.png){ width="240" }
![Low level alarm](../images/gauge30.png){ width="240" }
</div>

- **Ring of 36 segments** along the border: the lit segments follow the level
  (with the sensor, 0 % and 100 % are the lowest and highest value of the
  calibration table; with the CAN source, the empty and full ring values),
  the color follows the alarms: green, orange (low), red blinking (very low or
  high). Sensor fault: whole ring red and blinking, `- - -` in the center (or
  the last valid value, as chosen).
- **Big number in the center**: the percentage (default, right for a tank),
  or the value with its unit (right for a temperature or a pressure).
- **Peak memory**: lowest and highest value since power on. The display can
  show one of them as a white segment on the ring and as a text below the
  value (`MAX 96.4 °C`). Both can be read and reset from BusWrench. Off by
  default.
- **Icon, name, percentage and value with its unit**, all set from BusWrench.
  10 icons are built into the firmware (fuel, oil, coolant temperature, oil
  temperature, temperature, pressure, battery, turbo, brake temperature,
  engine) and take the alarm color.
- **Brightness** from 5 to 100 %, changed live from BusWrench.
- **Start-up screen**: team logo at full brightness for 3 s with firmware
  version, node ID and bus speed, then a fade to the gauge and a rainbow sweep
  of the ring as a test of the panel.
- **Firmware update on the screen**: progress arc, percentage, KB received,
  speed, time left, then *verifying*, *update OK* or *update failed* with the
  reason.
- **Identify**: the display blinks white with the gauge name, to find the right
  board among several.

## Settings

Everything is set in BusWrench: name, unit, icon, decimals, what to show on a
sensor fault and brightness in the **Display** tab; the big number in the
center and the peak in the **Input** tab.

| Setting | Default |
|---------|---------|
| Name / unit / icon | `FUEL` / `L` / fuel |
| Decimals | 1 |
| On sensor fault | `- - -` blinking |
| Brightness | 80 % |
| Big number in the center | percentage |
| Peak on the display | none |

The layout of the screen is designed in SquareLine Studio, see
[Icons and start-up logo](icons.md).
