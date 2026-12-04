# Clock
<img src="https://img.shields.io/badge/Access-Administrator-red?style=square">

View the system's time sources and service uptimes, or correct the date, time, and timezone manually.

## Time sources

* **Timezone**: Timezone configured on ArPI.
* **Network time**: Current time obtained from an NTP server. It is shown as unavailable when the system cannot reach network time.
* **System time**: Current operating-system time, including the UTC offset.
* **Hardware time**: Time reported by the real-time clock (RTC), displayed in UTC.

The hardware clock keeps time when the system is powered off. It is useful when network time is unavailable.

## Manual settings

Select a **New date time** and timezone, then save. The change requires the monitoring system to be in the **Ready** state.

!!! Warning
    Use manual time changes only when automatic network time is unavailable or incorrect. Accurate time is important for event history, notifications, and diagnostic logs.

## Uptime

* **System**: Operating-system uptime.
* **Server**: ArPI backend API service uptime.
* **Monitor**: Core monitoring-service uptime.
* **Nginx**: Web-server uptime.

A missing value means that the service status could not be read.

## Related pages

- [Network](network.md): Configure connectivity required for network time and remote access.
- [System logs](../security_engineers/system_logs.md): Investigate time synchronization or service-start issues.
