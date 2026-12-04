# Areas
<img src="https://img.shields.io/badge/Access-User-orange?style=square">

Areas group sensors that should share the same arming state. You can arm and disarm an area independently on the main page, allowing part of the installation to remain protected while another part is disarmed.

Every sensor must belong to an area. An area can also be associated with area-triggered outputs.

## Area list

The area list provides an overview of all configured areas. For each area, you can expand the following sections:

* **Sensors**: Shows the sensors assigned to the area.
* **Outputs**: Shows the outputs assigned to the area.

Administrators can rearrange the areas by dragging their cards. This changes the display order in the web application; it does not change how the system monitors the sensors.

## Assign sensors to an area

<img src="https://img.shields.io/badge/Access-Administrator-red?style=square">

Administrators can move a sensor to another area in either of the following ways:

* Drag the sensor to another area on the area list.
* Edit the sensor and select the new area in its configuration.

Moving a sensor by dragging is available only when the monitoring system is in the **Ready** state and at least two areas exist.

## Edit area

<img src="https://img.shields.io/badge/Access-Administrator-red?style=square">

An area has one configurable field:

* **Name**: A required, descriptive name of up to 32 characters.

Use the add button on the area list to create an area. To rename an existing area, open its edit page and save the new name.

Area configuration changes can only be saved while the monitoring system is in the **Ready** state.

## Delete an area

<img src="https://img.shields.io/badge/Access-Administrator-red?style=square">

You can delete an area only when:

* No sensors are assigned to it.
* No outputs are assigned to it.
* The monitoring system is in the **Ready** state.

Move or delete any assigned sensors and outputs before deleting the area.

!!! Note
    An area without sensors cannot be armed.

## Related pages

- [Sensors](sensors.md): Move sensors between areas or change their area assignment.
- [Outputs](outputs.md): Assign area-triggered outputs to an area.
