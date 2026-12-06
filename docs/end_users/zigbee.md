# Zigbee
<img src="https://img.shields.io/badge/Access-Administrator-red?style=square">

It lists the Zigbee devices detected by the system when Zigbee is supported by the current location.

## Device information

Each device card shows:

* **Name**: The configured name, or the IEEE address if no name is set.
* **IEEE Address**: The device's unique Zigbee identifier.
* **Network Address**: The current short address on the Zigbee network.
* **Model**: The manufacturer and model, when provided by the device.
* **Sensor Type**: The binary sensor types exposed by the device.
* **Sensors**: Sensors configured to use this device. Select the view button
  beside a sensor to open its configuration.
* **Battery**: The reported battery level, when available.
* **Link Quality**: The reported Zigbee link quality (LQI), when available.
* **Last Seen**: When the system last received information from the device.

Some device information may be unavailable and is shown as `-`. Low battery,
weak link quality, or a device that has not been seen recently is highlighted.

## Add a Zigbee device

<img src="https://img.shields.io/badge/Access-Administrator-red?style=square">

The system must be in the **Ready** state to start pairing. Select the add
device button, then put the Zigbee device into pairing mode while the
60-second pairing window is active. The device appears in the list after it
joins the network.

Pairing is available only when Zigbee is supported and the system is not
already pairing.

## Rename a device

Administrators can select the edit button on a device card to change its
display name. Save the change while the system is in the **Ready** or
**Invalid configuration** state. If no name is set, the IEEE address remains
the name shown in the list.

## Delete a device

Administrators can delete a device only when it has no configured sensors and
the system is in the **Ready** or **Invalid configuration** state. Select the
delete button and confirm. To remove a device that is in use, first edit or
delete its linked sensors.

## Related pages

- [Sensors](sensors.md): Configure sensors, including sensors that use a
  Zigbee device.
