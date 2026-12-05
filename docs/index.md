# ArPI - Modern Home Security System

ArPI is a Raspberry Pi-based home security system designed for modern smart homes with professional-grade security features.

## Project Overview

ArPI transforms traditional security systems by replacing outdated control panels with a modern,
connected solution while preserving existing wiring and sensors.

### Key Features

- ✅ **Flexible Arming** - Arm the complete system or individual
  [areas](end_users/areas.md), with separate away and stay behavior
- ✅ **Wired and Zigbee Sensors** - Reuse existing security wiring or connect supported
  Zigbee devices through configurable [sensor bindings](end_users/sensors.md#binding)
- ✅ **Configurable Detection** - Use presets or custom monitoring periods and thresholds
  to balance responsiveness and reliability in the
  [sensor configuration](end_users/sensors.md#sensitivity)
- ✅ **Entry, Exit, and Alert Delays** - Define sensor behavior for every system state
  with flexible [zones](end_users/zones.md)
- ✅ **Secure User Management** - Assign user or administrator roles, access codes,
  Wiegand cards, SSH keys, and individual MCP tokens from the
  [Users page](end_users/users.md)
- ✅ **Remote Access** - Use the responsive web interface from a local network or
  securely through a configured [Dynamic DNS hostname](end_users/network.md#dynamic-dns)
- ✅ **Smart Notifications** - Subscribe email, SMS, and voice-call recipients to
  alarms, power outages, and network connectivity events in
  [Notifications](end_users/notifications.md#subscriptions)
- ✅ **SMS Commands** - Arm away, arm stay, or disarm by SMS, with optional phone-number
  and access-code checks in [Notifications](end_users/notifications.md#sms-commands)
- ✅ **Programmable Outputs** - Control external devices with area, system, or manual
  button triggers, delays, and automatic durations on the
  [Outputs page](end_users/outputs.md)
- ✅ **GSM Communication** - Send SMS messages and voice calls without depending on an
  internet connection through the [GSM configuration](end_users/notifications.md#gsm)
- ✅ **Home Automation** - Publish system state and control ArPI through the internal or
  external [MQTT broker](end_users/network.md#mqtt)
- ✅ **AI and MCP Integration** - Connect compatible MCP clients with permission-scoped
  bearer tokens through the [MCP interface](end_users/network.md#mcp-access)
- ✅ **Wiegand Keypad Support** - Arm or disarm with PIN codes and registered RFID cards
  through a supported [keypad](end_users/keypad.md#wiegand-operation)
- ✅ **Power and Time Monitoring** - Detect power outages and keep accurate time with
  [NTP and an optional RTC](end_users/clock.md)
- ✅ **Event History** - Review and filter arm, disarm, and alert events with sensor
  timelines in [Events](end_users/events.md)
- ✅ **Responsive Design** - Use the multi-language web interface on desktop or mobile,
  with dark-mode support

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
