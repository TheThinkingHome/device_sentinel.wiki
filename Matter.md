# Matter

Device Sentinel watches your Matter devices with no setup, over Thread or Wi-Fi, and a light nobody uses is never called a fault.

## What You Get

When Matter loses touch with a device, Home Assistant marks it unavailable, and Device Sentinel reports it within minutes. A device that loses power is reported within about five minutes.

A Matter device that only speaks when used, such as a light, plug, switch, button, lock or blind, is never reported frozen while Home Assistant shows it available. A Matter sensor, or a device behind a Matter bridge, is judged by how often it usually reports. Each device's page says how it is judged.

If the Matter integration itself fails, you get one line naming it, not one per device.

## Thread and Wi-Fi Tips

Thread devices reach Home Assistant through a border router, such as a Home Assistant Connect ZBT-1, an Apple TV, a HomePod or a Google Nest hub. Plugs and bulbs usually carry the traffic for battery devices, so if several Thread devices drop at once, check the plugs and bulbs near them first.

Wi-Fi Matter devices drop when your Wi-Fi does. Set up [Wi-Fi](WiFi) outage watching so an outage is told once.

## Before You Add or Reset a Device

Device Sentinel can't see Matter pairing, so press "Start Maintenance Mode" first ([Maintenance Mode](Maintenance-Mode)).
