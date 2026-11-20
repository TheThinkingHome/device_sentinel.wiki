See what Device Sentinel looks like before you install it. Each picture is from a real house.


## The Dashboard

The Daily Brief tab: what is wrong, and what happened.

![The Daily Brief tab: today's Problem List, worst first, with Repeat Offenders and what happened since midnight](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Device%20Detail%20-%20Daily%20Brief.png)

Battery Trends: low batteries, falling batteries and the time each has left.

![The Battery Trends tab](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Dashboard%20Battery%20Trends.png)

Signal Trends: each device's radio link against its own normal.

![The Signal Trends tab](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Dashboard%20Signal%20Trends.png)

The Integrations tab, and one integration's own page.

![The Integrations tab](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Dashboard%20Integrations.png)

![An integration's page](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Dashboard%20Integration%20Detail.png)

The Networks tab, with the Wi-Fi networks the server hears beside your Zigbee channels.

![The Networks tab: the Wi-Fi networks the server hears beside the Zigbee channels, and each network with its devices and last outage](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Device%20Detail%20-%20Network%20Tab.png)

The Devices tab.

![The Devices tab](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Dashboard%20Devices.png)

The Recommendations tab, with a card naming a clearer Wi-Fi channel.

![A Recommendations card naming a clearer Wi-Fi channel](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Device%20Detail%20-%20Recommendations%20Open.png)

## A Device's Page

One device, with what is wrong and the buttons to fix it.

![A device's page: a door sensor reported frozen](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Device%20Detail%20-%20Door%20Laundry%20Frozen.png)

The bar at the top: green while all is normal, yellow when the device is quieter than usual, red when it is frozen.

<img alt="A motion sensor reporting normally: the bar is green" src="https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Device%20Detail%20Motion%20Bath%20-%20Good.png" width="32%"> <img alt="The same sensor quieter than usual: the bar is yellow" src="https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Device%20Detail%20Motion%20Bath%20-%20Trouble.png" width="32%"> <img alt="The same sensor frozen: the bar is red" src="https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Device%20Detail%20Motion%20Bath%20-%20Frozen.png" width="32%">

A plug that became unavailable: the bar turns gray.

![A plug that became unavailable](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Dashboard%20Detail%20Plug%20Master%20-%20Unavailable.png)

Setting a device's type, area and power with the pencil.

![The Identity section](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Dashboard%20Device%20Detail%20Identity.png)

![The power pencil open](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Dashboard%20Device%20Detail%20Power%20Pencil%20Open.png)

A Bluetooth proxy that three integrations list, watched once.

![The Same hardware row](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Dashboard%20Device%20Detail%20Clone%20Hardware.png)

How often the device reports, its battery and its signal, over time.

![The reporting chart](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Dashboard%20Device%20Detail%20Rhythm%20Chart.png)

![A door sensor's battery over 132 days: falling about 1.5 points a week, now under its 15% threshold, with about 5 to 7 weeks left](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Battery%20Chart%20-%20Below%20Threshold.png)

![The signal chart](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Dashboard%20Device%20Detail%20Signal%20Chart.png)

## In Home Assistant

Device Sentinel's own page, with the Maintenance Mode button and its sensors.

![Device Sentinel's page in Home Assistant](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Device%20Page%20Full.png)

The settings menu, and the Exclusions and Muting screen.

![The settings menu](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Integration%20Settings%20Main.png)

![The Exclusions and Muting screen](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Integration%20Settings%20Exclusions%20and%20Muting.png)

A Repair card, shown only when Device Sentinel fixed a problem with itself.

![A Repair card](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Repair%20Card%20Damaged%20Data%20File.png)

## Your Automations

An automation that power-cycles a frozen presence sensor.

![An automation built on Device Sentinel's events](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Event%20Automation%20Example.png)
