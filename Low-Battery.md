A smoke alarm with a flat battery protects nobody, and a door sensor that dies at 2 AM leaves your alarm guessing. Device Sentinel tells you which batteries are low, which are about to be, and which battery to buy, with nothing to register.

Find the settings under Settings, Devices & services, Device Sentinel, Configure, Low Battery.

## Choose When a Battery Counts as Low

Each kind of battery has its own threshold. A battery at or below it is reported low:

- **"Alkaline Batteries" (10% by default):** AA, AAA and other alkaline cells. An alkaline cell at 10% still has weeks of use.
- **"Lithium and Other Batteries" (20% by default):** 3 V lithium cells such as the CR2032, lithium AA and AAA, other batteries, and any battery whose type isn't set. A lithium cell holds near full and then falls fast.
- **"Rechargeable Batteries" (20% by default):** built-in rechargeable packs, LIR cells, 18650 cells, LiFePO4 and NiMH cells.

The type comes from what you set on the device's page, from Battery Notes' library, or from a Matter device that names its own battery. Set a battery's type, and it's judged by the right threshold.

## Set a Threshold for One Device

Some devices stop working long before their battery reads low. A door lock's motor can pull its cells down so far that it stops at 70%. Give that device a threshold of its own on its page: the "Low at" row, under "Battery level", shows the threshold its battery is judged by, such as "10%, the line for alkaline". In Advanced, press its pencil, enter a whole number from 1 to 99 and press Save. It then reads "70%, this device's own (alkaline is 10%)". Other devices keep their type's threshold. To go back, press the pencil and then "Use the alkaline line, 10%".

The battery is judged again as soon as you save. Raise the threshold above today's level and it reads low straight away; lower it under a low battery's level and it clears. Simple shows the row only for a device with its own threshold.

A low battery stays low until you replace or recharge it. A tired cell climbs back a few points when it rests and then falls again, so a low battery at 13% no longer drops off the list and comes back a few days later. Device Sentinel clears it when the level climbs 25 points above its threshold, as a new cell does, when it finds the new battery, or when you answer Yes or enter the replacement date on the device's page. Lower a threshold, for a type or for one device, or set a type with a lower one, and a battery above the new line clears at once.

The Problem List shows "Low battery", with the level, the day it crossed its threshold, and the battery to buy: "Battery 13.5%. It crossed the threshold on Nov 24. Replace or recharge 2× AAA." Once the device has been silent for two days, it shows "Dead battery". On Battery Trends it is listed as "crossed the threshold".

A low battery whose voltage is also under 2.9 V shows both, for example "battery 9%, 2.4 V".

## When a 3 V Lithium Cell's Voltage Is Falling

For most of its life, a 3 V lithium cell can deliver a steady 3.0 V, then drops quickly, and Energizer says it is fully discharged at 2.0 V. When its voltage falls below 2.9 V, it is near its end, whatever its percentage shows. So a device on one 3 V lithium cell that reports its voltage is listed as voltage falling when its resting voltage is under 2.9 V, and it clears above 2.95 V. The Problem List says, for example, "battery voltage is falling, 2.6 V (new 3.0, spent 2.0)", and the Daily Brief tells you to replace it regardless of its percentage. It isn't sent to your phone. It counts on the "Battery: falling" sensor, not "Battery: low".

The resting voltage is the highest the device reported today or yesterday, so a dip while it transmits doesn't count. Many Zigbee devices report their voltage in tenths of a volt, so "2.9 V" can mean anything up to 2.99 V. A device that has reported only tenths over its last few days is listed at 2.8 V or under, and its page says so.

There is no time left for a falling voltage yet. Device Sentinel keeps each day's voltage, so a forecast can come once there is enough to go on.

An EcoFlow power station's battery is its charge, which you use and refill, so Device Sentinel doesn't report it as a low battery.

## Batteries in the Cold

A battery's voltage drops in the cold and comes back when it warms up. Below 10 °C (50 °F), when the device reports its own temperature, Device Sentinel corrects the voltage to what it would read at 20 °C: 5.5 mV a degree for a 3 V lithium cell, and 3 mV a degree for each AA or AAA cell. A 3 V lithium cell is judged by the corrected voltage, so a healthy cell outdoors isn't listed on a frozen night, and one near its end still is.

The device's page shows both, for example "Resting voltage 2.844 V (2.965 V corrected for −2 °C)", in your Home Assistant temperature unit. An AA or AAA battery is still judged by its percentage, so its corrected voltage is only shown, and only when you've set how many cells it takes.

## Hear Before a Battery Runs Low

Trends and forecasts read each day's highest level, so a battery that sags in the night cold or under load is judged by what it recovers to.

Some batteries, such as the CR2032, stay near full for most of their life and then fall to nothing in about a week. A threshold alone would miss that.

Many Aqara sensors on Zigbee2MQTT show 100% for the same reason: Zigbee2MQTT reads any voltage above 3.0 V as a full battery.

![A door sensor's page: battery 100% on a 3 V lithium cell at 3.005 V, last report at link quality 168, last seen at 1:30 PM](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Device%20Detail%20-%20Door%20Laundry%20Reporting.png)

"Days Till Low Warning" (30 days by default) warns you when a battery is expected to reach your threshold within that many days. Once a battery reads at or under three times its threshold (30% for alkaline, 60% for lithium and rechargeable at the defaults) and has four weeks of readings, Device Sentinel reads it from the smoothed line on its chart, which runs through the middle of the daily readings. It says everything it finds, together:

- **Falling, speeding up:** the line fell at least half as fast again over the last two weeks as over the last four. It goes on the [Problem List](The-Problem-List) and to your phone, like a low battery, and your phone tells you when it is no longer speeding up.
- **Falling:** the line falls at least half a point a week. Once it is expected to reach your threshold within "Days Till Low Warning", it is listed under Batteries to Watch in the Daily Brief and on Battery Trends, with no alert.
- **Stable:** the line falls less than half a point a week. It is never warned about.
- **Below the threshold:** a battery under its threshold leads with it, such as "Below the threshold, falling and speeding up" or "Below the threshold but stable".

The time left reads as a range, such as "reaches 10% in about 3 to 6 weeks". It errs early on purpose, because changing a battery a week too soon costs less than a dead sensor. It starts where the line ends, not at today's reading, which can sit high one day and at 0% the next.

Once a battery is below its threshold, the range says when it will be empty, such as "empty in under a week to about 2 weeks". A worn battery dips each time its device is active, and the device stops when one of those dips goes too low, even if the battery usually reads 7%. The wider the dips, the sooner the range ends.

Some batteries fall from 25% to almost nothing in two days, and no forecast sees that coming. Keep a spare set for the sensors that matter most.

Each point on a device's Battery chart is that day's highest reading, and today's point is its highest so far. Beside the chart, "today: high 8%, low 0%, now 8%" gives today's highest, lowest and current reading. Battery Trends and the device's battery card show today's range under the level, such as "today 0 to 8%". At midnight, last night's level stands in for the new day until the battery reports a new level or voltage; from that report, today's high and low start fresh.

A battery near its end swings wider: it holds its charge at rest and sags each time the device is active. When the swing is at least a fifth of the level and wider than eight weeks before, the device's page says so, for example: "Battery charge is below the 10% threshold and falling, about 2.1 points a week and speeding up. Its readings swing about 3 points from average, up from about 1 point eight weeks ago. A battery near its end does this: it holds its charge at rest but sags each time the device is active. Expected empty in under a week to about 2 weeks." The Problem List adds "Its readings swing widely."

A battery is taken as empty only when its device has stopped reporting for two days or more. A reading of 0% on a busy day is a sag, and the forecast carries on. When you change the battery, "empty" clears as soon as the device reports again. Each forecast is kept and checked, in Advanced under Earlier Forecasts, against the day the device stopped reporting or the day you replaced the battery, whatever its level.

![A door sensor's battery over 132 days: falling about 1.5 points a week, now under its 15% threshold, with about 5 to 7 weeks left](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Battery%20Chart%20-%20Below%20Threshold.png)

## Know Which Battery to Buy

A low battery names the battery, such as "2× CR2032", on the Problem List, on the dashboard and in the Daily Brief. If a device's battery isn't known, or is wrong, set it with the pencil on the device's page. What you set covers all devices of the same model.

## A New or Charged Battery

When you change or charge a battery, Device Sentinel starts its forecast again from that day. The old battery's curve stays on the chart, and a green line labeled "Battery changed" marks the day on the Battery, Signal and Rhythm charts. The device's page shows the date under "Battery Last Replaced", or "Battery Last Charged" for a device you've set as Rechargeable or one with a rechargeable battery type such as an 18650, an LIR cell or NiMH. If the date is wrong, change it with the pencil.

A battery's level is influenced by temperature and load. As temperature decreases, so does a battery's capacity, and as load is applied and removed, such as cycling the deadbolt of a smart lock, voltage drops and rises again. Device Sentinel counts a battery as changed or charged when its daily low and daily high both rise significantly together, and the end charge state remains stable. The lower the original charge, the larger that rise and the more certain the result. A battery changed or charged that was originally near or above 85% cannot be distinguished from a battery's normal movement, so Device Sentinel needs proof: the device restarting with a higher level, a jump in its voltage, or your confirmation.

Device Sentinel asks about each change it sees, at the top of Battery Trends, and the tab reads "Battery Trends (1)". The same question shows at the top of the Battery card on the device's page: "Was this battery changed?", with "Yes, I changed it" and "No". Yes restarts its battery history. No leaves its history as it was. A rechargeable battery is asked "Was this battery charged?".

The question goes on its own as soon as there is proof: a Zigbee2MQTT device starting up again as its battery goes back in, a jump in its voltage, or the device coming back from an outage at a higher level. ZHA, Z-Wave and Matter devices don't tell Home Assistant when they restart this way. Below 85%, a new level that holds for two whole days is counted too, unless another device of the same model rose the same day, as an update to how a model reports its battery can make them all do. A rise on a day the device's firmware or Zigbee2MQTT was updated stays a question, since an update can change how the level is worked out and restarts the device. A level that falls back to where it was ends the question.

## Where You See It

Low batteries show on the Problem List, on each device's page, in the [Daily Brief](The-Daily-Brief) and on the dashboard's Battery Trends tab. Battery Trends opens with any battery Device Sentinel is asking you about, then lists each battery that crossed its threshold, is falling and speeding up, or has its voltage falling under Batteries With Problems, worst first, with chips to show one kind at a time. STATE says everything found, such as "Below the threshold, falling and speeding up". Batteries to Watch is next: those that are falling and may run low soon. The rest are under Other Devices at the bottom: press Show to open it. A device there above three times its threshold reads, for example, "Above 60%", since forecasts start below that. Below it, a device holding its charge reads "Stable", one that reports its level in large steps reads "Coarse, not judged", and one without four weeks of readings reads "Learning". Devices by State of Charge, at the top, counts how many devices sit in each ten percent band.

On a device's page, the Battery card shows the average of each of the last five weeks, with the dates under each week, such as "Dec 13–19", and how far it fell, or "stable". On a phone the weeks are listed as rows, newest first.

For a low battery, TIME LEFT says what to expect: "empty" once its device has stopped reporting for two days or more, "learning" in its first four weeks, the forecast while its charge is falling, and "not falling" while it holds. A device unavailable for less than two days shows nothing there. Each device that reports a level is counted, new ones too. On a new install, Battery Trends says the day forecasts begin: a battery needs four weeks of readings first. A battery already at or under your threshold is reported from day one.

## Mute a Battery

The "Battery Muting" lists stop battery reports for a device and nothing else. You can also press "Mute battery" on its page or on the Problem List. [Exclusions and Muting](Exclusions-and-Muting) explains the lists.
