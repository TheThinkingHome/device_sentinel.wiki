Let your automations fix a problem for you. Device Sentinel fires an event when a device breaks, when it recovers, when a broker, bridge, Wi-Fi network or integration goes down, and when a Daily Brief is sent. An automation can power-cycle a frozen sensor the moment it freezes, without checking sensor states each minute.

The events come with the [Problem List](The-Problem-List): a device that drops off for a few seconds and comes straight back fires nothing, and a device with two problems fires one event carrying both.

## Device Events

### `device_sentinel_fault`

Fires when a device lands on the Problem List, and again when a new problem joins it.

| Field | What it is |
|---|---|
| `device_id` | The device's ID in Home Assistant. Use this one: it survives a rename. |
| `name`, `area` | The device's name and area. |
| `kinds` | Each problem, worst first. |
| `since` | When the worst problem began. |
| `renewed` | True if it fires again because you unticked an acknowledged problem. |
| `battery_level`, `battery_type` | With a battery problem, such as `2× CR2032`. |
| `signal_value` | With a signal problem. |

The kinds, worst first: `unavailable`, `frozen`, `unknown`, `never_reported`, `low_battery`, `falling_battery`, `short_drop_outs`, `railed_signal`.

`short_drop_outs` fires for each device that has short drop-outs, though one device with them is in the Daily Brief and not on the Problem List. Your phone isn't alerted for one device, so use this event if you want to be.

### `device_sentinel_recovered`

Fires when the worst problem clears. It carries `device_id`, `name` and `area`, plus `kind` (the problem that cleared), `down_for` (in seconds) and `resolved_by` (`self`, `intervention` or `unknown`). A sensor that comes back with a low battery fires a recovery for `unavailable` and stays on the list for its battery.

### `device_sentinel_acknowledged`

Fires when you tick a problem on the Problem List. Unticking fires the fault again, with `renewed: true`.

### `device_sentinel_withdrawn`

Fires when a problem leaves the list because the device is no longer watched: excluded, [muted](Exclusions-and-Muting), set aside or removed. It also fires with the reason `hub_down` when a device behind a Tado or Lightwave hub goes under the hub's own outage, or comes back within 30 minutes of the hub, and with the reason `gap_grew` when a device listed as not reporting leaves the list because its usual wait grew past its silence. It closes a fault, but it isn't a recovery.

## Outage Events

### `device_sentinel_upstream_down` and `device_sentinel_upstream_restored`

One event for a broker, bridge, [Wi-Fi](WiFi) network or integration going down, instead of seventy device faults, and one when it comes back. Both carry `kind` (`broker`, `bridge`, `wifi` or `integration`), `name`, `since`, `devices` (how many sit behind it) and, since 0.31.11, `device_ids`: the devices behind it, so an automation can act on each one. A device behind an outage gets no fault event of its own, so this list is the only way to know which devices it covers. The restored event names the same devices as its down, and adds `for_seconds`.

## Daily Brief Event

### `device_sentinel_brief_sent`

Fires each time a [Daily Brief](The-Daily-Brief) is sent, on its schedule or from Send Brief on the dashboard. It never carries the brief's text.

| Field | What it is |
|---|---|
| `on_demand` | True if someone pressed Send Brief. |
| `from`, `to` | The hours the brief covers. |
| `targets` | How many targets it was sent to. |
| `sent` | How many took it. |

## Response Event

### `device_sentinel_response`

Fires when a command to a Zigbee2MQTT device ends: answered, not answered, or replaced by a newer command. One event per device the command went to, so turning on five lights fires five. See [Response Times](Response-Times) for what is timed.

| Field | What it is |
|---|---|
| `context_id` | The command's context, shared by every event from the same command. |
| `device_id`, `entity_id`, `integration` | The device and the entity the command went to. |
| `service` | The command, such as `light.turn_on` or `cover.close_cover`. |
| `sent` | When Home Assistant sent it. |
| `set_message` | When Zigbee2MQTT received it from Home Assistant, or null. |
| `reported` | When the device reported the value asked for, or null. |
| `gave_up` | When Device Sentinel stopped waiting, or null. |
| `outcome` | `confirmed`, `no_response` or `superseded`. |
| `usual_ms` | The device's normal time in milliseconds, or null while it is learning. |
| `upstream_down` | The broker, bridge or network that was down, or null. |
| `clock_stepped` | True if Home Assistant's clock was changed while it waited. |

The times are local, to the microsecond, so you can work out any span you want: `reported` minus `sent` is the whole time, and `reported` minus `set_message` is the network's part. A command that changes nothing fires no event. Unlike the other events, this one also fires in the first minutes after a restart. Home Assistant's history keeps these events, about a thousand a day on a busy house. To leave them out, list `device_sentinel_response` under `exclude: event_types:` in the recorder's settings in `configuration.yaml`.

## When Nothing Fires

- **Right after a restart.** A problem still true once the house has finished reporting is announced then, once. A brief sent still fires its event.
- **Device faults during an outage.** The outage events stand for them.
- **Quiet Hours don't apply.** They silence your phone, not your automations.

## Tips

Match `device_id` in the trigger, and check the problem in a condition, since `kinds` is a list:

```yaml
condition:
  - condition: template
    value_template: "{{ 'unavailable' in trigger.event.data.kinds }}"
```

## Example: Power-Cycle a Frozen Sensor

This automation watches three presence sensors. When one is reported frozen or unavailable, it switches off the plug that powers it, waits ten seconds and switches it back on. If the sensor hasn't recovered within fifteen minutes, a notification names the room.

![An automation that power-cycles a frozen presence sensor and waits for the recovery event](https://raw.githubusercontent.com/TheThinkingHome/device_sentinel/main/docs/images/Event%20Automation%20Example.png)
