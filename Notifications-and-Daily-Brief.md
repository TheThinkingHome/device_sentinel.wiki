This screen decides who hears about a problem, and when. Set it up so your phone interrupts you only when something needs you, and everything else waits for the morning.

Find it under Settings, Devices & services, Device Sentinel, Configure, Notifications and Daily Brief, or on the dashboard's [Settings page](The-Dashboard#settings).

## Name Your House

"House Name" is the name your alerts and Daily Brief use. It reads "Device Sentinel" until you change it. If you run more than one Home Assistant, give each its own name, such as "Lake House", and an alert reads "Lake House: Battery", and the brief "Lake House Daily Brief". Up to 40 characters.

## Choose Who Gets Alerts

- **High-Priority Targets** get each alert at any hour, Quiet Hours included.
- **Normal-Priority Targets** get each alert, except during Quiet Hours.

Pick your phone's Companion app, or a Telegram, ntfy or Discord notify entity, from the list. An email address isn't accepted here: email is for the Daily Brief, below.

Leave High-Priority Targets empty for your first two weeks, while you clear out the noise. A frozen closet sensor can wait until morning. Save high priority for water leaks, or security sensors at an empty house.

## What an Alert Looks Like

Device Sentinel sends one alert for each kind of problem, titled with your House Name and Device, Battery or Signal, such as "Device Sentinel: Battery", and each replaces the last one of its kind on your phone. It says what just happened, then a summary of what is still wrong. Each device is named with its room, such as "Temperature sensor (Kitchen) 15%".

- A new problem makes a sound. A recovery arrives silently.
- A problem that fixes itself within a few moments never reaches your phone.
- When a bridge or broker stops, you get one alert naming it, not one per device.
- When three or more devices of one integration become unavailable within a few minutes of each other, you get one alert naming the integration. Look at what they share, such as the integration's cloud or its hub. Each device keeps its own line on the Problem List.

## Set Quiet Hours

Turn on "Enable Quiet Hours" and set "Start" and "End". During them, Normal-Priority Targets get nothing. An alert held back is not sent later; the Daily Brief tells you what happened.

## Schedule the Daily Brief

[The Daily Brief](The-Daily-Brief) is a morning report of what is wrong and what happened.

- **"When to Send It":** the time it goes out. Set it to the end of your Quiet Hours, so the night's events arrive in one report.
- **"How Often":** every day with an all-clear, only when something needs attention, or never. You can always read it on the dashboard.
- **"Send the Full Brief To":** where it goes, usually your email. [Sending the Daily Brief by Email](Sending-the-Daily-Brief-by-Email) walks you through it.
- **"Links in Reports":** makes each device's name in the brief a link to its page on the dashboard.

## Add a Card to Home Assistant's Notifications

"Create a Persistent Notification" adds one silent card with a line each for Device, Battery and Signal. It reads "All devices reporting." when nothing is wrong, and "No new problems." with the number acknowledged when you've acknowledged everything listed.

## Acknowledge a Problem You Already Know About

Tick a device on the [Problem List](The-Problem-List). Its alerts go quiet, even if it gets worse, until the problem clears.
