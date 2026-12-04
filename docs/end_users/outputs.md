# Outputs
<img src="https://img.shields.io/badge/Access-User-orange?style=square">

Outputs control board relays or open-collector outputs. Use them to control external devices such as lighting, locks, or other automation equipment.

The `GO-/+` output is reserved for the system syren. Other outputs use `R0`, `R1`, and `O0` to `O4`.

## Output list

The output list shows each output’s channel, trigger, state, delay, duration, and enabled status. Administrators can reorder outputs by dragging their cards; this changes only the display order.

## Edit output

<img src="https://img.shields.io/badge/Access-Administrator-red?style=square">

* **Name**: Required name, up to 16 characters.
* **Description**: Required description of the connected device or purpose.
* **Channel**: Board output terminal. Select **Disconnected** to keep the configuration without controlling a terminal.
* **Trigger**:
    * **Area**: Follows the selected area’s armed state.
    * **System**: Follows the whole system’s armed state.
    * **Button**: Adds a manual control button to the main page when enabled.
* **Delay**: Seconds before the output changes away from its default state.
* **Duration**: Available for Button triggers. `0` keeps the output triggered until toggled off; a positive value returns it to the default state automatically.
* **Enabled**: Disabled outputs do not react to their trigger.
* **Active default**: The output’s resting state. A trigger inverts this state, so check this only when the connected device should be active while idle.

Area and System outputs follow their source until it is disarmed. Button outputs appear on the main page and can also be protected by the **Long press** app preference.

Configuration changes require the monitoring system to be in the **Ready** state.

## Delete an output

An administrator can delete an output while the system is in the **Ready** state.

## Related pages

- [Areas](areas.md): Configure an area for an Area-triggered output.
- [Syren](syren.md): Configure the reserved system syren connected to `GO-/+`.
