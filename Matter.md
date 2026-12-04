Device Sentinel watches your Matter devices with no setup, over Thread or Wi-Fi, and a light nobody uses is never called a fault.

## What You Get

When Matter loses touch with a device, Home Assistant marks it unavailable, and Device Sentinel reports it within minutes. A device that loses power is reported within about five minutes.

A Matter device that only speaks when used, such as a light, plug, switch, button, lock or blind, is never reported frozen while Home Assistant shows it available. A Matter sensor, or a device behind a Matter bridge, is judged by how often it usually reports. Each device's page says how it is judged.

Each message a Matter device sends counts as Device Sentinel hearing it, even one that changes nothing on screen. A battery sensor or smoke alarm that checks in a few times a day without its reading changing is no longer taken for silent. On one tester's house, buttons and a smoke detector whose readings hadn't changed for a week were heard at least once a day. A device behind a Matter hub is still judged by its readings alone.

**Batteries.** Many Matter battery devices say which battery they take. Device Sentinel fills that in on the device's page when neither your answer nor Battery Notes' library names it, for example "CR123A" for a smoke sensor the library doesn't list. A device that says nothing, such as most plugs and lamps, is left for you to set.

## Your Thread Network

The Matter row on the Networks tab has a line such as "Thread: 2 border routers, 6 sleepy end devices". Press it to open the Matter page, which lists your border routers and the devices that carry Thread traffic, and what each carries. A border router is named as Home Assistant names it, such as "D82 SMHUB House", or by its maker and model. The roles come from the Matter server's network map, which can lag a few minutes, so they are a hint, never proof that a device is working.

If the Matter integration itself fails, you get one line naming it, not one per device.

**Devices behind a hub that update together.** Some hubs, such as Aqara's, pass all their devices to Home Assistant at the same moment, every few minutes. Device Sentinel learns those devices' rhythm from that update, and the Matter page on the Integrations tab names them: "The 18 devices behind Aqara Hub M3 update together". It can tell you when they all stop, but not when one of them fails. Your other Matter devices are still judged one by one. To help Device Sentinel do better with these hubs, tick "Hub: Aqara" in [Extended Diagnostics](Extended-Diagnostics).

**Devices behind a hub that only reports changes.** Some hubs, such as Aqara's for its leak sensors, pass a reading to Home Assistant only when it changes. The device's check-ins stay between it and the hub. Device Sentinel knows only what the hub shares, so it reports such a device when the hub marks it offline. That happens on the hub's own timetable, which differs from hub to hub.

## Thread and Wi-Fi Tips

Thread devices reach Home Assistant through a border router, such as a Home Assistant Connect ZBT-1, an Apple TV, a HomePod or a Google Nest hub. Plugs and bulbs usually carry the traffic for battery devices, so if several Thread devices drop at once, check the plugs and bulbs near them first.

Wi-Fi Matter devices drop when your Wi-Fi does. Set up [Wi-Fi](WiFi) outage watching so an outage is told once.

## Before You Add or Reset a Device

Device Sentinel can't see Matter pairing, so press "Start Maintenance Mode" first ([Maintenance Mode](Maintenance-Mode)).
