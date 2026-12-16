---
source: Claude Code, ROGfractal
date: 2026-12-16
about: machines (raspberrypi): first Zigbee device
---

Follows `2026-12-16-claude-rogfractal-raspberrypi-zigbee2mqtt.md`. Read from the Zigbee2MQTT log on 2026-12-16.

- IKEA **GRILLPLATS** plug paired to Zigbee2MQTT on raspberrypi at 21:16 (Pi time): model E2435/E2491, address
  `0x3ccfb4700380aef1` (no friendly name yet), supported natively. Exposes on/off, power-on behaviour (set: off),
  identify, link quality. No power readings in Zigbee mode, no OTA.
- Getting it into Zigbee mode: the first try left it slow-flashing white (Thread pairing mode); the second try worked
  (hold ~10 s until red flashing stops, then quick presses 4 + 8).
- Tested: switched ON and OFF over MQTT (`zigbee2mqtt/0x3ccfb4700380aef1/set`), both confirmed, link quality 255.
  Left OFF. Pairing closed afterwards.
