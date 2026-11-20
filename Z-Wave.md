# Z-Wave

A Z-Wave device that dies keeps showing its last values in Home Assistant. Device Sentinel catches it, with no setup, and reports a device Z-Wave calls dead straight away.

## Turn On Two Sensors

Each Z-Wave device has a status sensor and a Last Seen sensor, and Home Assistant often ships them switched off. The dashboard's Recommendations tab lists each device that needs them, with a button to turn each one on:

- **Z-Wave status:** when Z-Wave marks a device "dead", Device Sentinel reports it unavailable at once.
- **Last Seen:** lets Device Sentinel catch a device that has quietly stopped, even when nobody has tried to switch it.

Z-Wave only finds a device dead when something tries to reach it. A device nobody tries to reach is caught by Device Sentinel as frozen instead.

## Your Controller

Your Z-Wave stick shows on its own page with its status, such as "Ready" or "Jammed". If it is a stick plugged into your Home Assistant machine, set its power to "USB Direct to Server" with the pencil on its page, so you're never asked about its battery.

An 800 series stick has radio noise sensors. Turn them on, and the Z-Wave network's page (Advanced view) shows the noise on each channel. If one stays well above its usual level for three days, a card suggests moving the stick away from USB 3 ports, Wi-Fi routers and power supplies, often with a short USB extension cable.

## Before You Add or Repair a Device

Device Sentinel can't see Z-Wave inclusion, so press "Start Maintenance Mode" first ([Maintenance Mode](Maintenance-Mode)). If the Z-Wave integration itself fails, you get one line naming it, not one per device.
