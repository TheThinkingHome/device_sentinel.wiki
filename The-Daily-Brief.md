The Daily Brief answers two questions each morning: what is wrong, and what happened since yesterday. Read it over coffee and you know the state of your house without opening a dashboard.

It arrives by email on your schedule ([Notifications and Daily Brief](Notifications-and-Daily-Brief)), and the dashboard's Daily Brief tab shows it for any of the last fourteen days.

![The Daily Brief tab: today's Problem List, with Repeat Offenders and what happened since midnight](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Device%20Detail%20-%20Daily%20Brief.png)

Times and dates follow the choices in the Home Assistant owner's profile, under Localization: a 12-hour or 24-hour clock, and the day before or after the month. The brief, the pushes and the Problem List go to everyone, so they follow the owner. The dashboard follows whoever is looking at it.

## What It Tells You

**Now.** A table of what needs your attention. REASON gives the one thing wrong with each device, such as "Dead battery", and DETAILS gives the rest, with the battery to buy, such as "4× AA". On the dashboard this is the Problem List. Press REASON to put the most serious problems first.

**Short Drop-Outs.** Devices that lost their connection for a few minutes and came back on their own, twice or more in 12 hours. If several are listed, look for something they have in common, such as a Zigbee router that was unplugged. See [Signal Strength](Signal-Strength).

**Repeat Offenders.** Devices that keep failing for no clear reason, with the other devices that failed at the same moment. Failures that arrive together usually share a cause. "Repeat Offender Threshold" on the [Advanced](Advanced) screen sets how many failures in a week earn a place here.

**Slow to Respond.** Each Zigbee2MQTT device that was slow to carry out commands yesterday, or did not carry one out, with its slowest time and its usual one. See [Response Times](Response-Times).

**Recommendations.** Settings changes that would help, such as a notification target that no longer exists, or a sensor worth switching on.

**Last 24 Hours.** Each event, newest first, timed to the second. On the dashboard this is called What Happened.

## Send It Now

Send Brief, in the ⋮ menu at the top of [the dashboard](The-Dashboard), sends the brief at once to the targets in "Send the Full Brief To" ([Notifications and Daily Brief](Notifications-and-Daily-Brief)). It covers the last 24 hours, and its title says when it was sent: "Device Sentinel Daily Brief, Last 24 Hours (22 Nov 2026, 14:20)".

- **It goes in Quiet Hours too,** because you asked for it.
- **The morning brief still comes** at its usual time.
- **Greyed out?** No Daily Brief target is set yet. A phone can't take the brief, so pick an email or another notify service.

## What It Leaves Out

- **Muted devices**, for what they're muted for ([Exclusions and Muting](Exclusions-and-Muting)).
- **Problems you've acknowledged** on [the Problem List](The-Problem-List).
- **How Device Sentinel decided.** The brief tells you what happened, so it reads quickly.
