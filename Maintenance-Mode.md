Press Maintenance Mode before you change a battery, re-pair a device or work on your hardware. It tells Device Sentinel the long silence was you, not a fault, so it doesn't learn to wait longer for that device next time.

## Use It

1. Press "Start Maintenance Mode" at the top of [the dashboard](The-Dashboard), or "Maintenance Mode" on [The Device Page](The-Device-Page).
2. Swap the battery, press the wake button or re-pair the device.
3. Press it again when you're done, or let it end by itself.

It lasts 10 minutes, or what you set in "Maintenance Window in Minutes" on the [Advanced](Advanced) screen (5 to 60). The "Maintenance: ends" sensor shows when it closes.

A device that fails while Maintenance Mode is on is still reported. One that drops out for a moment and comes back, as when you move a plug, isn't counted as a [short drop-out](Signal-Strength).

## When You Don't Need It

Some repairs are recognised without it: re-pairing a device while Zigbee2MQTT's "Permit join" is open, or reconfiguring one in ZHA. For Z-Wave and Matter, and for any battery swap, use Maintenance Mode.
