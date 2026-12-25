A device on a weak radio link fails now and then: a light that misses a command, a sensor that disappears for a few minutes. Device Sentinel shows you which links are weakening, so you can add a router or move a device before it fails for good.

Find the settings under Settings, Devices & services, Device Sentinel, Configure, Signal Strength.

## Each Device Against Its Own Normal

There's no single number for a healthy signal. A sensor two rooms from the coordinator can live its whole life at a level that would mean trouble for one beside it. So Device Sentinel compares each device only with its own recent days, in LQI (higher is better) or RSSI (closer to zero is better).

It needs 21 days of readings to learn a device's normal. Until then the device is listed under Still Learning on the dashboard's Signal Trends tab, with the day its trend starts.

## Normal and Normal Low

On Signal Trends, NORMAL is the device's typical reading over the weeks before this one, and CHANGE is how far this week has moved from it. VARIANCE says the same in the device's own terms: its usual swing is how far its signal normally moves from one day to the next, and VARIANCE is how many of those swings this week sits from normal, so "−3.0×" means three swings below. Red is 2 or more below, green 2 or more above. NORMAL LOW is the low end of its usual days. A day that falls well below it is a bad day, and the BAD-DAY THRESHOLD column shows where that starts. The device's chart draws the red bad-day threshold only once it has had a bad day.

![A device's radio link against its own normal](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Signal%20Failing%20-%20Temperature%20Living%20Room.png)

## After a Re-Pair or a Channel Change

A device's readings before a re-pair, or before your Zigbee network moved to another channel, don't say what its link is like today. So Device Sentinel compares its signal from that day. The device's chart keeps the old days, with a dashed line where the comparison starts again, and its page says why: "when it was re-paired" or "when its Zigbee network moved to channel 20". Bad days are marked again after 4 days. The device is listed under Still Learning, with the day it started again, until it has 21 days of new readings.

## What You'll Hear About

- **Short drop-outs:** a device that disappears for a few minutes and comes back, twice or more in 12 hours. It is listed under Short Drop-Outs in [the Daily Brief](The-Daily-Brief), once Device Sentinel has learned the device, after about a week. Check its signal, its power, and the router it connects through. When three devices have them at once, you get one line on the [Problem List](The-Problem-List) and, a few minutes later, one alert. Look for something they have in common: a Zigbee or Wi-Fi channel you changed, a router that was unplugged, or an access point that restarted. A drop-out during an outage or [Maintenance Mode](Maintenance-Mode) isn't counted. A device that connects through a hub, such as a Tado valve or a Lightwave socket, reports no signal, so it never has short drop-outs: its outages are listed as unavailable.
- **A railed signal:** a reading stuck at the very end of the scale for three days means the device stopped reporting its signal. It goes on the Problem List as "Signal railed".

A weak day on its own raises no alert. You see it on Signal Trends and on the device's page, in Advanced view.

Signal shows how well a device hears its neighbours. How fast it carries out a command is a separate measure, in the RESPONSE column on Signal Trends: see [Response Times](Response-Times).

The same door sensor's link quality dropped at the start of November and never recovered. Three weeks later, it stopped reporting. The weak days raised no alert, but Signal Trends and the device's page showed the trouble coming.

![A door sensor's link quality over four months, dropping at the start of November, three weeks before it stopped reporting](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Device%20Detail%20-%20Door%20Laundry%20Signal.png)

## Tune It

- **"Bad Day Drop, LQI"** and **"Bad Day Drop, RSSI":** how far the signal must fall to mark a bad day. Raise them to mark fewer days.
- **"Bad Day Sensitivity":** how unusual the fall must be for that device. Lower it to mark more days.
- **"Days of Signal History":** how many past days set the device's normal.
- **"Short Drop-Out Limit (Minutes)":** how long a device may vanish and still count as a short drop-out.
- **"Short Drop-Out Alert (Devices)":** how many devices must have short drop-outs at once before you get an alert. It is 3 by default. Set it to 0 to never get one, or to 1 to hear about any device.

## Mute a Device for Signal

The "Signal Muting" lists stop signal reports, short drop-outs included, for a device and nothing else. You can also press "Mute signal" on its page or on the Problem List.

## Crowded Radio Channels

Zigbee and 2.4 GHz Wi-Fi share the same airwaves. If several devices show weak links at once, [Radio Channels](Radio-Channels) shows whether a Wi-Fi network is in the way.
