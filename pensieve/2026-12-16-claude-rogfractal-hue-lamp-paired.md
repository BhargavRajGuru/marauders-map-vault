---
source: Claude Code, ROGfractal
date: 2026-12-16
about: machines (raspberrypi): Hue lamp on Zigbee2MQTT
---

Follows `2026-12-16-claude-rogfractal-grillplats-paired.md`. Read from the Zigbee2MQTT log on 2026-12-16.

- **Philips Hue Essential White and Color Ambiance A60** (model 8720169392182) paired to Zigbee2MQTT on raspberrypi
  at 21:32 (Pi time), address `0x001788010f7318e1` (no friendly name yet). Before, it was used only over Bluetooth
  with the Android Hue app, never with a Hue Bridge.
- **What worked:** factory reset in the Android Hue app (over Bluetooth), then power off/on near the Pi with pairing
  open. Before the reset it did not join (two pairing windows) and a Touchlink scan from the stick found nothing.
- Tested over MQTT: off, blue, warm white all confirmed. The first commands right after joining failed with
  ROUTE_ERROR_SOURCE_ROUTE_FAILURE; a few seconds later all commands worked. Pairing closed afterwards.
