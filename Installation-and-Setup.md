Installing takes a few minutes. The first two weeks are when Device Sentinel learns your house, and a little attention then means it only interrupts you when something really needs you.

## Install It

[![Open Device Sentinel in your Home Assistant's Marketplace, or in HACS before 2026.11.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=TheThinkingHome&repository=device_sentinel&category=integration)

Device Sentinel is in the Home Assistant Marketplace, and in HACS before Home Assistant 2026.11. It needs Home Assistant 2026.5 or newer.

On Home Assistant 2026.11 and newer:

1. Go to Settings, Marketplace, search for Device Sentinel and open it.
2. Select Install, then Install again in the dialog.
3. If the setup page doesn't open on its own, go to Settings, Devices & services, Add Integration, and search for Device Sentinel. If Home Assistant needs a restart first, a repair under Settings, System, Repairs restarts it for you.

On Home Assistant 2026.5 to 2026.10:

1. Open HACS, search for Device Sentinel and open it.
2. Click Download, then restart Home Assistant.
3. Go to Settings, Devices & services, Add Integration, and search for Device Sentinel.

It starts watching your devices as soon as you click "Submit".

## Week One: Clear Out the Noise

While Device Sentinel learns, you may hear about things that aren't hardware at all: phone apps, network pings or a wall tablet. Clear them out on [Exclusions and Muting](Exclusions-and-Muting). If it isn't a device that can fail in your house, exclude it. If you don't mind when it goes quiet, mute it.

## Week Two: Quiet Devices Are Reported

From about day 7, a device that stays quiet much longer than usual is reported as frozen. You may see a few false alarms as devices show a long gap for the first time. Mute the ones that come and go by nature, such as a sensor in a car. By day 14 you can trust what it tells you.

## Turn On the Sensors It Needs

Device Sentinel detects as much as it can on its own, but a few details from you help it work more accurately in your home. To keep setup easy, the Recommendations tab walks you through it one step at a time over the first two weeks. A card at the top of the tab shows the step you're on:

1. **Day 1:** turn on the sensors Home Assistant switched off.
2. **Day 1, once step 1 is done:** answer the Wi-Fi adapter question at the top of the Networks tab, so Device Sentinel can hear your Wi-Fi.
3. **Day 3:** exclude the integrations that aren't hardware.
4. **Day 7:** set each device's battery or power source.
5. **Day 14:** your missing device types, areas and names, for easier sorting and better descriptions in alerts and recommendations.

A step opens on its day once the steps before it are done. Tick a step's Acknowledged box to skip it. By day 14 all the steps are open. If you'd rather do everything at once, press "Show all recommendations". Problems, such as a battery to confirm, show from day 1.

Many integrations ship useful sensors switched off. In step 1, press the button on each row:

- **Switch On to Watch.** A device with nothing switched on that reports, such as a Matter hub with only its Identify button on, can't be watched at all. This card names the one sensor that would let Device Sentinel watch it, often its signal strength (RSSI), and turns that one on.
- **Last Seen Sensor Switched Off.** The most important one. With Last Seen on, a dead device is caught in minutes, not hours.
- **Battery Sensor Switched Off.** Lets Device Sentinel warn you about batteries.
- **Z-Wave Status Switched Off.** Lets Device Sentinel report a Z-Wave device the moment Z-Wave loses it.

In step 4, set each device's battery or power source. A low battery warning can then name the battery to buy.

## Go Through the Settings

Open Settings, Devices & services, Device Sentinel, Configure, or Settings in the dashboard's ⋮ menu for the settings you change most. The screens are in the order most people need them, and each has its own page in this wiki. Two are worth a minute in the first week:

- **[Notifications and Daily Brief](Notifications-and-Daily-Brief):** set Quiet Hours and send the Daily Brief when they end.
- **[Advanced](Advanced):** read it if Home Assistant runs on an SD card.

The settings screens show in French or Spanish when Home Assistant is set to either.

## If Home Assistant Runs in Docker

Docker gives a container 10 seconds to stop. Home Assistant saves its integrations' data at the very end of shutdown, so a busy system can lose what Device Sentinel learned that day. Give it two minutes:

- **Docker Compose:** add `stop_grace_period: 2m` under the Home Assistant service.
- **`docker stop` or `docker restart`:** add `-t 120`.

Home Assistant OS and Supervised already allow enough time.

## Remove Device Sentinel

Go to Settings, Devices & services, Device Sentinel, open the three-dot menu and choose Delete. Then uninstall it: in the Marketplace, open Device Sentinel, then the three-dot menu, then Uninstall; before Home Assistant 2026.11, remove it in HACS. Device Sentinel deletes everything it wrote, unless you keep your settings as below.

To stop Device Sentinel for a while, choose Disable in the same menu instead. It keeps everything, history included, and picks up where it left off when you enable it again.

### Keep Your Settings for a Reinstall

To delete Device Sentinel and add it again later without setting it up from scratch, turn on Keep Settings After Removal at the end of the Advanced settings, save, and then delete it. When you add it again on the same Home Assistant, your settings come back, and so do your answers on device pages, such as battery types, device types and notes. History and reports are still deleted, so Device Sentinel learns your devices again. Areas, names and labels belong to Home Assistant, so a change you made to them in the meantime stays.

The switch comes back on with your settings. Turn it off before deleting when you want a clean start.
