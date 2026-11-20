# Wi-Fi

When your Wi-Fi goes down, every plug, bulb and camera on it goes quiet at once. Without help you'd get thirty alerts and wonder which devices died. Device Sentinel tells you once that the Wi-Fi is down, then names any device that doesn't come back.

Find the settings under Settings, Devices & services, Device Sentinel, Configure, WiFi.

## What You'll See

During an outage you get one line on the [Problem List](The-Problem-List), such as "WiFi network unavailable: 34 of 74 total devices down", one alert naming the network and one sentence in the [Daily Brief](The-Daily-Brief). When the network is back, the line counts your devices home. A device still missing after a few minutes is reported by name, because that's a device fault, not a Wi-Fi fault.

## Set It Up

1. Make sure your Home Assistant server has a Wi-Fi adapter turned on, under Settings, System, Network. Most mini PCs and Raspberry Pis have one built in; Home Assistant Green and most virtual machines need a USB adapter.
2. On the WiFi screen, pick your devices' network under "Your IoT WiFi Networks". If you pick more than one, any of them going down counts as an outage.
3. Leave "Confirmation Delay" at 60 seconds unless your router takes longer to reboot.

Your server listens for the network the way a phone lists Wi-Fi names, so any router works. The Recommendations tab reminds you if your server has an adapter and no network is chosen.

## A Router Integration Helps

With UniFi or TP-Link in Home Assistant, Device Sentinel also matches your devices to the router's list of clients, so devices that dropped just before the outage are counted in it too. Without a Wi-Fi adapter, as on most Docker installs, the router alone can still catch an outage.

For UniFi, turn on "Track network clients", turn off "Include wired network clients", and tick the networks your devices use.

If you switch several Wi-Fi bulbs off at the wall, they can look like an outage to the router. [Mute](Exclusions-and-Muting) those bulbs for unavailable.

## What It Can't Tell You

Your server hears the network from one spot, so any access point broadcasting the name counts as up, even a faint one, and so does one that broadcasts after its own internet connection has failed.
