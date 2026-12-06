# Project Overview

ArPI combines local monitoring, secure remote access, flexible notifications,
home automation, and optional Zigbee wireless sensors in one Raspberry
Pi-based system.

## Key Features

<div class="grid cards single-column" markdown>

-   :material-shield-home: **Security and monitoring**

    ---

    - Arm the full system or individual [areas](end_users/areas.md).
    - Connect wired and Zigbee devices through
      [sensor bindings](end_users/sensors.md#binding).
    - Fine-tune [detection sensitivity](end_users/sensors.md#sensitivity).
    - Configure entry, exit, and alert behavior with [zones](end_users/zones.md).
    - Monitor alarms with filterable [event timelines](end_users/events.md).

-   :material-account-key: **Access and control**

    ---

    - Manage roles, access codes, RFID cards, and SSH keys in
      [Users](end_users/users.md).
    - Arm and disarm with a supported
      [Wiegand keypad](end_users/keypad.md#wiegand-operation).
    - Access ArPI locally or remotely through a
      [Dynamic DNS hostname](end_users/network.md#dynamic-dns).
    - Control external devices with configurable
      [outputs](end_users/outputs.md).
    - Use the responsive, multi-language interface with dark-mode support.

-   :material-connection: **Connectivity and automation**

    ---

    - Publish state and control ArPI through an internal or external
      [MQTT broker](end_users/network.md#mqtt).
    - Connect permission-scoped AI clients through the
      [MCP interface](end_users/network.md#mcp-access).
    - Protect API access with individual MCP bearer tokens.
    - Integrate ArPI with compatible home-automation platforms.

-   :material-bell-ring: **Notifications and reliability**

    ---

    - Subscribe recipients to
      [email, SMS, and voice-call notifications](end_users/notifications.md#subscriptions).
    - Send GSM alerts without an internet connection using the
      [GSM configuration](end_users/notifications.md#gsm).
    - Arm and disarm securely with [SMS commands](end_users/notifications.md#sms-commands).
    - Detect outages and track [NTP and hardware time](end_users/clock.md).

</div>

## Explore the Documentation

- **New to ArPI?** Start with [Getting started](end_users/getting_started.md).
- **Installing or maintaining a system?** See the
  [security engineer guides](security_engineers/index.md).
- **Building integrations?** Review the
  [developer documentation](developers/index.md).
- **Testing without hardware?** Try [simulator mode](end_users/simulator.md).

!!! tip "Test the complete system without hardware"
    The built-in simulator lets you configure and test ArPI on a Raspberry Pi
    without an interface board or physical sensors:

    - Toggle 15 sensor channels and simulate power failures.
    - Enter PIN commands and present simulated RFID cards.
    - Watch relay, output, and syren states update in real time.
    - Verify areas, zones, notifications, and arming behavior before installation.

    Follow the [simulator setup guide](end_users/simulator.md#enable-simulator-mode)
    and [testing instructions](end_users/simulator.md#test-functionality).
