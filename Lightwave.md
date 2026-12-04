Lightwave Smart tells Home Assistant whether its hub is connected to Lightwave's cloud, and whether the hub can still reach each device. Device Sentinel reads both, with nothing to set up: the hub's Cloud Link sensor, and the Connectivity sensor on each Smart Series device, which Lightwave Smart 5.5.0 added.

## What You Get

- **A hub that loses its link is one problem.** Within about five minutes of the hub losing its connection, you get one line on [the Problem List](The-Problem-List), "Hub down", with the number of devices it controls. The devices behind it wait for the hub instead of each becoming a problem of its own.
- **A device the hub can't reach is listed at once.** When a device's Connectivity sensor turns off, the device goes on the Problem List as unavailable within a minute, and it recovers when the sensor turns back on. Its phone alert waits a few minutes in case the hub is the cause: if the hub goes down in that time, the device moves under the hub's row and you get one alert for the hub.
- **No alerts while devices reconnect.** After the hub comes back, a device that isn't back yet is on the Problem List with no alert for up to 30 minutes, reading "unavailable, its hub came back at 11:55; it may be slow to reconnect". If it is down after 30 minutes, you get the alert.
- **No short drop-outs.** A Lightwave device reports no signal, so its outages are listed as unavailable, never as short drop-outs.
- **A dimmer used once a week is never reported frozen** while the hub can reach it.
- **Muting the hub mutes only the hub going down** ([Exclusions and Muting](Exclusions-and-Muting)). A device the hub can't reach is still listed, unless you mute the device itself.

The hub shows on the Networks tab of [the dashboard](The-Dashboard), with its devices and its recent outages.

## What It Can't Tell You

- **A device that loses power shows up about half an hour later.** Lightwave waits that long before it turns the Connectivity sensor off, and Device Sentinel can't know sooner.
- **Connect Series devices have no Connectivity sensor,** so each is judged by its own reports, as a Zigbee or Z-Wave device is.
- **A hub with Cloud Link switched off can't say it's down.** The Recommendations tab lists it under Connection Sensor Switched Off, with a button to turn it on.
- **A hub with no Cloud Link sensor isn't watched.** Its devices are still judged one by one.
