Quick answers to setup questions, and to things that look wrong but usually aren't. Pick a question to jump to its answer.

**Getting Started**

1. [Do I Have to Configure Anything Right Away?](#1-do-i-have-to-configure-anything-right-away)
2. [How Is This Different From a Blueprint?](#2-how-is-this-different-from-a-blueprint)
3. [What Is the Difference Between Exclude and Mute?](#3-what-is-the-difference-between-exclude-and-mute)
4. [What Should I Exclude or Mute?](#4-what-should-i-exclude-or-mute)
5. [How Do I Get the Daily Brief by Email?](#5-how-do-i-get-the-daily-brief-by-email)
6. [I Can't Find a Tab or a Button. Where Is It?](#6-i-cant-find-a-tab-or-a-button-where-is-it)

**How It Works**

7. [Why Devices, Not Entities?](#7-why-devices-not-entities)
8. [What Is a Gap?](#8-what-is-a-gap)
9. [What Is a Bad Signal Day?](#9-what-is-a-bad-signal-day)
10. [What Is the Difference Between a Low and a Falling Battery?](#10-what-is-the-difference-between-a-low-and-a-falling-battery)
11. [Where Does a Device's Battery Type Come From?](#11-where-does-a-devices-battery-type-come-from)
12. [Can a Battery I Enter Help Battery Notes?](#12-can-a-battery-i-enter-help-battery-notes)
13. [Why Does a Nearly Full Battery Show No Forecast?](#13-why-does-a-nearly-full-battery-show-no-forecast)
14. [Why Is an ESPHome Device or a Matter Light Never Reported Frozen?](#14-why-is-an-esphome-device-or-a-matter-light-never-reported-frozen)
15. [Does a Restart Make It Forget Everything?](#15-does-a-restart-make-it-forget-everything)
16. [Will It Slow Down Home Assistant?](#16-will-it-slow-down-home-assistant)

**Understanding the Numbers**

17. [Why Is My "Watched" Count Lower Than My Device Count?](#17-why-is-my-watched-count-lower-than-my-device-count)
18. [Why Is My "Learned" Count So Low?](#18-why-is-my-learned-count-so-low)
19. [Why Does the Status Sensor Say "Learning"?](#19-why-does-the-status-sensor-say-learning)

**Troubleshooting**

20. [I Muted a Device by Accident. Does It Start Over?](#20-i-muted-a-device-by-accident-does-it-start-over)
21. [What Does "Never Reported" Mean?](#21-what-does-never-reported-mean)
22. [Why Isn't a Dead Device in the "Device: frozen" Sensor?](#22-why-isnt-a-dead-device-in-the-device-frozen-sensor)
23. [My Battery Is Above the Threshold but Still Reported Low](#23-my-battery-is-above-the-threshold-but-still-reported-low)
24. [A Device Keeps Dropping Out. How Do I Stop Hearing About It?](#24-a-device-keeps-dropping-out-how-do-i-stop-hearing-about-it)
25. [I Acknowledged a Problem. Why Is It Still on the List?](#25-i-acknowledged-a-problem-why-is-it-still-on-the-list)
26. [My Zigbee Coordinator Crashed. Will I Get an Alert for Each Device?](#26-my-zigbee-coordinator-crashed-will-i-get-an-alert-for-each-device)
27. [All My MQTT Devices Went Down at the Same Second](#27-all-my-mqtt-devices-went-down-at-the-same-second)
28. [Error: Notification Service Not Found](#28-error-notification-service-not-found)
29. [My House Lost Power. Is What It Learned Lost?](#29-my-house-lost-power-is-what-it-learned-lost)
30. [I Replaced a Battery. What Do I Do?](#30-i-replaced-a-battery-what-do-i-do)
31. [My Bluetooth Proxy Is Listed Three Times. Will It Be Reported Three Times?](#31-my-bluetooth-proxy-is-listed-three-times-will-it-be-reported-three-times)
32. [A Device Has the Wrong Type. Does It Matter?](#32-a-device-has-the-wrong-type-does-it-matter)
33. [I Found a Bug. What Do You Need?](#33-i-found-a-bug-what-do-you-need)
34. [A Device Is Working but Still Listed After a Restart. Why?](#34-a-device-is-working-but-still-listed-after-a-restart-why)
35. [Signal Trends and Battery Trends Are Empty on My New Install. Is It Broken?](#35-signal-trends-and-battery-trends-are-empty-on-my-new-install-is-it-broken)
36. [The Firmware and Software Updates Card Lists Some of My Devices. Is That Right?](#36-the-firmware-and-software-updates-card-lists-some-of-my-devices-is-that-right)

---

## Getting Started

### 1. Do I Have to Configure Anything Right Away?

No. Device Sentinel starts with sensible defaults. On day one, choose where alerts go under [Notifications and Daily Brief](Notifications-and-Daily-Brief), then open the Recommendations tab on [the dashboard](The-Dashboard) and turn on any Last Seen, Battery or Z-Wave status sensor it lists as switched off. [Installation and Setup](Installation-and-Setup) walks through the first two weeks.

### 2. How Is This Different From a Blueprint?

A blueprint asks you to keep a list of entities and guess a timeout. Device Sentinel needs no list and learns how often each device reports, so a busy motion sensor and a sleepy door sensor each get a fair wait.

### 3. What Is the Difference Between Exclude and Mute?

Exclude is for things that aren't hardware in your house. Nothing about an excluded integration or device is learned or kept, and what it had recorded is discarded at the next local midnight, so taking it back before then loses nothing. Mute keeps a device off the Problem List and out of reports and alerts, but Device Sentinel still watches it and keeps its history. Lift a mute months later and the device is judged again at once. Both are on [Exclusions and Muting](Exclusions-and-Muting).

### 4. What Should I Exclude or Mute?

A new install already excludes phones (Mobile App), Ping, Spook, Fully Kiosk Browser, your router integration, Music Assistant, Alexa Media Player, Google Cast and the TV integrations. Others Device Sentinel recommends excluding get a card on the Recommendations tab, with an Exclude button. Mute what you don't want to hear about, such as Bluetooth proxies, wall dashboard screens or seasonal smart plugs. If you aren't sure, leave it watched; you can mute it later.

### 5. How Do I Get the Daily Brief by Email?

Set up Home Assistant's SMTP integration and add a recipient. Each recipient then appears under Send the Full Brief To on [Notifications and Daily Brief](Notifications-and-Daily-Brief) as "Email, HTML". Choose it from the list; an email address typed into the field will not work. [Sending the Daily Brief by Email](Sending-the-Daily-Brief-by-Email) has the steps, with Gmail as the example. Without email, the dashboard's Daily Brief tab shows any of the last fourteen days.

### 6. I Can't Find a Tab or a Button. Where Is It?

It is probably in Advanced. Simple shows what is broken and what to do about it; Advanced adds the trends, charts and setup details, with the Signal Trends tab. Switch the view at the top of [the dashboard](The-Dashboard), or set the view it opens in on the [Advanced](Advanced) screen.


## How It Works

### 7. Why Devices, Not Entities?

One answer per physical device, not thirty alerts for one dead weather station. Any of a device's own entities reporting proves the device is alive. See [Freeze Detection](Freeze-Detection).

### 8. What Is a Gap?

The time between two reports from a device. Device Sentinel learns each device's usual longest gap and reports it frozen when a gap runs well past that. See [Freeze Detection](Freeze-Detection).

### 9. What Is a Bad Signal Day?

A day when a device's radio link was weaker than its own normal by more than you allow. See [Signal Strength](Signal-Strength).

### 10. What Is the Difference Between a Low and a Falling Battery?

A battery that needs you is one of three things:

- **Low:** it reached its type's threshold, 10% for alkaline, 20% for lithium, other and rechargeable by default, and has not been replaced or recharged since.
- **Voltage falling:** a 3 V lithium cell's voltage is under 2.9 V, so it is near its end whatever its percentage shows. This is what the "Battery: falling" sensor counts.
- **Falling, speeding up:** its charge fell faster over the last two weeks than over the last four, so you hear before it reaches your threshold.

A battery that is falling but not speeding up is listed under Batteries to Watch in the Daily Brief and on Battery Trends, with no alert. See [Low Battery](Low-Battery).

### 11. Where Does a Device's Battery Type Come From?

From your answer for that device first, then your answer for another device of the same model, then the device library of [Battery Notes](https://github.com/andrew-codechimp/HA-Battery-Notes), which is built into Device Sentinel, then the battery a Matter device names for itself. You don't need Battery Notes installed, and an installed Battery Notes is never read. A device none of these covers reads "Not Set" beside Power on its page; press it to choose the battery, and your answer covers each device of the same model.

### 12. Can a Battery I Enter Help Battery Notes?

Yes. After you add or change a battery type, a "Send to Battery Notes" button opens Battery Notes' New Device form, filled in with the device's maker and model. Battery Notes' author reviews each entry by hand, and an accepted entry reaches Device Sentinel with a later release. The button isn't offered for a wired device, for an answer that matches the library already, or for a device with no maker or model.

### 13. Why Does a Nearly Full Battery Show No Forecast?

A battery is judged for falling only once it reads at or under three times its low threshold, 60% for a lithium cell at the default of 20%, and has been heard on at least 28 of the last 42 days. Above that, its page and Battery Trends show the level and the weekly averages only. See [Low Battery](Low-Battery).

### 14. Why Is an ESPHome Device or a Matter Light Never Reported Frozen?

Because a quiet spell says nothing about whether it works. An ESPHome device is judged by its connection to Home Assistant. A Matter device of a type that reports only when used, such as a light, plug, switch or button, is judged by being available. Lutron Caséta devices are judged by their hub. Each is still reported unavailable when it goes.

### 15. Does a Restart Make It Forget Everything?

No. What Device Sentinel learned and its Problem List are kept. A device quiet for twenty hours before a restart is still twenty hours quiet afterwards.

### 16. Will It Slow Down Home Assistant?

Device Sentinel keeps routine activity in memory and writes its files once per Storage Write Interval, 15 minutes by default; a judgment, such as a frozen device, is saved at once. If Home Assistant runs from an SD card, raise the interval to 30 or 60 minutes on the [Advanced](Advanced) screen.


## Understanding the Numbers

### 17. Why Is My "Watched" Count Lower Than My Device Count?

Device Sentinel sets aside what isn't hardware, such as service integrations, add-ons and disabled devices, plus second listings of hardware already watched, the entries a router such as TP-Link Omada makes for each Wi-Fi client, and anything you excluded. The Devices tab's Excluded chip lists what you excluded, and its Set aside chip, in Advanced, gives the reason for the rest. A device with nothing switched on that reports, such as a hub with only its Identify button on, is set aside too. When it has a sensor switched off that would let Device Sentinel watch it, the Switch On to Watch card on the Recommendations tab names that sensor, with a button to turn it on.

### 18. Why Is My "Learned" Count So Low?

A device counts as learned once it has seven learned days, so a new install climbs over its first week or two. Until then a device is judged for unavailable and never reported, but not for frozen.

### 19. Why Does the Status Sensor Say "Learning"?

No device has finished its first seven days yet. It changes to "Watching" once one has. Unavailable devices are reported meanwhile.


## Troubleshooting

### 20. I Muted a Device by Accident. Does It Start Over?

No. Muting stops the reporting, not the learning. Unmute it and Device Sentinel judges it straight away.

### 21. What Does "Never Reported" Mean?

Device Sentinel has not heard from the device in the 48 hours since it first saw it: usually a dead battery, no power, or a leftover entry for a device that is gone. If the Recommendations tab lists it under Last Seen Sensor Switched Off, turn that sensor on. After 14 days it also shows under Devices That Have Never Reported on the Recommendations tab: check the device, or exclude it from the card if it is gone.

### 22. Why Isn't a Dead Device in the "Device: frozen" Sensor?

The sensor is switched off at install; turn it on from the integration's entities in Home Assistant. Otherwise, the device is still in its first seven days, it is unavailable rather than frozen, or it is judged by its connection or its hub (see [above](#14-why-is-an-esphome-device-or-a-matter-light-never-reported-frozen)).

### 23. My Battery Is Above the Threshold but Still Reported Low

A low battery stays reported until you replace or recharge it. A tired cell climbs back a few points at rest and falls again, so 13% after a low of 10% is still the same tired cell. It clears when the level climbs 25 points above its threshold, as a new cell does, or when you confirm or enter the replacement date on the device's page. See [Low Battery](Low-Battery).

### 24. A Device Keeps Dropping Out. How Do I Stop Hearing About It?

One device that keeps dropping out sends no alert. It is listed under Short Drop-Outs in the Daily Brief, and leaves after 12 hours with no drop. The Signal mute hides it there. You get an alert only when three devices have short drop-outs at once, because they probably share a cause. "Short Drop-Out Alert (Devices)" in Signal Strength sets that number; 0 turns the alert off. A device that keeps dropping out usually has a weak route to it rather than a dying radio, so check its signal and the router it connects through. See [Signal Strength](Signal-Strength).

### 25. I Acknowledged a Problem. Why Is It Still on the List?

Ticking an item means "I know about this." It stays on the list as completed and stops sending phone notifications. Device Sentinel clears it itself when the device reports again, and tells you it recovered. See [The Problem List](The-Problem-List).

### 26. My Zigbee Coordinator Crashed. Will I Get an Alert for Each Device?

No. You get one row and one alert naming the coordinator and counting the devices behind it. When it comes back, the devices get three minutes to rejoin before any is reported on its own. See [Zigbee2MQTT](Zigbee2MQTT) and [ZHA](ZHA).

### 27. All My MQTT Devices Went Down at the Same Second

Your MQTT broker stopped or restarted. Device Sentinel reports the broker, not your seventy-four smart plugs. See [Bridge, Broker and Wi-Fi Sensors](The-Device-Page#bridge-broker-and-wi-fi-sensors).

### 28. Error: Notification Service Not Found

You probably renamed your phone or removed the companion app. Pick your targets again on [Notifications and Daily Brief](Notifications-and-Daily-Brief), or accept the [Repairs](Repairs) card "A Device Sentinel Notification Target No Longer Exists", which removes the missing ones.

### 29. My House Lost Power. Is What It Learned Lost?

No. At most, the routine progress since the last save goes, about 15 minutes at the default Storage Write Interval. Anything that carries a judgment, such as a frozen device, is saved at once.

### 30. I Replaced a Battery. What Do I Do?

Nothing, usually. When a level jumps up, Device Sentinel knows you changed the battery and starts its history again. The device's page shows the day under Battery Last Replaced and asks you to Confirm it, change the date, or Cancel it. See [Low Battery](Low-Battery).

### 31. My Bluetooth Proxy Is Listed Three Times. Will It Be Reported Three Times?

No. Device Sentinel watches one listing and sets the others aside as clones. The watched device's page names them under "Same hardware".

### 32. A Device Has the Wrong Type. Does It Matter?

Mostly for sorting and filtering. On a Matter device it also decides how the device is judged (see [above](#14-why-is-an-esphome-device-or-a-matter-light-never-reported-frozen)). Press the pencil beside Type on the device's page and pick the right one. Your answer covers each device of the same model.

### 33. I Found a Bug. What Do You Need?

What you expected, what happened, and your diagnostics file. The easiest way is Talk to the Developers, at the foot of any tab on [the dashboard](The-Dashboard#whats-new): choose Report a problem and fill in the boxes, and it downloads your diagnostics and opens GitHub with your versions filled in. Or open an issue on [GitHub](https://github.com/TheThinkingHome/device_sentinel/issues) yourself, with your diagnostics file (Settings, Devices and Services, Device Sentinel, the three-dot menu, "Download diagnostics").

### 34. A Device Is Working but Still Listed After a Restart. Why?

Its integration, or its make and model, is on the list of those that show cached values after a restart, and none of its values has changed since. Use the device, or press It's Back on its page. If that model always reports live, set it there. See [After a Restart](After-a-Restart).

### 35. Signal Trends and Battery Trends Are Empty on My New Install. Is It Broken?

No. A signal trend needs 21 days of readings from a device, and a battery forecast needs four weeks. Until then, each tab opens with a box saying the day its trends start. Signal Trends lists each device still learning, with the day its trend starts. A battery at or under your threshold is reported from the first day. Short drop-outs are reported once a device has a week of learned days.

### 36. The Firmware and Software Updates Card Lists Some of My Devices. Is That Right?

Device Sentinel calls a device behind only when Home Assistant offers it an update, or, when the device has no update check switched on, when other devices of the same make, model and hardware run a newer version. A mix of versions on devices that give no hardware version is never called behind, because one model name can hold different hardware, each on its own current firmware. A device with several updates waiting, such as a Synology and its packages, has a line for each one, by name.

Home Assistant's own list of updates, under Settings, shows only the ones it can install for you, so an update can be on this card and not there. Install those from the device's own app or page. If you are holding an update back on purpose, tick the row's Acknowledged box. See [The Dashboard](The-Dashboard).
