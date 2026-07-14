# Appliance Running in an Empty Room

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTwo-Waters%2Fha-blueprint-appliance-running-empty-room-alert%2Fblob%2Fmain%2Fappliance_running_empty_room_alert.yaml)

A Home Assistant automation blueprint by Jay Birkett.

Runs configurable alert actions when an appliance has remained active and its room has remained empty for their independently configured durations.
The automation listens for either timer to become satisfied, then verifies both conditions. This means it still alerts if the room becomes empty after the appliance has already been running for a long time. It pairs naturally with the Power-Based Appliance Activity blueprint.

## Requirements

- Home Assistant 2024.10.0 or newer

## Installation

Click the import badge above, or import manually:

**Settings → Automations & Scenes → Blueprints → Import Blueprint** and paste:

```
https://github.com/Two-Waters/ha-blueprint-appliance-running-empty-room-alert/blob/main/appliance_running_empty_room_alert.yaml
```

Alternatively, copy `appliance_running_empty_room_alert.yaml` into `config/blueprints/automation/two_waters/`.

## Inputs

| Input | Description | Default |
|---|---|---|
| Appliance activity helper | input_boolean that is on while the appliance is considered active. | **required** |
| Minimum running time | The appliance must have remained active for at least this long. | 15 |
| Room occupancy sensor | Presence, occupancy or motion sensor for the appliance's room. | **required** |
| Minimum empty time | The room must have continuously reported empty for this long. | 10 |
| Alert actions | Notifications or other actions to run when both timers are satisfied. | **required** |

## License

MIT — see [LICENSE](LICENSE).
