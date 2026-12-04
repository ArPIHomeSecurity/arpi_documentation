# Notifications
<img src="https://img.shields.io/badge/Access-Administrator-red?style=square">

Configure email, SMS, and voice-call notifications. Each recipient can be subscribed independently to the supported events.

## Email (SMTP)

Configure the SMTP hostname, port, username, password, and up to two email addresses.

* **SMTP enabled**: Activates email delivery without changing event subscriptions.
* **Send test email**: Sends a test message to the configured addresses.

Save changes before testing. The test button is available only while the system is in the **Ready** state.

## GSM

Configure the SIM PIN and up to two destination phone numbers.

* **GSM enabled**: Activates SMS and voice-call delivery without changing event subscriptions.
* **Send test SMS**: Checks SMS delivery to the configured numbers.
* **Test call**: Checks voice-call delivery.
* **SMS messages**: Displays messages stored on the GSM modem and allows individual or bulk deletion.

## SMS commands

When available, the **SMS action** section allows the system to receive control commands by SMS.

* **SMS action enabled**: Enables incoming command processing.
* **Check phone number**: Accepts commands only from the configured phone numbers.
* **Access code required**: Requires a valid user access code before the command.
* **Commands are case sensitive**: Controls command matching.

The command text can be configured for **Arm away**, **Arm stay**, and **Disarm**. If an access code is required, send the access code first, followed by the command.

!!! warning
    Enable phone-number checking and access-code protection unless the SMS command interface is intentionally open.

## Subscriptions

For each email address, phone number, or call destination, select the events that should generate notifications:

* Alert started or stopped
* Power outage started or restored
* Local network issue started or restored
* Internet issue started or restored

Disabling SMTP or GSM pauses its delivery channel but preserves the selected subscriptions.

## Location

When available, configure the system location and contact details. The location name is included in email notifications.

## Related pages

- [Syren](syren.md): Configure the local audible alarm independently from remote notifications.
- [Network](network.md): Configure the network monitored by connectivity notifications.
- [Users](users.md): Manage the access codes used by protected SMS commands.
