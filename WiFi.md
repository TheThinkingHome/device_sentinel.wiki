When your Wi-Fi goes down, every plug, bulb and camera on it goes quiet at once. Without help you'd get thirty alerts and wonder which devices died. Device Sentinel tells you once that the Wi-Fi is down, then names any device that doesn't come back.

Find the settings under Settings, Devices & services, Device Sentinel, Configure, Wi-Fi.

## What You'll See

During an outage you get one line on the [Problem List](The-Problem-List), such as "Wi-Fi network unavailable: 34 of 74 total devices down", one alert naming the network and one sentence in the [Daily Brief](The-Daily-Brief). When the network is back, the line counts your devices home. A device still missing after a few minutes is reported by name, because that's a device fault, not a Wi-Fi fault.

## Set It Up

Your server needs a Wi-Fi adapter to be able to monitor your devices' IoT network. The Networks tab asks you one question at a time until it is set up:

<img alt="Setting up Wi-Fi: add an adapter, connect it, choose the same network, done" src="https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/wifi_setup_flowchart.svg" width="640">

To connect the adapter, in Home Assistant:

1. Open Settings, System, Network, and choose your Wi-Fi interface, often named wlo1 or wlan0.

   ![The Wi-Fi interface tab, wlo1, marked](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/HA%20Network%20-%20Step%201%20Choose%20the%20Wi-Fi%20Interface.png)

2. Open the Wi-Fi section.

   ![The Wi-Fi row, marked](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/HA%20Network%20-%20Step%202%20Open%20Wi-Fi.png)

3. Press Search networks, choose the network to connect to and enter its password. We recommend the network your IoT devices use, because a scan can miss a network the adapter isn't connected to. If you have only one Wi-Fi network, choose that one.

   ![Search networks, marked, with the networks it found](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/HA%20Network%20-%20Step%203%20Search%20Networks.png)

4. Choose Automatic for its address, and press Save. Nothing uses this address, so it doesn't matter if your router changes it. Leave your wired network as it is.

5. Then choose the same network in Device Sentinel's settings, under Wi-Fi. When both are the same, Device Sentinel knows your network is up because it is connected to it.

   ![The network chosen under Your IoT Wi-Fi Networks, and Submit, marked](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/HA%20Network%20-%20Step%205%20Choose%20the%20Network%20in%20Device%20Sentinel.png)

While the adapter is connected to your IoT network, Device Sentinel knows that network is up, even when a scan misses it. If you can't connect to it, for example because your networks are kept apart on VLANs, another of your networks will do, but it is less reliable.

If something else in Home Assistant stops working after you connect the adapter, press "Reset configuration" on the adapter's tab, then Save. Be sure you are on the adapter's tab and not your wired network's.

In Device Sentinel's Wi-Fi settings:

1. Under "Your IoT Wi-Fi Networks", choose the network most of your IoT devices use, the same one your adapter is connected to. If you choose more than one, any of them going down counts as an outage.
2. Leave "Confirmation Delay" at 120 seconds unless your router takes longer than two minutes to reboot.

Your server listens for the network the way a phone lists Wi-Fi names, so any router works. A phone's list can miss a network that is up, and so can your server's. That is why Device Sentinel also listens to your Wi-Fi devices. Each time one of them reports, the wait before an outage starts again. Devices that Home Assistant talks to directly on your network, such as Shelly, ESPHome and Tasmota devices, are the ones that count.

Each network you pick is judged on its own, and only from scans where your server's radio was listening. A scan that hears nothing at all, while your server has heard a neighbour's network in the last day, means the radio wasn't listening, not that your network went down. If the adapter is unplugged or hears no networks at all, your router integration (below) catches an outage instead, until the adapter hears networks again.

### No Wi-Fi Adapter?

Most mini PCs and Raspberry Pis have one built in; Home Assistant Green and many servers don't. An inexpensive USB Wi-Fi adapter plugged into the server does the job.

![A USB Wi-Fi adapter with an external antenna](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/usb_wifi_adapter.png)

- **Buy by the chip.** Home Assistant OS works with adapters built on MediaTek MT7601U, MT7612U, MT7663U or MT7921U, and Realtek RTL8188, RTL8192, RTL8812AU, RTL8821AU, RTL8821CU, RTL8822BU or RTL8822CU. Many sellers leave the chip out.
- **Keep it away from your Zigbee stick.** Both use 2.4 GHz, so use an extension cable.
- **In a virtual machine,** pass the adapter through to it.
- **Home Assistant OS or Supervised only.** A Container or Core install can't use an adapter; a router integration, below, catches an outage instead.
- **Plugged in, but not heard?** If the Wi-Fi page on the Networks tab says Home Assistant lists no Wi-Fi adapter, look in Settings, System, Network. The adapter should be listed there.

Plugged in, it appears beside any built-in adapter under its own name. Device Sentinel uses the one connected to a network.

## When the Networks Tab Asks

While something is left to set up, the Networks tab asks at its top and reads "Networks (1)". Until it is set up, Device Sentinel may have only your router to judge a Wi-Fi outage by. A power cut that turns off many of your Wi-Fi devices at once can then look like a Wi-Fi outage, even while your access points stay up.

Press Yes to go to the setting that fixes it, or "Show me how" for the steps. Press No if you'd rather go without. No answers only that question, and when none is left the card folds to one line.

If you keep your networks apart on purpose and your adapter can't connect to the one you chose, press No to "Connect to the Network Device Sentinel Watches?".

## A Router Integration Helps

With a router integration in Home Assistant, Device Sentinel also matches your devices to the router's list of clients, so devices that dropped just before the outage are counted in it too. Without a Wi-Fi adapter, as on most Docker installs, the router alone can still catch an outage. UniFi, TP-Link Omada and the TP-Link Router integration are known to work.

### Set Up Your Router Integration

Device Sentinel can only match a device whose tracker is switched on.

- **UniFi:** turn on "Track network clients", turn off "Include wired network clients", and tick the networks your devices use.
- **TP-Link Omada:** Omada tracks Wi-Fi clients only, and creates each one's tracker switched off. Go to Settings, Devices & services, Entities, show the disabled entities, and search for your Omada trackers. Switch on the ones for the Wi-Fi devices you want watched: plugs, cameras, thermostats. Phones and laptops don't need one. Omada checks its clients every 5 minutes, so an outage it sees can take that long to show.
- **TP-Link Router:** switch on the trackers for your Wi-Fi devices if any are off. Device Sentinel leaves out the clients the router reports as wired.

If you switch several Wi-Fi bulbs off at the wall, they can look like an outage to the router. [Mute](Exclusions-and-Muting) those bulbs for unavailable.

## What It Can't Tell You

Your server hears the network from one spot, so any access point broadcasting the name counts as up, even a faint one, and so does one that broadcasts after its own internet connection has failed.
