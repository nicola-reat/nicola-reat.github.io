---
hide:
  - navigation
  - toc
---

<div class="nr-hero" markdown>
<div markdown>
<span class="nr-kick">OPEN-SOURCE RACE CAR ELECTRONICS</span>

<h1>CAN boards for a <em>BMW E36</em> race car, designed and built in Friuli</h1>

Gauges, power distribution and a desktop tool that ties them together. Every
board talks on the same CAN bus, is configured from a PC and gets new firmware
over CAN: no cables, no recompiling.

[Get started :material-arrow-right:](getting-started/index.md){ .md-button .md-button--primary }
[Download BusWrench](https://github.com/nicola-reat/BusWrench/releases/latest){ .md-button }
</div>
<div class="nr-hero-img">
<img src="images/gauge55.png" alt="CAN_GAUGE, fuel level 55 %">
<img src="images/gauge30.png" alt="CAN_GAUGE, low level alarm">
</div>
</div>

## One bus, every board

All the boards share the same simple protocol. BusWrench finds them, updates
them and changes their settings; the gauges can also show any value that
another device already puts on the bus.

<div class="nr-box" markdown>
![The boards on the CAN bus](images/system.svg)
</div>

## Projects

Hardware, firmware and software are open source. Each project has its own
repository, releases and documentation.

<div class="nr-cards" markdown>

<div class="nr-card" markdown>
<div class="nr-card-top"><img src="images/can-gauge-icon.png" alt=""><div><h3>CAN_GAUGE</h3><span class="nr-chip ok">v1.1.0 · STABLE</span></div></div>

Round 1.85" gauge on ESP32-S3. Reads a 0-5 V sensor or any CAN signal, shows
it with a ring of 36 segments and sends it on the bus.

- Calibration table, alarms, peak memory
- Value from 11 or 29-bit frames
- Firmware update over CAN with rollback

<div class="nr-links"><a href="can-gauge/">Docs</a><a href="https://github.com/nicola-reat/CAN_GAUGE">GitHub</a><a href="https://github.com/nicola-reat/CAN_GAUGE/releases">Releases</a></div>
</div>

<div class="nr-card" markdown>
<div class="nr-card-top"><span class="nr-pdm">PDM</span><div><h3>CAN_PDM</h3><span class="nr-chip ok">v1.1.0 · STABLE</span></div></div>

Power distribution module on STM32F446: replaces fuses and relays with
protected, smart outputs controlled over CAN and from a keypad.

- 9 outputs: 3 high, 2 medium, 4 low current
- Overcurrent, temperature, short circuit
- Blink Marine keypad, one LED per output
- One firmware, every setting from BusWrench
- Update over CAN, USB-CAN adapter on board

<div class="nr-links"><a href="can-pdm/">Docs</a><a href="https://github.com/nicola-reat/CAN_PDM">GitHub</a><a href="https://github.com/nicola-reat/CAN_PDM/releases/latest">Release 1.1.0</a></div>
</div>

<div class="nr-card" markdown>
<div class="nr-card-top"><img src="images/buswrench-icon.svg" alt=""><div><h3>BusWrench</h3><span class="nr-chip ok">v1.1.0 · STABLE</span></div></div>

Windows app that finds the boards on the bus, updates their firmware and
configures every setting, with live values and previews.

- Bus scan, details, reboot, identify
- Input tab with the live bytes of any frame
- PEAK PCAN-USB or slcan adapters (CANable, WeAct, CAN_PDM)
- English / Italian

<div class="nr-links"><a href="buswrench/">Docs</a><a href="https://github.com/nicola-reat/BusWrench">GitHub</a><a href="https://github.com/nicola-reat/BusWrench/releases/latest">Download 1.1.0</a></div>
</div>

</div>

<div class="nr-team" markdown>
<img src="images/sante-scugne-logo.jpg" alt="Sante Scugne Racing Team">
<div markdown>
<span class="nr-kick">THE TEAM · FRIULI, ITALY</span>

### Sante Scugne Racing Team

*Sante scugne* is Friulian for a sacred duty. Something you absolutely have to
do, whether you like it or not. No excuses, no escape, no negotiations. You
didn't necessarily choose it, but somehow it's your problem now.
Because some things in life aren't optional. They're just **SANTE SCUGNE!**

A small team running a BMW E36 race car. Nothing on this site was built for
fun: it was built because it had to be done. A fuel tank in the boot where the
foam inside made it hard to check the level, a fuse box that had to become
smarter, settings that had to change in the pits without a laptop full of
tools.

[Meet the team :material-arrow-right:](team.md)
</div>
</div>
