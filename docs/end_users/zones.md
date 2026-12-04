# Zones
<img src="https://img.shields.io/badge/Access-User-orange?style=square">

Zones define how assigned sensors react in each system state. Areas define which sensors are armed together; zones define when those sensors alert.

Every sensor must belong to one zone.

## Zone list

Each zone shows its delay settings and assigned sensors. Administrators can reorder zones by dragging their cards; this changes only the display order.

Sensors can be moved to another zone from the zone list or from the sensor edit page. Dragging requires the **Ready** state and at least two zones.

## Edit zone

<img src="https://img.shields.io/badge/Access-Administrator-red?style=square">

* **Name**: Required name, up to 32 characters.
* **Description**: Required description, up to 128 characters.

For **Disarmed**, **Armed away**, and **Armed stay**, enable **Alert** when sensors in that state should create an alert.

* **Arm delay**: Time after arming before the zone starts monitoring. Use it as an exit delay.
* **Alert delay**: Time after sensor activation before the alert starts. Use it as an entry delay.

All delays are in seconds. A delay of `0` is immediate; disabling alerting removes the delay for that state.

### Zone setup presets

When creating a zone, select a preset or customize the values:

* **Tamper**: Immediate alerts in all states for tamper or sabotage sensors.
* **Instant**: Immediate alerts while armed away or armed stay; no alert while disarmed.
* **Delayed**: Initial 30-second arm and alert delays for away and stay; customize as needed.

Configuration changes require the monitoring system to be in the **Ready** state.

## Delete a zone

A zone can be deleted only when it has no assigned sensors and the system is **Ready**. Move or delete its sensors first.

## Related pages

- [Sensors](sensors.md): Move sensors between zones or change their zone assignment.
- [Areas](areas.md): Configure the area that determines which sensors are armed together.
