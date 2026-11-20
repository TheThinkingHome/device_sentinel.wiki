The Daily Brief answers two questions each morning: what is wrong, and what happened since yesterday. Read it over coffee and you know the state of your house without opening a dashboard.

It arrives by email on your schedule ([Notifications and Daily Brief](Notifications-and-Daily-Brief)), and the dashboard's Daily Brief tab shows it for any of the last fourteen days.

![The Daily Brief tab: today's Problem List, worst first, with Repeat Offenders and what happened since midnight](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Device%20Detail%20-%20Daily%20Brief.png)

## What It Tells You

**In Short.** A few plain sentences at the top. First, anything that happened to the house itself, such as a restart or a network outage, because that explains the rest. If the Zigbee bridge went down, you won't mistake the fifty devices behind it for fifty dead sensors. Then the day's events in order, and what still needs attention.

**Now.** A table of what needs your attention, worst first. A battery problem names the battery to buy, such as "4× AA".

**Repeat Offenders.** Devices that keep failing for no clear reason, with the other devices that failed at the same moment. Failures that arrive together usually share a cause. "Repeat Offender Threshold" on the [Advanced](Advanced) screen sets how many failures in a week earn a place here.

**Recommendations.** Settings changes that would help, such as a notification target that no longer exists, or a sensor worth switching on.

**Last 24 Hours.** Each event, newest first, timed to the second. On the dashboard this is called What Happened.

## What It Leaves Out

- **Muted devices**, for what they're muted for ([Exclusions and Muting](Exclusions-and-Muting)).
- **Problems you've acknowledged** on [the Problem List](The-Problem-List).
- **How Device Sentinel decided.** The brief tells you what happened, so it reads quickly.
