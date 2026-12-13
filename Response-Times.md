A light that takes five seconds to come on, or a lock that does not answer at all, is a device in trouble or a weak mesh, often before it stops reporting. Device Sentinel times how long each Zigbee2MQTT device takes to carry out a command from Home Assistant, learns its normal, and tells you when it gets slow.

## What Is Timed

Every command Home Assistant sends to a Zigbee2MQTT device that Device Sentinel watches:

- **Lights:** on, off, toggle, brightness, colour temperature and colour.
- **Switches, fans, covers, valves and locks.** A cover or valve counts as answered when it starts to move, not when it finishes: a curtain can take half a minute to close.
- **Thermostats:** setpoint, mode, preset and fan mode.
- **Device settings** that Zigbee2MQTT shows as numbers and lists, such as a switch's power-on behaviour.

It does not matter how the command names the device: by name, area, floor or label, from a dashboard, a script, an automation or a voice assistant. A light group, or a scene, is timed through the devices it sets.

A command that changes nothing is not timed: turning on a light that is on, or setting a dimmer to the brightness it has. Buttons and text are not timed.

A device on batteries is given 5 minutes to answer, since a battery lock or radiator valve checks in only every so often. Any other device is given 60 seconds.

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

## Zigbee2MQTT Only

Zigbee2MQTT is the one network where Device Sentinel hears the command leave Home Assistant, so the time the network takes can be told apart from the time Home Assistant takes. ZHA, Z-Wave, Matter and Wi-Fi devices are not timed yet.
