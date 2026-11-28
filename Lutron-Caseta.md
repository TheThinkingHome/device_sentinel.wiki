Lutron tells Home Assistant whether its hub is connected, and almost nothing about each light, shade or Pico remote. So Device Sentinel watches the hub, with nothing to set up, and a light nobody switches on is never called a fault.

## What You Get

- **A hub that goes down is one problem.** Within about two minutes you get one line on [the Problem List](The-Problem-List), "Hub down", with the number of devices it controls.
- **Lights and Picos are never reported frozen,** no matter how long they stay quiet. A Pico press shows as Last seen on the remote's page.
- **Muting the hub mutes its devices** ([Exclusions and Muting](Exclusions-and-Muting)).

Each device's page says "Judged by its hub".

## What It Can't Tell You

A single light, switch or plug that loses power while the hub stays up can't be seen. The hub itself doesn't know: a dimmer with its power cut goes on taking commands, Home Assistant shows the light following them, and the Lutron app shows each change as done. Nothing reaches Home Assistant, so Device Sentinel has nothing to read.

A Pico that stops working isn't seen either. It shows only when someone presses it.
