The dashboard shows what is wrong in your house and lets you fix most of it from one page in your Home Assistant sidebar. Only administrators see it.

![The Device Sentinel dashboard, open on the Daily Brief tab](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Device%20Detail%20-%20Daily%20Brief.png)

## Simple or Advanced

Simple shows what is broken and what to do about it. Advanced adds trends, charts and setup details. A new install opens in Simple. The switch at the top changes the view, and the dashboard opens in the view you chose last time. Detection, alerts and the Recommendations tab are the same in both.

Times and dates follow your own Home Assistant profile, under Localization: a 12-hour or 24-hour clock and the day before or after the month. The time zone is always Home Assistant's own, so a time on the dashboard matches the time in a push, wherever you read it. A choice that leaves it to the browser, such as "Use system locale", follows your profile's language instead.

## The Tabs

- **Daily Brief:** today's [Problem List](The-Problem-List) and what happened, for any of the last fourteen days. Tick a problem to acknowledge it, or mute it from the button beside it.
- **Battery Trends:** which batteries are low, which are falling, and how long each has left ([Low Battery](Low-Battery)). When Device Sentinel sees a battery that may have been changed, it asks at the top of this tab until it is sure, and the tab shows how many questions are open, such as "Battery Trends (1)".
- **Signal Trends:** in Advanced, which radio links are weaker than their own normal ([Signal Strength](Signal-Strength)).
- **Integrations:** each integration, with its device count, what is wrong, and buttons to exclude or mute it ([Exclusions and Muting](Exclusions-and-Muting)). Integrations that only offer services, with no devices, are gathered under "Integrations with nothing to watch": press Show to see them.
- **Networks:** each network your devices use, such as Zigbee2MQTT, Z-Wave, Wi-Fi or a [Lutron](Lutron-Caseta) or [Lightwave](Lightwave) hub, and whether it is running. A chart shows the [radio channels](Radio-Channels) around your server. If your server's Wi-Fi adapter is off, not connected or missing, or no Wi-Fi network is chosen, a question at the top of the tab says so and the tab reads "Networks (1)". Yes takes you to the setting that fixes it. No folds the question to one line, and Show opens it again.
- **Devices:** all the devices Device Sentinel found. The chips at the top filter them: problems, muted, excluded.
- **Recommendations:** cards that prevent a missed or false alarm, such as turning on a switched-off Last Seen sensor, setting a device's type, or installing an update that is waiting for a device. Tick a card's Acknowledged box if you'd rather not act on it. The tab opens on "Open", the cards you haven't acknowledged; "Closed" shows the ones you have, and "All" shows both. Each chip shows its count, and the tab's own count is the open cards. A new install gets them in steps over its first 14 days, so the first visit is not a long list: see [Installation and Setup](Installation-and-Setup#turn-on-the-sensors-it-needs).
- **What's New:** after an update, what changed since the version you last read about, one line per release, with any breaking change first. It is also where you report a problem, suggest a feature, ask a question or share your house's data with the developers. See [What's New](#whats-new) below.

Click any device or integration name to open its page. The buttons at the top are Refresh, [Start Maintenance Mode](Maintenance-Mode), Active Recommendations and the Simple or Advanced switch. Print and the ⋮ menu are at the top right.

The page shows the figures as they were when you opened it or pressed Refresh, so nothing moves while you read. When Device Sentinel has something new, Refresh reads "Refresh: new data". To keep the page up to date by itself, press Refresh twice quickly: it reads "Live" with a green dot, and the page reads again when something changes, at most every 5 seconds. Press it once to stop. Live stops when you leave the dashboard or go back to an earlier day of the Daily Brief, and it waits while you type in a box on the page.

## What's New

After each update, a What's New tab appears after Recommendations, with the version you installed beside its name. A new install shows a welcome instead. The page looks the same each time: two columns that fill the screen, with that update's words in them. A box with more than fits scrolls inside, and "More ▾" at its foot says there is more.

- **What's New:** one line for each release since you last opened the page. An update to a Latest shows that Latest's own summary instead, the same whichever version you came from. Its title says how many breaking changes there are. Any breaking change comes first, in an orange band: something you need to change, such as an automation, and the release it came in. After an update to a Latest, the band is folded, "Breaking Changes (3) ▸": press it to open. The release notes on GitHub have the rest.
- **From the Developers:** a few easy ways to help the project, such as telling us what you think in Discussion & Reviews, starring it on GitHub or sharing your house's data. "How to help" in its title opens the same discussion on GitHub.
- **Talk to the Developers:** choose Report a problem, Suggest a feature, Contribute my house's data or Ask a question, and fill in the boxes. They are the same text boxes the GitHub form asks for, title included; a list to choose from is asked on GitHub itself. The button opens GitHub in a new tab with your words and versions filled in. For a problem or your house's data, it also downloads your diagnostics: open the file and check it, since it names your devices, then drag it into the form and press Create. Optional files the form asks for, such as `device_telemetry.md`, each have their own button under Attachments. With Contribute, one line says whether [Extended Diagnostics](Extended-Diagnostics) is on and which hardware is ticked; press Change to see the switches: Enable Extended Diagnostics, your hardware, and Share Names in Diagnostics. Each changes the setting at once, and the hardware can be ticked only while Extended Diagnostics is on. You need a GitHub account. Device Sentinel sends nothing itself.

Tick "Hide until the next update", at the top right, to take the tab off the row; it comes back after the next update. To turn it off permanently, untick "Show What's New After an Update" in [Advanced](Advanced). Hidden or off, the Talk to the Developers button at the foot of every tab, on the right, opens the page.

## The ⋮ Menu

- **Send Brief:** sends [the Daily Brief](The-Daily-Brief#send-it-now) at once, covering the last 24 hours. It is greyed out until a Daily Brief target is set, and says so.
- **Regenerate Reports:** checks each device and rewrites the reports at once, instead of waiting for the next update.
- **Settings:** opens the [Settings](#settings) page.

A note beside Print says what happened, such as "Sent to 2 targets." or "Reports regenerated."

## Settings

The settings you change most, on the dashboard, under six headings: Notifications and Daily Brief, Exclusions and Muting, Low Battery, Wi-Fi, Advanced and Extended Diagnostics. Click a heading to open it. Every mute list is under Exclusions and Muting, each under its own name, with what Configure says about it, such as what excluding a device deletes.

When you change a setting, its heading says "Not saved yet" and Save turns to the dashboard's colour. Press any Save to save every change you made on the page. Save reads "Saving…" while it works, then the page says "Saved.". If a setting can't be saved, such as an email address typed as a priority target, its heading opens and says why, what you typed stays, and every other change is saved.

The Wi-Fi heading offers the networks Device Sentinel heard at its last check. Configure's Wi-Fi screen lists the networks your server can hear right now.

These are the same settings as Configure, under Settings, Devices & services, Device Sentinel, and changing one in either place changes it in both. The fine tuning stays in Configure: the freeze and signal trend settings, Storage Write Interval, Repeat Offender Threshold, Wi-Fi Confirmation Delay, Keep Settings After Removal and the Data Trim tool. The page links to Configure.

## A Device's Page

Everything about one device, and the buttons to fix it.

![A device's page on the dashboard: a door sensor reported frozen](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Device%20Detail%20-%20Door%20Laundry%20Frozen.png)

- **Status and the bar:** whether it's reporting, frozen, unavailable or never reported. The bar is green while all is normal, yellow when the device is quieter than usual, red when frozen, and gray when unavailable or muted.
- **Type, area and power:** "Not Set" means nobody has set it. Click it to set it. A battery type covers each device of the same model, so a low battery warning can name the battery to buy. With 8 or more areas or labels to choose from, a search box sits above the list: type part of a name and press Enter to pick the first match.
- **Notes:** your own words about the device, such as when you installed it.
- **Battery last replaced:** the day the battery was last changed. Change it with the pencil. When Device Sentinel sees a battery that may have been changed, it asks at the top of the Battery card until it is sure.
- **Mutes:** "Mute freeze", "Mute unavailable", "Mute battery", "Mute signal" and "Mute everything".
- **After a restart:** how this model is read after Home Assistant restarts ([After a Restart](After-a-Restart)).
- **Previous and Next:** step through the list you came from.

"Open in Home Assistant" opens Home Assistant's own page for the device.

## A Network's Page

Click a network on the Networks tab to see how it's doing: its devices and their problems, which status sensors are switched off (with a button to turn each on), and its recent outages.

**If it goes down at the same time each night,** as with a nightly backup or a scheduled router reboot, the page asks whether that's expected. Press "Yes, it is expected" and those outages are marked expected instead of alarming you. You still hear if one runs much longer than usual, happens at another time, or doesn't end. Press "Stop expecting this" to undo it.
