---
source: Claude Code, ROGfractal
date: 2026-12-16
about: machines (new machine: raspberrypi)
---

New home machine, not yet in `machines.md`. All read over SSH from ROGfractal on 2026-12-16.

- **raspberrypi**: Raspberry Pi 4 Model B Rev 1.1, Debian 12 (bookworm), kernel 6.12.25+rpt-rpi-v8, aarch64.
- Reach it: SSH with key login, user `bhargavrj` (ROGfractal's `id_ed25519` key added by Bhargav on 2026-12-16).
  Its LAN address belongs in `private/machines-private.md`: 192.168.50.61 (from ROGfractal's ARP table).
- Runs an IOTstack-style Docker stack: grafana, mosquitto (iotstack-mosquitto), nodered (iotstack-nodered, port 1880),
  portainer-ce (port 9000), influxdb 1.8.
- **Zigbee dongle (connected 2026-12-16):** SONOFF Dongle Plus MG24 (Silicon Labs CP210x bridge, USB ID 10c4:ea60).
  Stable path: `/dev/serial/by-id/usb-SONOFF_SONOFF_Dongle_Plus_MG24_5206f10c2475f011a361a12f1045c30f-if00-port0`
  (→ `/dev/ttyUSB0`, group dialout; `bhargavrj` is in dialout). Shows on the USB 2.0 bus behind the Pi 4's VIA hub
  (normal for a 12 Mbit device, even in a blue USB 3 port). Nothing uses it yet: no Zigbee2MQTT or Home Assistant running.
