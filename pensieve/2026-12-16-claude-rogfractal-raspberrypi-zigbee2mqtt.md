---
source: Claude Code, ROGfractal
date: 2026-12-16
about: machines (raspberrypi): Zigbee2MQTT added
---

Follows `2026-12-16-claude-rogfractal-raspberrypi.md`. Done over SSH on 2026-12-16 with Bhargav's yes.

- **IOTstack** is the Pi's tool package: `~/IOTstack` (git, last commit 940f96b, 2025-05-17). Services are added from
  its `.templates/`. It also has templates `otbr` and `python-matter-server` for a later Thread stick.
- **Zigbee2MQTT 2.14.4 added** from IOTstack's `zigbee2mqtt` template, appended to `~/IOTstack/docker-compose.yml`
  with the adapter changed `zstack` → `ember`. `.env` got `ZIGBEE2MQTT_DEVICE_PATH` = the SONOFF stick's
  `/dev/serial/by-id/...` path. Backups: `docker-compose.yml.before-zigbee2mqtt-2026-12-16`,
  `.env.before-zigbee2mqtt-2026-12-16`. Data: `~/IOTstack/volumes/zigbee2mqtt/data/` (onboarding page turned off,
  Zigbee channel 25 instead of 11 to keep clear of Wi-Fi). Web page on port 8080, no login (LAN only). Uses the
  existing mosquitto (anonymous on 1883).
- **Stick firmware:** EmberZNet 7.4.5 (EZSP 13), read from the Zigbee2MQTT log. New network formed, 0 devices.
- **Decisions (Bhargav, 2026-12-16):** the stick stays on Zigbee, no flashing, so the Hue lamps keep Hue scenes.
  IKEA **GRILLPLATS** plug (Matter over Thread) goes on Zigbee via its hidden Zigbee mode: on/off only, **no power
  readings** in that mode, and no firmware updates (those come over Matter). Later he buys a **second stick** for
  Thread (then the plug can move to Thread for power readings). New Hue bulbs with the Matter code speak both Zigbee
  and Thread.
