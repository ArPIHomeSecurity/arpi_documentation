# Syren
<img src="https://img.shields.io/badge/Access-Administrator-red?style=square">

Configure the system-wide sounder mode, timing, and sensor alert sensitivity for the primary syren connected to `GO-/+`.

## Syren volume

This setting controls whether the syren sounds. It does not change the acoustic volume of the connected device.

* **Normal**: Sensor-level settings decide. Sensors set to **System setting** use a loud alert by default.
* **Silent alert**: Uses silent alerts by default, but an individual sensor set to **Loud alarm** can still sound the syren.
* **Loud alarm (forced)**: Forces the syren to sound for alerts, overriding per-sensor silent settings.

Other notifications, such as SMS, email, or MQTT notifications, are not suppressed by a silent syren alert.

## Syren timing

* **Delay**: Time in seconds from the alert start until the syren activates.
* **Duration**: Time in seconds from the alert start until the syren automatically stops. The delay is part of this duration, so it should normally be longer than the configured delay.

A duration of `0` disables automatic stopping; the syren remains on until the alert is stopped or the system is disarmed.

```text
Alert starts    Delay ends        Duration ends
     |             |                    |
     v<-- Delay -->|<-- Syren active -->|
=====+-------------+====================+====> Time (s)
```

## Alert sensitivity (duty-cycle threshold)

Alert sensitivity prevents false alarms from unstable or fluttering sensors. It measures how much of the sensor signal is active during a moving time window.

* **Custom sensitivity**: Replaces immediate triggering with a sliding-window measurement.
* **Monitoring period**: Rolling duration in seconds over which sensor activity is measured.
* **Monitoring threshold**: Minimum active percentage (0–100%) required to start an alert.

> **Formula:**
>
> **Active ratio (%) = (Total active time in window / Window duration) × 100**
>
> An alert starts when the active ratio is **greater than or equal to** the threshold.

### Practical example

With a **10-second** monitoring period and a **40%** threshold:

* A 1-second glitch is 10% active: no alert.
* A sensor active for 5 seconds out of 10 is 50% active: an alert starts.

```text
                |<----- Sliding window (10 s) ----->|

Sensor active                   |--|   |----|   |----|
Sensor inactive  _______________|  |___|    |___|    |
                                (1s)     (2s)     (2s)

Active time: 1 s + 2 s + 2 s = 5 s / 10 s = 50%
Threshold: 40%
Result: 50% >= 40%  ==> Alert starts
```

!!! Note
    Per-sensor sensitivity overrides the global setting when a sensor uses **Instant alert** or **Custom**. See [Edit sensor](sensors.md#edit-sensor).

## Test syren

The **Test** button sounds the syren for 5 seconds. Changes must be saved before they can be tested.

Configuration changes and testing require the monitoring system to be in the **Ready** state.

## Related pages

- [Sensors](sensors.md): Override the system sensitivity or syren behavior for an individual sensor.
- [Notifications](notifications.md): Configure SMS, email, GSM, or other alert notifications.
- [Outputs](outputs.md): Understand why `GO-/+` is reserved for the system syren.
