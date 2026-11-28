A quiet dashboard should mean a healthy house. This page tells you what Device Sentinel catches and what needs another kind of check, so you know how far to trust it.

## What It Catches

- **A device that stopped reporting** but still shows its last value, such as a door that reads "closed" ([Freeze Detection](Freeze-Detection)).
- **A device Home Assistant has lost,** for longer than a passing blip.
- **A device that never reported,** 48 hours after Device Sentinel first saw it.
- **A battery running down,** with the time it has left ([Low Battery](Low-Battery)).
- **A weakening radio link** or a device that keeps dropping out ([Signal Strength](Signal-Strength)).
- **A hub, bridge or network going down,** told once instead of once per device ([The Problem List](The-Problem-List)).

## What It Can't Tell You

**When Home Assistant itself is down.** Device Sentinel runs inside Home Assistant, so it is silent while Home Assistant is stopped. Use a check that runs outside it.

**Whether a new device has frozen.** A device needs about a week of learning before it can be reported frozen. Until then you still hear if Home Assistant loses it.

**Whether a command arrived.** Device Sentinel hears what devices report, not whether a light obeyed. An infrared remote that only sends can't be checked.

**Whether a reading is right.** A sensor that reports a wrong value on time looks healthy. For a reading that matters, compare it with a second sensor.

**Battery and signal nobody reports.** Device Sentinel judges only the battery and signal a device reports itself. A level added by another integration, such as Battery Notes, doesn't count.

**Some devices are judged another way.** ESPHome devices, Matter lights and plugs, and Lutron devices are never reported frozen, because a long quiet spell is normal for them. They are judged by their connection or their hub, and you still hear if Home Assistant loses them. But a Lutron light that loses power isn't seen at all, because Lutron never tells Home Assistant ([Lutron Caséta](Lutron-Caseta)). Their pages say "Judged by its connection" or "Judged by its hub".

**Integrations that copy or poll.** Some integrations copy another device's readings, or fetch news from a cloud on a timer. [Cloud Integrations That Poll](Cloud-Integrations-That-Poll) explains what Device Sentinel can see through them.

**What you chose not to hear.** An excluded device isn't watched. A muted device is watched but not reported. If a device you care about never appears, check the Excluded and Muted rows on its page.
