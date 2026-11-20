# ZHA

Device Sentinel watches your ZHA devices with nothing to set up, and when your coordinator stops, it names the coordinator instead of sending an alert for each device behind it.

## One Alert When the Coordinator Stops

If the coordinator loses power, crashes or is unplugged, you get one line naming it and counting the devices behind it ([The Problem List](The-Problem-List)). A "Bridge: ZHA" sensor shows whether it is running.

## A Second Opinion

ZHA marks a silent device unavailable after its own timeout: 6 hours for a battery device and 2 hours for a mains device, unless you change them. Device Sentinel usually finds a dead sensor much sooner. Beside a frozen device, Device Sentinel says what ZHA thinks, such as "ZHA reads it as available and last heard from it 3 minutes ago."

## Your Repairs Are Recognized

A device you reconfigure in ZHA, or one that joins while pairing is open, is treated as your fix, so the long gap isn't learned as normal. For a fix ZHA can't see, such as pulling a battery or power-cycling a bulb, use [Maintenance Mode](Maintenance-Mode).
