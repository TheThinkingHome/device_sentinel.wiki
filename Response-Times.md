A light that takes five seconds to come on, or a lock that does not answer at all, is a device in trouble or a weak mesh, often before it stops reporting. Device Sentinel times how long each Zigbee2MQTT, ZHA, Z-Wave, Matter, ESPHome, Tasmota, Motion Blinds and Lutron Caséta device takes to carry out a command from Home Assistant, learns its normal, and tells you when it gets slow. Shelly is built and waiting to be checked: see [Other Networks](#other-networks).

## What Is Timed

Every command Home Assistant sends to a device on one of these networks that Device Sentinel watches:

- **Lights:** on, off, toggle, brightness, colour temperature and colour.
- **Switches, fans, covers, valves and locks.** A cover or valve counts as answered when it starts to move, not when it finishes: a curtain can take half a minute to close.
- **Thermostats:** setpoint, mode, preset and fan mode.
- **Device settings** that Zigbee2MQTT shows as numbers and lists, such as a switch's power-on behaviour.

It does not matter how the command names the device: by name, area, floor or label, from a dashboard, a script, an automation or a voice assistant. A light group, or a scene, is timed through the devices it sets.

A command that changes nothing is not timed: turning on a light that is on, or setting a dimmer to the brightness it has. Buttons and text are not timed.

A device on batteries is given 5 minutes to answer, since a battery lock or radiator valve checks in only every so often. Any other device is given 60 seconds, or 2 minutes on ZHA, which tries a command three times before it gives up. Device Sentinel goes by the power set on the device's page first. Where none is set, a Zigbee2MQTT device goes by Zigbee2MQTT's own list, which calls some wall switches with no neutral wire battery powered: set such a switch as Mains Powered on its page and it is given 60 seconds.

## Its Normal

Each device learns its own normal from its first 20 commands across at least three days. Until then its page says "Learning: 7 of 20 commands".

A command is slow when it takes more than three times the device's normal and at least a second longer. A day is a slow day when three commands are slow, or one gets no answer at all.

Commands sent while the device's network is down, or while Home Assistant's clock was changed, are not counted against the device.

## Where You See It

- **The device's page:** a Response chart beside Signal, with the usual and slowest time each day, its normal and its slow line, and its slow days marked.
- **Signal Trends:** a RESPONSE column, in red with "slow 2 of 7 days" when the device had slow days this week.
- **The Daily Brief:** a Slow to Respond section, one line per device with a slow day yesterday: "Hall Light was slow to respond 6 times yesterday (up to 5.8 s; usually 400 ms)."
- **The Networks tab:** when at least three devices on one network, and a quarter of them, were slow yesterday, the network says so. When many devices are slow together, the cause is usually the network: the coordinator, interference on its channel, or a router they pass through.

A muted device is left out of the Daily Brief. Response times do not put a device on the Problem List or send a phone alert.

## Turn It Off

"Measure Response Times" on the [Advanced](Advanced) screen, on by default. Off, nothing is timed and no event is sent.

## For Your Automations

Each timed command ends with a `device_sentinel_response` event, one per device it was sent to. See [Automation Events](Automation-Events#device_sentinel_response).

## Other Networks

Zigbee2MQTT is timed, since 0.31.9 ZHA, Z-Wave, Matter (Thread and Wi-Fi), ESPHome, Tasmota and Motion Blinds, and since 0.31.10 Lutron Caséta, each checked on a tester's house. Device Sentinel can also follow commands on Shelly, but it stays switched off until it is checked on a house that runs it. If you run Shelly, you can help switch it on: turn on Enable Extended Diagnostics, tick "Response Times" under [Extended Diagnostics](Extended-Diagnostics) and send your diagnostics download. [Become a contributor tester](https://github.com/TheThinkingHome/device_sentinel/discussions/43).

On Zigbee2MQTT and Tasmota, Device Sentinel hears the command leave Home Assistant, so the time the network takes can be told apart from the time Home Assistant takes. On the others it times the whole trip, from the command to the device's answer.

A few Z-Wave commands are not timed, because Home Assistant shows the new state before the device answers:

- a light turned on without a brightness,
- a fan turned on without a speed,
- a garage door's warning signal switch,
- a blind or shade sent to open, close or a position, which shows as opening or closing once the Z-Wave controller takes the command. Its tilt is timed, and so is a garage door, which reports its own opening.

A Z-Wave device that sleeps between check-ins is not timed either: it carries out a command only when it wakes, which can be hours later.

A Matter lock is timed to when it reports locked, unlocked or open. Home Assistant shows a Matter lock locking or unlocking the moment it sends the command, so that is not the lock's answer.

ZHA is given 2 minutes to answer, since it tries a command three times.

## When a Device Is Not Timed

A device that takes commands but is not timed says why on its page, in the Response card:

- **On a network not switched on yet, or not built:** it says so and invites you to become a contributor tester.
- **On a cloud integration:** the answer comes through the maker's cloud, so a slow answer could be the cloud's, not the device's.
- **On an integration Home Assistant checks at set times:** the answer waits for the next check.

The integration's own page says the same in one line. Nothing is shown for a sensor, a device that is set aside or excluded, or with Measure Response Times off.
