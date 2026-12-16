---
source: Claude Code, ROGfractal
date: 2026-12-16
about: machines (raspberrypi): GRILLPLATS plug schedule
---

Set up on 2026-12-16 at Bhargav's request; read back from the Pi.

- **Schedule:** GRILLPLATS plug (`0x3ccfb4700380aef1`) ON at 07:00 and OFF at 18:00 **Berlin time**, every day.
- **How:** systemd timers on raspberrypi: `/etc/systemd/system/zigbee-plug-on.timer`, `zigbee-plug-off.timer`
  (`OnCalendar=... Europe/Berlin`), both run the template `zigbee-plug@.service` (`docker exec mosquitto
  mosquitto_pub -t zigbee2mqtt/0x3ccfb4700380aef1/set`). Enabled; `systemctl list-timers "zigbee-plug*"` shows them.
  Tested `zigbee-plug@ON.service` once: success, plug confirmed ON.
- **Clock:** the Pi's system time zone is **Europe/London** (IOTstack `.env` TZ too), one hour behind ROGfractal and
  tower (Europe/Berlin). Not changed; the timers carry their own zone. Whether to move the Pi to Berlin: his call.
- Plug power-on behaviour set to `previous` (2026-12-16): after a power cut it returns to its last state. No catch-up
  if the Pi is off at 07:00 or 18:00 (no `Persistent=`).
