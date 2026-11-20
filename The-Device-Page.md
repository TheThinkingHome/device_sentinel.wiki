# The Device Page

Device Sentinel has its own page in Home Assistant, with the Maintenance Mode button and sensors you can put on your dashboards or use in automations. Open it from Settings, Devices & services, Device Sentinel.

![Device Sentinel's device page in Home Assistant](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Device%20Page%20Full.png)

## Buttons

- **"Maintenance Mode":** press it before you work on a device ([Maintenance Mode](Maintenance-Mode)).
- **"Regenerate Reports":** brings the Daily Brief up to date at once, after a fix.

## Sensors for Your Dashboards

- **[Problem List](The-Problem-List):** the to-do list of what is wrong.
- **Status:** "Watching", or "Learning" until the first device has learned how often it reports, or "Problem" if Device Sentinel's own storage needs attention.
- **Device: Frozen, Battery: Low, Battery: Falling, Signal: Rails, Signal: Weak:** how many devices have each problem. They're switched off at install; turn on the ones you want.
- **Devices: Watched and Devices: Learned:** how many devices are watched, and how many have learned how often they report.

## Bridge, Broker and Wi-Fi Sensors

These show whether the things your devices depend on are running:

- **Bridge: Zigbee2MQTT:** "running", "binding" while pairing is open, "down" or "unknown".
- **Bridge: ZHA:** "running", "down" or "unknown".
- **Bridge: WiFi:** "running", or "down" during a Wi-Fi outage, once you set up [Wi-Fi](WiFi) watching.
- **Broker: MQTT:** "running", "down" or "unknown".

"Unknown" usually means nothing has been heard yet, just after a restart.
