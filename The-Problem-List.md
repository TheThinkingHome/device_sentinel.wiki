The Problem List is your house's to-do list of broken devices: each frozen sensor, flat battery and failing radio link, in one place. Work through it, and your house is healthy again.

It is a standard Home Assistant to-do list, so you can read it in the sidebar's To-do lists, in the Companion app or on any dashboard. It also heads the Daily Brief tab on [the dashboard](The-Dashboard), where each name opens the device's page.

## One Line per Device

A device appears once, even when several things are wrong. A temperature sensor that is frozen with a dead battery is one line: the [freeze](Freeze-Detection) first, then the [battery](Low-Battery). A device with [short drop-outs](Signal-Strength) reads like "6 short drop-outs in the last 12 hours, each back within 21 minutes".

## One Outage, One Line

When your MQTT broker stops or your Zigbee coordinator loses power, all the devices behind it go quiet at once. You get one line that names the cause, so you fix the broker instead of chasing 75 devices:

- "Zigbee2MQTT down: 74 of 74 total devices unavailable"
- "Zigbee2MQTT recovering: 3 of the 74 devices that went down remain unavailable"

The line clears when the devices are back. The same happens when your [Wi-Fi](WiFi) drops, and when a [Tado](Tado), [Lightwave](Lightwave) or [Lutron](Lutron-Caseta) hub goes down: "Hub down, 12 devices that it controls". After a Tado or Lightwave hub comes back, a device that hasn't reconnected yet reads "unavailable, its hub came back at 11:55; it may be slow to reconnect", with no alert for up to 30 minutes. A device that doesn't come back after the outage gets its own line: it's the most useful line on the list.

## Tick a Problem to Acknowledge It

Ticking a line means "I know about this". It stops the phone alerts and leaves the [Daily Brief](The-Daily-Brief). It doesn't mean fixed: Device Sentinel clears the line itself when the device reports again, and tells you it recovered.

A sensor in a car at the mechanic is a good example. Tick it, and it stays quiet until the car is home.

Unticking puts the problem back. Deleting a line while the device is still broken brings it straight back, with a fresh alert.

## Mute a Device You Keep Ticking

If you tick the same device off each week, mute it with the mute button beside it, or on [Exclusions and Muting](Exclusions-and-Muting). It leaves the list and stays off it.

## Who Can Tick a Problem

Only an admin can tick, untick or delete a line, since ticking stops alerts. A household account or a wall tablet can read the list but not change it. To let someone acknowledge from a tablet, give the tablet a button helper and write an automation that ticks the line when it is pressed.

Assist, voice assistants and AI agents don't see the list. To let Assist read it, go to Settings, Voice assistants, Expose, and turn on the Problem List. Assist can read it, but not tick it.

## Add It to a Dashboard

Add a To-do list card and choose Device Sentinel's Problem List. Keep the completed section visible, so you can see what you've acknowledged. Don't press "Remove completed items": it deletes your acknowledgements, and each problem comes back with a fresh alert.
