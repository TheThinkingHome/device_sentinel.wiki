# Exclusions and Muting

This screen keeps the noise out, so each alert you get is about something that matters. One rule to remember: excluding stops the watching, muting stops only the reporting.

Find it under Settings, Devices & services, Device Sentinel, Configure, Exclusions and Muting.

![The Exclusions and Muting screen](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Integration%20Settings%20Exclusions%20and%20Muting.png)

## Exclude What Isn't a Device in Your House

Exclude an integration whose devices aren't hardware that can fail: tools such as Spook and Ping, phones that leave the house, or a TV that goes unavailable each time you switch it off. Device Sentinel forgets everything about it at the next midnight, so taking it back before then loses nothing.

A new install already excludes phone apps, wall tablets, Spook, Ping, your router and the TV and media players. Take one off and it stays off. Others worth excluding get a card on the dashboard's Recommendations tab.

To exclude one device, pick it under "Devices to Exclude", or press "Exclude this device" on its page in the dashboard's Advanced view.

If two integrations see the same device, you don't need to exclude the copy. Device Sentinel watches one and lists the others under "Same hardware".

## Mute What You Don't Want to Hear

A muted device is still watched and keeps its history, but stays off the Problem List, the alerts and the Daily Brief. Lift the mute months later and it is judged again at once. Use "Global Muting" for things like Bluetooth proxies, wall screens or seasonal plugs.

To silence just one kind of problem, use the mute lists on [Low Battery](Low-Battery), [Signal Strength](Signal-Strength) and Freeze and Unavailable Detection ([Freeze Detection](Freeze-Detection)). A wall tablet on permanent power, for example, can be muted for battery and still be reported if it drops off your Wi-Fi.

## Choose What a Mute Covers

Each mute list has three parts, from broad to narrow:

- **Integrations:** all the devices of that integration.
- **Labels:** the devices that carry the label. Add a label to a device in Home Assistant and the mute applies at once.
- **Devices:** the devices you pick.

Saving a broad mute here removes the narrower picks it covers, and they don't come back if you lift it later.

## Mute From the Dashboard

A device's page has buttons for "Mute freeze", "Mute unavailable", "Mute battery", "Mute signal" and "Mute everything". Press one again to lift it. The Problem List puts the matching mute beside each problem, and the Integrations tab has the same buttons for a whole integration.

To see what is muted or excluded, use the Muted and Excluded chips on the dashboard's Devices and Integrations tabs.
