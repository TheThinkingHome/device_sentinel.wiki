Tado tells Home Assistant whether its Internet Bridge is connected to Tado's cloud, and whether each thermostat, radiator valve and Extension Kit can reach the bridge. Device Sentinel reads both, with nothing to set up.

## What You Get

- **Each device is judged by its own connection.** When a device's Connection State sensor reads Disconnected, it goes on [the Problem List](The-Problem-List) as unavailable, and it clears when the sensor reads Connected again. A valve in a cold room that says nothing for hours is never reported frozen.
- **A bridge that loses its link is one problem.** You get one line on the Problem List, "Hub down", with the number of devices it controls, and one alert: "Tado's Internet Bridge went down."
- **A device's alert waits a few minutes.** Tado can report a device down up to 10 minutes before the bridge. So a device's phone alert waits in case the bridge is the cause. If the bridge goes down in that time, the device moves under the bridge's row and you get one alert for the bridge.
- **No alerts while devices reconnect.** After the bridge comes back, its devices reconnect one at a time, which can take up to half an hour. A device that isn't back is on the Problem List with no alert, reading "unavailable, its hub came back at 11:55; it may be slow to reconnect". If it is down after 30 minutes, you get the alert.
- **Each device listed once.** Tado shows each room, Hot Water and the Home as devices of their own, and a room reads disconnected when any device in it does. Device Sentinel sets them aside, so one dead valve is listed once. Their pages say "Set aside: a grouping of devices, not hardware".
- **No short drop-outs.** A Tado device reports no signal, so its outages are listed as unavailable.

The Internet Bridge shows on the Networks tab of [the dashboard](The-Dashboard), with its devices and its recent outages.

## Make It Reliable

**Keep the Connection State sensors on.** If a device's or the bridge's Connection State sensor is switched off, the Recommendations tab lists it under Connection Sensor Switched Off, with a button to turn it on. Without it, Device Sentinel can't tell when that device drops off.

## What It Can't Tell You

- **Tado is slow to notice.** Home Assistant asks Tado's cloud every 5 minutes while a room is heating, and every 30 minutes when none is. A bridge unplugged on a warm day can take 25 minutes or more to read Disconnected, and Device Sentinel can't know sooner.
- **When Tado's cloud stops answering,** "Tado stopped updating" goes on the Problem List after 60 minutes with no update from any Tado device. [Cloud Integrations That Poll](Cloud-Integrations-That-Poll) explains it.
