# Sensors
<img src="https://img.shields.io/badge/Access-User-orange?style=square">

Sensors detect events such as opening, motion, tamper, smoke, or water. A sensor must belong to one [area](areas.md) and one [zone](zones.md).

## Sensor list

The sensor list shows each sensor’s status and configuration. Open a sensor to view its details.

Administrators can reorder sensors by dragging their cards. This changes only the display order.

## Edit sensor

<img src="https://img.shields.io/badge/Access-Administrator-red?style=square">

### Binding

A sensor can use one of these sources:

* **Wired**: Select a board input channel. Used channels are unavailable, except where channel doubling is supported. Select **Disconnected** to keep the configuration without monitoring an input.
* **Zigbee**: Select an available Zigbee device and binary-sensor entity. This option is shown only when Zigbee is supported.

### Details and behavior

* **Sensor type**: Selects the sensor icon and category. Some types, such as tamper, use instant sensitivity.
* **Name**: Required name, up to 16 characters.
* **Description**: Optional details for identifying the sensor.
* **Enabled**: Disabled sensors are not used for alerting.
* **Hidden**: Hides the sensor from the main page unless it is alerting.
* **Syren config**: Use the **System setting**, **Loud alarm**, or **Silent alert** behavior.
* **Area**: Selects what is armed together.
* **Zone**: Selects when and after which delay the sensor alerts.

For wired sensors, V3 boards also require:

* **Channel type**: Basic, Normal, Channel A, or Channel B.
* **Contact type**: Normally Closed (NC) or Normally Open (NO).
* **EOL count**: Single or Double EOL.

See [Installing sensors](../security_engineers/installation-sensors.md) for wiring and EOL configuration.

### Sensitivity

* **System setting**: Uses the global alert sensitivity.
* **Instant alert**: Reacts immediately to a valid sensor activation.
* **Custom**: Set a monitoring period in seconds and the percentage of active readings required within that period to create an alert.

## Calibrate wired sensors

Use the refresh button to reset the reference value of one sensor or all sensors. Keep every affected sensor in its normal, inactive state while the system measures the new reference.

## Delete a sensor

An administrator can delete a sensor while the system is in the **Ready** state. Delete the sensor configuration only when its input or Zigbee entity is no longer needed.

Configuration changes normally require the **Ready** state. Existing sensors can also be edited while the system reports **Invalid configuration**, so the problem can be corrected.

## Related pages

- [Areas](areas.md): Configure which sensors are armed together.
- [Zones](zones.md): Configure when assigned sensors alert and which delays apply.
- [Zigbee](zigbee.md): View paired Zigbee devices and their linked sensors.
- [Installing sensors](../security_engineers/installation-sensors.md): Check wiring, channel doubling, and EOL requirements.
