# After a Restart

When Home Assistant restarts, some integrations show each device's last known values before the device has said anything. A dead sensor can look alive again. Device Sentinel keeps a list of those integrations and devices, so a restart never hides a dead device from you.

## What It Means for You

- **A device on the list** that was down is reported back only when one of its values changes. Switch it, open it or use it, and it clears.
- **Any other device** is reported back as soon as its values return.
- **A device with a Last Seen sensor**, such as a Zigbee2MQTT, ZHA or Z-Wave device, is judged by when it was last seen, so the list doesn't apply.

## Change the List

Go to Settings, Devices & services, Device Sentinel, Configure, Advanced, "Integrations That Report Cached Values". The integrations Device Sentinel knows about are already ticked.

- **Untick an integration** only if you're sure its devices report live.
- **Tick one** if its devices show old readings after a restart while they are really down.

[Trusted Integrations](https://github.com/TheThinkingHome/device_sentinel/blob/main/docs/TRUSTED_INTEGRATIONS.md) lists each integration checked and why.

## Set One Model

Within one integration, some models report live and others don't. On a device's page, under Actions, the "After a restart" row lets you choose "Reports live" or "Reports cached values". Your choice covers all devices of that make and model.

## When Device Sentinel Asks You

A device's page shows a note when Device Sentinel's guess looks wrong:

- **Back after a restart?** The device is still listed as down, but its values are back. Use it to check. If you know it works, press "It's Back", or "It's Back, This Model Reports Live" to fix the model too.
- **Frozen since a restart?** The device came back after a restart but hasn't changed since. If it doesn't respond when you use it, it was never back. Press "This Model Reports Cached Values After a Restart".

When the same thing keeps happening to one model, a card on the Recommendations tab offers the setting with one button.
