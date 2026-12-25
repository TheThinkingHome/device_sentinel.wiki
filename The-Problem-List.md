The Problem List is your house's to-do list of broken devices: each frozen sensor, flat battery and failing radio link, in one place. Work through it, and your house is healthy again.

It is a standard Home Assistant to-do list, so you can read it in the sidebar's To-do lists, in the Companion app or on any dashboard. It also heads the Daily Brief tab on [the dashboard](The-Dashboard), where each name opens the device's page.

## One Line per Device

A device appears once, even when several things are wrong. Each line starts with one reason, the most serious one, such as "Door 2nd Bedroom: Dead battery". Open the line for the details: when it stopped, its battery level, and which battery to buy.

| Reason | What it means |
|---|---|
| Hub down, Network down | The hub or network the device depends on is out. Fix that first. |
| Dead battery | The device has been silent for two days or more, and its [battery](Low-Battery) was low. |
| Stopped reporting | The device went silent. See [Freeze Detection](Freeze-Detection). |
| Unavailable | Home Assistant can't reach the device. |
| Never reported | Device Sentinel has not heard from it since it first saw it. |
| Low battery | The device works. Its battery is at or below your threshold. |
| Battery falling | The device works. Its battery is dropping fast. |
| Signal railed | The device works. Its [signal](Signal-Strength) reading has been stuck at the end of the scale for three days. |

On the dashboard, red means the device isn't working. Amber means it works and needs your attention.

## One Outage, One Line

When your MQTT broker stops or your Zigbee coordinator loses power, all the devices behind it go quiet at once. You get one line that names the cause, so you fix the broker instead of chasing 75 devices:

- "Zigbee2MQTT down: 74 of 74 total devices unavailable"
- "Zigbee2MQTT recovering: 3 of the 74 devices that went down remain unavailable"

The line clears when the devices are back. The same happens when your [Wi-Fi](WiFi) drops, and when a [Tado](Tado), [Lightwave](Lightwave) or [Lutron](Lutron-Caseta) hub goes down: the hub is listed as "Hub down", with how many devices it controls. After a Tado or Lightwave hub comes back, a device that hasn't reconnected yet says "Its hub came back at 11:55; it may be slow to reconnect", with no alert for up to 30 minutes. A device that doesn't come back after the outage gets its own line: it's the most useful line on the list.

[Short drop-outs](Signal-Strength) are one line too. When three devices have them at the same time, they probably share a cause, so you get "Short drop-outs: 3 devices" and one alert.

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
