Some integrations never hear your devices directly. They ask the maker's cloud for news every few minutes, and all their devices update at the same moment. Alarm.com and Tado work this way. Device Sentinel recognises them on its own and tells you, once, when the cloud stops answering.

## What You'll See

- **A note on the integration.** On the dashboard's Integrations tab and the integration's own page, a note says what Device Sentinel can and can't see through that cloud. There's nothing you need to do about it.
- **One problem when the cloud stops.** "Alarm.com stopped updating: 15 devices not heard from" appears as one line on [the Problem List](The-Problem-List), and your phone is alerted, instead of fifteen separate faults hours later. The notification card says "Alarm.com stopped updating". The line clears when the cloud answers again.
- **A burst of updates** reads as "Alarm.com updated 15 devices at once", not as a fault.
- **After Tado's Internet Bridge comes back.** Its devices reconnect one at a time, which can take up to half an hour. A device that is not back is on the Problem List with no alert, reading "unavailable, its hub came back at 11:55; it may be slow to reconnect". If it is down after 30 minutes, you get the alert. [Tado](Tado) has the rest.

Each device is still reported if Home Assistant marks it unavailable.

## What It Can't Tell You

Device Sentinel only sees what the cloud passes on. If the cloud says a device is fine, Device Sentinel can't say otherwise, and a device that stops working while the cloud keeps updating can't be caught.

## Make the Most of It

- **Keep the integration watched,** so you hear when its cloud stops.
- **Keep its health sensors on.** If a device has a Malfunction, Trouble or Connection State sensor switched off, turn it on from the device's page in Home Assistant.
- **Help build support.** If [Extended Diagnostics](Extended-Diagnostics) offers your integration, turn on Enable Extended Diagnostics and tick it, wait a day or two, and send your diagnostics.

If you think another integration on your system works this way, [open an issue](https://github.com/TheThinkingHome/device_sentinel/issues) with your diagnostics.
