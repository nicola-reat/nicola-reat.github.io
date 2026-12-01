# Alarms

Three alarms, each with enable, threshold, hysteresis and delay:

| Alarm | When | Display |
|-------|------|---------|
| Low | value below the threshold | ring orange, `LOW LEVEL` (`LOW` with the value in the center) |
| Very low | value below the threshold | ring red and blinking, `VERY LOW` |
| High | value above the threshold | ring red and blinking, `HIGH LEVEL` (`HIGH`) |

- **Hysteresis**: how far the value must go back before the alarm switches off.
  With threshold 12.0 and hysteresis 1.0 the alarm is on below 12.0 and off
  above 13.0.
- **Delay**: the condition must last this long before the alarm starts.
- **Ignore after power on**: alarms are off for the first seconds, while the
  value settles.
- During a sensor fault, or without a CAN signal, all alarms are off.

The alarm state is also sent in the [sensor frame](../protocol/sensor-frame.md)
(flags byte), so other boards can react to it.

| Setting | Default |
|---------|---------|
| Low alarm | 12.0, on |
| Very low alarm | 6.0, on |
| High alarm | 60.0, off |
| Hysteresis / delay | 1.0 / 2.0 s |
| Ignore alarms after power on | 5 s |
