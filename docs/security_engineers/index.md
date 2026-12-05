# Security engineer guide

This section covers installation, maintenance, and recovery of an ArPI Home
Security system.

## Install a system

1. Follow the [software installation guide](installation-sw.md) to flash and
   prepare the device.
2. Follow the [hardware installation guide](installation-hw.md) to connect
   the interface board, power, keypad, and external modules.
3. Follow the [sensor installation guide](installation-sensors.md) to select
   the wiring method and EOL configuration for each board version.

## Maintain a deployed system

* [Update the backend](update-backend.md) to install the latest backend and
  web application releases.
* Use the [Argus command-line tools](argus-commands.md) for hardware tests,
  database management, SSH configuration, user recovery, and system status.
* Review [system logs](system_logs.md) when diagnosing services and
  integrations.

## Recover access

* [Restore access](restore_access.md) when no administrator device is
  available.
* [Generate a hash](generate_hash.md) when inspecting or updating stored
  credentials.
* Use [SSH access](ssh.md) for direct device maintenance.
* [Reset the database](reset_database.md) only when intentionally replacing
  the system's configuration and event data.

!!! warning
    Database reset and user recovery operations change the installed system.
    Back up important configuration and verify the affected users or data
    before running them.
