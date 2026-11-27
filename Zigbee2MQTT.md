Device Sentinel gets the most from Zigbee2MQTT, with nothing to set up. Your Zigbee devices are watched for going quiet, flat batteries and weak signal from the day you install.

## One Alert When the Coordinator Stops

If your coordinator crashes or loses power, you get one line naming it and counting the devices behind it, not an alert for each light, plug and door sensor. A "Bridge: Zigbee2MQTT" sensor shows whether it is running.

![The Bridge: Zigbee2MQTT sensor and the Broker: MQTT sensor beneath it](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/sensor.device_sentinel_bridge%20&%20_broker.png)

## Your Repairs Are Recognized

When you press "Permit join" in Zigbee2MQTT, a device that comes back while pairing is open is treated as your fix. The long gap doesn't teach Device Sentinel to wait longer for that device. For a fix Zigbee2MQTT can't see, such as a battery swap, use [Maintenance Mode](Maintenance-Mode).

Pairing ends when the time you chose in Zigbee2MQTT runs out, even if Zigbee2MQTT's closing message never reaches Home Assistant.

## A Second Opinion

Turn on Availability in Zigbee2MQTT's settings, under Settings, Availability, and its own online or offline view shows beside Device Sentinel's. Zigbee2MQTT waits 10 minutes before calling a mains device offline, and 25 hours for a battery device, so Device Sentinel usually spots a dead sensor first. "Online" beside a frozen device isn't a contradiction; "offline" confirms it.

![Zigbee2MQTT's Availability settings: the switch to turn it on, 10 minutes for mains devices and 1500 minutes for battery devices](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Z2M%20Availability%20Settings.png)

The 25 hours start again each time Zigbee2MQTT restarts. A battery sensor that dies a few hours before a nightly restart stays "online" until 25 hours after that restart, or until the next restart after its own 25 hours, so it can show online for up to two days. Leave both timeouts at their defaults: a battery remote that is quiet for hours is healthy, and a shorter limit would mark it offline and back again.

![Zigbee2MQTT at 5:29 PM with the door open: battery 100%, last seen 3 hours ago, still online](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Zigbee2MQTT%20-%20Door%20Laundry%20Still%20Online.png)

## More Than One Bridge

If you run two or more Zigbee2MQTT bridges, each with its own coordinator, Device Sentinel finds them all with nothing to set up. Each bridge gets:

- its own Bridge sensor, named after its MQTT base topic, such as "Bridge: zigbee2mqtt-garage"
- its own card on the Networks tab, such as "Zigbee2MQTT: zigbee2mqtt-garage", counting the devices behind it
- its own outages and its own pairing window, so pairing on one bridge never hides a fault on the other

A device belongs to the bridge it sits under in Home Assistant, or to the bridge whose device list holds its address. A device that two bridges both claim is given to neither.

Device Sentinel finds a bridge's base topic up to four levels deep, such as `zigbee2mqtt-upstairs` or `home/upstairs/zigbee2mqtt`, and follows a bridge that is renamed or moved to a new topic. A bridge on a deeper topic gets no sensor or card of its own.

A house with one bridge on `zigbee2mqtt` sees no change. `sensor.device_sentinel_bridge_zigbee2mqtt` keeps its name and your automations, and past outages stay where they were.

Support for several bridges was contributed by Reifircax.
