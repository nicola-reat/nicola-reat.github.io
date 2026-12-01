# Resistive fuel sender

Many fuel senders are not 0-5 V sensors but variable resistors. The one used
on the car is **91 Ω empty, 1 Ω full**, in a **20 L** tank. It is turned into a
voltage with a pull-up to 5 V:

```
5 V ── 100 Ω ──┬──── sensor input
               │
              10 Ω  (in series, close to the sender)
               │
            sender 1..91 Ω
               │
              GND
```

The 10 Ω in series keeps the voltage above the "short to ground" limit when the
tank is full, so the factory fault limits (250-4600 mV) can stay. Calibration
table for this sender (voltage measured at the connector):

| mV | 495 | 833 | 1124 | 1377 | 1599 | 1795 | 1970 | 2126 | 2268 | 2396 | 2512 |
|----|-----|-----|------|------|------|------|------|------|------|------|------|
| L  | 20 | 18 | 16 | 14 | 12 | 10 | 8 | 6 | 4 | 2 | 0 |

Suggested alarms for 20 L: low 8.0 L, very low 4.0 L, hysteresis 0.5 L.
These values are calculated: measure the real tank (known liters → voltage)
and correct the points from BusWrench.
