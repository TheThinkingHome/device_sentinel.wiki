# FAQ and Troubleshooting

Short answers to the questions people ask most. Each links to the page with more.

## Getting Started

### Do I Have to Set Anything Up?

No. Device Sentinel starts with sensible defaults. On day one, choose where alerts go ([Notifications and Daily Brief](Notifications-and-Daily-Brief)) and turn on the sensors the Recommendations tab lists as switched off. [Installation and Setup](Installation-and-Setup) covers the first two weeks.

### How Is This Different From a Blueprint?

A blueprint needs you to list your sensors and guess a timeout. Device Sentinel needs no list, and learns how often each device reports, so a busy motion sensor and a sleepy door sensor each get a fair wait.

### Should I Exclude or Mute It?

Exclude what isn't a device that can fail, such as a phone app. Mute what you'd rather not hear about but still want watched, such as a seasonal plug. If you aren't sure, leave it watched. [Exclusions and Muting](Exclusions-and-Muting) explains both.

### I Can't Find a Tab or a Button

It's probably in Advanced view. Switch it at the top of [the dashboard](The-Dashboard).

## Things You Might See

### Why Are the Trends Empty on My New Install?

A signal trend needs 21 days of readings and a battery forecast needs four weeks. Each tab says the day its trends start. A battery already at or under your threshold is reported from the first day.

### Why Does the Status Sensor Say "Learning"?

No device has finished learning yet, which takes about a week. You still hear if Home Assistant loses a device in the meantime.

### Why Is My "Watched" Count Lower Than My Device Count?

Device Sentinel sets aside what isn't hardware, second listings of the same device, and anything you excluded. The Devices tab's chips show each, with the reason.

### What Does "Never Reported" Mean?

Device Sentinel hasn't heard from the device once in the 48 hours since it first saw it. Usually it's a flat battery, no power, or a leftover entry for a device that's gone.

### A Light I Rarely Use Keeps Being Reported Frozen

Some devices only speak when used, so a quiet day looks like a fault. Press "Mute freeze" on its page. You'll still hear if Home Assistant loses it. [Freeze Detection](Freeze-Detection) explains.

### My Battery Is Above the Threshold but Still Reported Low

A low battery stays reported until it reads three points above your threshold, so a battery hovering at the line doesn't alert you each time it wobbles.

### A Device Keeps Dropping Out. How Do I Stop Hearing About It?

It's listed with short drop-outs, a sign of a weak link. Check its signal and the router it connects through ([Signal Strength](Signal-Strength)). To stop hearing about it, press "Mute signal" on its page.

### I Acknowledged a Problem. Why Is It Still on the List?

Ticking means "I know about this". It stops the alerts, and Device Sentinel clears the line itself when the device reports again ([The Problem List](The-Problem-List)).

### A Device Is Working but Still Listed After a Restart

Its integration shows old values after a restart, so Device Sentinel waits for a real change. Use the device, or press "It's Back" on its page ([After a Restart](After-a-Restart)).

### A Firmware Card Lists Some of My Devices

Home Assistant offers them an update, or other devices of the same model and hardware run a newer version. If you're holding an update back on purpose, tick the row's Acknowledged box.

## When Something Goes Wrong

### My Zigbee Coordinator Crashed. Will I Get an Alert for Each Device?

No. You get one line and one alert naming the coordinator ([Zigbee2MQTT](Zigbee2MQTT), [ZHA](ZHA)). The same goes for your MQTT broker.

### Error: Notification Service Not Found

You probably renamed your phone or removed the Companion app. Pick your targets again, or accept the [Repairs](Repairs) card, which removes the missing ones.

### My House Lost Power. Is What It Learned Lost?

No. At most the last 15 minutes of routine activity, which repairs itself as devices report. Problems are saved the moment they happen.

### I Replaced a Battery. What Do I Do?

Nothing, usually. Device Sentinel notices the jump and asks you to confirm it on the device's page ([Low Battery](Low-Battery)).

### Will It Slow Down Home Assistant?

It's built not to. It keeps routine activity in memory and saves it every 15 minutes. On an SD card, see [Advanced](Advanced).

### I Found a Bug. What Do You Need?

What you expected, what happened, and your diagnostics download (Settings, Devices & services, Device Sentinel, the three-dot menu, "Download diagnostics"). Then [open an issue](https://github.com/TheThinkingHome/device_sentinel/issues).
