# 0-5 V sensor

The default source of the value: a classic 0-5 V sensor wired to the board
(a fuel float, a pressure sensor, ...). The voltage is turned into a real value
with a calibration table.

- **Analog input 0-5 V**: 64 samples averaged for each reading, then a moving
  average (50 ms to 10 s, default 1 s) so the value does not jump.
- **Calibration table**: 2 to 16 points (voltage → value), with linear
  interpolation. It also works the other way round (full tank = low voltage).
- **Sensor supervision**: wire cut, short to ground and short to 5 V are
  detected and reported (limits are adjustable). A fault is started and ended
  only after half a second of stable readings, so a spike does not trigger it.
- **Alarms**: low, very low and high, each with enable, threshold, hysteresis
  and delay, plus an "ignore for the first seconds after power on" time. During
  a sensor fault all alarms are off.

## Calibration in BusWrench

**Configuration › Sensor** shows the calibration table with a curve graph:
drag the points, or press *capture* to take the live voltage of the sensor
for a point. The same tab sets the filter time and the fault limits.

!!! tip "Example values"
    A new board holds example values. Measure your own sensor (known value →
    voltage) and write the real points. For a resistive fuel sender, see
    [Resistive fuel sender](fuel-sender.md).

| Setting | Default |
|---------|---------|
| Filter | 1000 ms |
| Fault limits | below 250 mV or above 4600 mV |
