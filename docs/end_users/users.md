# Users and My user

The **Users** page is available to administrators only. Non-administrators use **My user** to manage their own account.

## My user

<img src="https://img.shields.io/badge/Access-User-orange?style=square">

Open **My user** to manage your own account without accessing other users. You can:

* Update your name and comment.
* Change your access code by entering the old code and a new 4–12 digit code.
* Create or delete your device-registration code.
* Register, enable, disable, or delete your RFID cards.

Your role cannot be changed from this page.

## Edit user

<img src="https://img.shields.io/badge/Access-Administrator-red?style=square">

Administrators use **Users** to add or edit accounts.

* **Name**: Required name, up to 32 characters.
* **Role**: `User` or `Administrator`.
* **New access code**: Required when creating a user; must contain 4–12 digits.
* **Comment**: Optional note for identifying the account.

Administrators can change another user's access code without the previous code. User changes require the monitoring system to be in the **Ready** state.

## Device registration

Generate a device-registration code to connect a new browser or mobile client to an account. Users can manage a code for themselves; administrators can also manage codes for other users. The code can expire after the selected number of hours or days, or remain valid until deleted.

!!! warning
    The registration code is shown only in the dialog. Copy it before closing; otherwise, delete it and generate a new code.

The code is consumed when the device registers successfully.

## Card registration

Users and administrators can register their cards from their own user page. Administrators can also manage cards for another user. With a Wiegand keypad connected:

1. Select **Register card** for the user.
2. Present the RFID card to the keypad during the registration window.

Registered cards can be enabled, disabled, or deleted. Disabled cards cannot disarm the system.

## SSH keys

Administrators can assign one SSH key to an administrator account:

* **Generate**: Creates an RSA or ED25519 key pair. Copy the private key before closing the dialog.
* **Custom**: Installs an existing public SSH key.

SSH must also be enabled in [Network](network.md#terminal-access). The private key is never needed by ArPI after the public key is installed.

## MCP tokens

Administrators can generate an MCP bearer token for an administrator account and copy it into an MCP client. Deleting the token revokes that user's MCP access.

!!! warning
    Treat MCP tokens as passwords. They grant access through the selected user's permissions.

See [MCP access](network.md#mcp-access) for the client connection format.

## Delete a user

<img src="https://img.shields.io/badge/Access-Administrator-red?style=square">

Delete users only while the system is in the **Ready** state. Verify that another administrator account remains available.

## Related pages

- [Keypad](keypad.md): Use access codes and registered cards from a connected Wiegand keypad.
- [Network](network.md): Configure SSH and MCP client access.
- [Notifications](notifications.md): Configure SMS commands that can require a user access code.
