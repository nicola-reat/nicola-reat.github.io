# Devices and update

## Firmware update

1. Press **Scan**: the boards appear as cards.
2. Select a card and press **Update Firmware**.
3. Choose the `.bin` file (button or drag & drop). The app shows name,
   version, size and SHA-256.
4. Press **Start Update**. Progress, remaining time
   and the full log are on the same page.
5. At the end the board restarts, a message tells if the update worked and the
   card shows the new version.

## Details and actions

- Select a card and press **Details** to open the Details page of the board.
- **Restart board** restarts it, **Identify board** makes its display blink
  for 4 seconds, **Previous version** starts the firmware of the other
  partition (it asks for a confirmation first).
- The buttons are available only for an online board with no update running.

## How the update works

Blocks of 256 bytes, an acknowledgement for each block, automatic retries and a
CRC32 check of the whole image before the new firmware is activated. Every
update goes to the partition that is **not** running, so the previous firmware
stays and can be started again with **Previous version**. If the cable is
unplugged in the middle of an update, the board cancels after 10 seconds and
keeps its old firmware.
