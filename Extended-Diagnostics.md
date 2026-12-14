Own a hub or integration that Device Sentinel doesn't fully support yet? This screen lets you collect the readings that support is built from. Nobody working on Device Sentinel owns one of everything, so your house can make it better for everyone with the same hardware.

Find it under Settings, Devices & services, Device Sentinel, Configure, Extended Diagnostics, or on the dashboard's [Settings page](The-Dashboard#settings). The same switches are on the dashboard's [What's New](The-Dashboard#whats-new) tab, under Contribute my house's data.

## What Turning It On Does

"Enable Extended Diagnostics" turns the whole thing on or off. It's off unless you turn it on. When it's on, Device Sentinel records each device's problem sensors, which integrations update all their devices at once, and the warnings and errors Home Assistant logs, and you can tick hardware under "Hardware to Study" to add its readings too. When it's off, nothing is recorded and no hardware can be ticked. If you had hardware ticked before 0.31.9, it starts on.

None of it raises an alert or changes how Device Sentinel behaves. Nothing is sent anywhere unless you attach the file to an issue yourself.

The hardware list shows only hardware found on your system.

Problem sensors are the "Malfunction" or "Trouble" sensors some integrations give each device, such as Alarm.com's. Device Sentinel records each one's state, and which integrations update every device at the same moment, as a cloud that polls does.

The logged warnings and errors are counted the warnings and errors Home Assistant writes to its log, by integration, by device and by hour. Some integrations, such as Leviton (Decora Wi-Fi), log a failed update and go on showing the device's last state, so the device doesn't show as unavailable. These counts show which devices fail that way and how often. Only the counts are kept, for 14 days, never the message itself, and never the name of one of your automations or scripts: an error from one is counted as "automation" or "script". Counting starts the moment you turn Extended Diagnostics on.

"Response Times" appears where a network that Device Sentinel can time runs: Zigbee2MQTT, ZHA, Z-Wave, Matter, ESPHome, Lutron Caséta, Motion Blinds, Tasmota or Shelly. It keeps the newest 20 commands sent to each network's devices, step by step: when the command was sent, when the network heard it, the states the device reported after it, and how long it took to answer. On a network that is not timed yet, nothing is counted against your devices and nothing shows on their pages; the steps go only into your download, so a network can be checked and then switched on for everyone. It doesn't keep what a command carried, such as a lock's code, or who sent it. See [Response Times](Response-Times#other-networks).

"Matter" also records what each Thread device tells Home Assistant about itself: its role, its parent and how well each hears the other, how often it restarts and why, and how often each of these arrives and how old it is. Each border router's line says its role, whether its Thread network is running, and when its network splits or its address prefix changes. Device Sentinel only listens, so your Thread network carries no extra traffic, and no Thread address or prefix goes into the download. See [Matter](Matter#help-device-sentinel-learn-thread).

"Hub: Aqara" appears where an Aqara hub shares its devices through Matter or HomeKit Device. It records when each Aqara device turns unavailable or comes back, when several report at the same moment, and how long since each last reported. That shows whether Home Assistant can tell when a sensor behind the hub has died.

## How to Send Your Data

1. **Turn on Enable Extended Diagnostics, and tick the hardware** you'd like supported.
2. **Live with it for two days,** so the readings show an ordinary day.
3. **Run a test or two,** and write down the time: take the battery out of a sensor until it shows frozen, unplug a plug for 10 minutes, or unplug your hub for 10 minutes. For Response Times, switch a few devices on and off from Home Assistant, and once from the wall.
4. **Download your diagnostics:** Settings, Devices & services, Device Sentinel, the three-dot menu, "Download diagnostics".
5. **Open an issue** on the [repository](https://github.com/TheThinkingHome/device_sentinel/issues), titled with the hardware, such as "Extended Diagnostics: Z-Wave". Say what you tested and when, and attach the file.

Or do steps 4 and 5 from the dashboard's [What's New](The-Dashboard#whats-new) tab: choose Contribute my house's data, fill in the boxes and press "Download diagnostics and open GitHub".

To stop, untick the hardware, or turn off Enable Extended Diagnostics to stop everything. What was collected is removed at midnight; Response Times is removed at once.

## Your Privacy

The download never holds your email addresses, passwords, home network addresses, Wi-Fi network names or the full MAC address of any device.

"Share Names in Diagnostics" decides whether your device, entity, area and label names are in it. They're shared by default, because names make a problem easier to talk about. Turn it off and each name becomes a placeholder, such as "Device 37". A file called `diagnostics_key.md`, in the `config/device_sentinel` folder, lists each placeholder beside its real name, so you can read your own download. Keep that file to yourself.

## Ask for Hardware That Isn't Listed

Open an issue titled "Extend support for *name*". Say what it is, what Device Sentinel does with its devices today, and what you'd like it to do.
