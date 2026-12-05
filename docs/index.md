# ArPI - Modern Home Security System

ArPI is a Raspberry Pi-based home security system designed for modern smart homes with professional-grade security features.

## Project Overview

ArPI upgrades traditional wired alarm systems with a modern, connected control platform
while preserving existing wiring and sensors. It combines local monitoring, secure remote
access, flexible notifications, home automation, and optional Zigbee wireless sensors in
one Raspberry Pi-based system.

### Key Features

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

    - Subscribe recipients to [email, SMS, and voice-call notifications](end_users/notifications.md#subscriptions).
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
- **Testing without hardware?** Try ArPI in
  [simulator mode](end_users/simulator.md).


## What You Need

### Required Components
1. **Existing Security System** - Wired sensors, keypads, and sirens from your current system
2. **Raspberry Pi** - Pi Zero 2 W or Pi 4 (minimum 1GB RAM recommended)
3. **ArPI Interface Board** - Custom adapter board for connecting security system components
4. **MicroSD Card** - Class 10, 16GB+ capacity for reliable storage

### Optional Enhancements  
- **GSM Module** - For SMS/voice notifications without internet (SIM900 compatible)
- **Real-time Clock** - DS1307 module for accurate timekeeping offline
- **UPS with Battery** - Uninterruptible power supply for power outages
- **Wiegand Keypad** - Modern keypad with PIN/RFID/fingerprint support

### System Requirements
- **Network Connection** - Ethernet or WiFi for remote access
- **Power Supply** - 5V 3A adapter with optional battery backup
- **Enclosure** - Weather-resistant housing for outdoor installations



!!! tip "Test the complete system without hardware"
    ## No ArPI Board? No Problem
    Try and configure ArPI without connecting an interface board or physical sensors.
    The built-in simulator provides a graphical terminal interface for testing the complete
    system on a Raspberry Pi:

    - Toggle 15 sensor channels and simulate power failures.
    - Enter PIN commands and present simulated RFID cards.
    - Watch relay, output, and syren states update in real time.
    - Verify areas, zones, notifications, and arming behavior before installation.

    Follow the [simulator setup guide](end_users/simulator.md#enable-simulator-mode) to enable
    the feature, then use the [testing instructions](end_users/simulator.md#test-functionality)
    to run your first scenarios.
