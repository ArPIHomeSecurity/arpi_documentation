# Keypad
<img src="https://img.shields.io/badge/Access-Administrator-red?style=square">

Configure the keypad connected to the ArPI board. The system currently manages one keypad.

## Keypad settings

* **Enabled**: Enables keypad input. When disabled, the system ignores keypad commands and cards.
* **Keypad type**:
    * **WIEGAND**: Preferred for Wiegand 26/34-compatible keypads and readers.
    * **DSC**: Legacy support for DSC keybus keypads. This integration is less stable and does not provide the same feature coverage as Wiegand.

Changes require the monitoring system to be in the **Ready** state.

## Wiegand operation

* Enter a user's 4–12 digit access code to disarm the system.
* Present a registered card to disarm an armed system.
* Press `#1` to arm away.
* Press `#2` to arm stay.

The keypad uses beeps to indicate accepted actions, errors, and arm or alert delays.

!!! Note
    Card registration is available from [My user](users.md#my-user) or the administrator's [Users](users.md) page.

## Related pages

- [Users](users.md#my-user): Manage your own access code and registered Wiegand cards.
- [Areas](areas.md): Configure the protection areas controlled by arm stay and arm away.
- [Connect the Wiegand keypad](../security_engineers/installation-hw.md#connect-wiegand-keypad): Check power and data connections.
