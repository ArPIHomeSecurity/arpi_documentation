
Currently the services generate logs only to the standard output. In local development mode you can see all the logs on
the screen. The deployed services are executed with [`systemd`](https://systemd.io/).


## Backend 

The backend components send logs through module-specific loggers.
You can change the monitor logging levels in `server/src/utils/constants.py`.

```python
LOGGING_MODULES = [
    (LOG_SERVICE, INFO),
    (LOG_MONITOR, INFO),
    (LOG_IPC, INFO),
    (LOG_ALERT, INFO),
    (LOG_SOCKETIO, INFO),
    (LOG_NOTIFIER, INFO),
    (LOG_ADSENSOR, INFO),
    (LOG_ADRELAYS, INFO),
    (LOG_ADGSM, INFO),
    (LOG_ADKEYPAD, INFO),
    (LOG_SECCON, INFO),
    (LOG_SC_CERTBOT, INFO),
    (LOG_SC_DYNDNS, INFO),
    (LOG_SC_ACCESS, INFO),
    (LOG_CLOCK, INFO),
]
```

By default everything is configured to send only the `INFO` messages. If you want to get more detailed logging of a
component change it to `DEBUG` level.

The custom `TRACE` level provides even more detail for in-depth troubleshooting.

!!! warning
    `DEBUG` logs can be verbose depending on the component. `TRACE` logs are
    significantly more verbose and should be enabled only while investigating
    a specific issue.


## Server

The server component is a simple Flask application. It uses the default Flask logger. In local development mode the
default log level is `DEBUG`. In the deployed service the default log level is `INFO` and you can change it in the
systemd service file (/etc/systemd/system/argus_server.service).

## Development

All services write to standard output, so start each backend component in its own
terminal to inspect its logs:

```bash
task start:server
task start:monitor
task start:mcp
```

## Deployed services

Use `journalctl` to inspect each systemd service:

```bash
sudo journalctl -fu argus_server
sudo journalctl -fu argus_monitor
sudo journalctl -fu argus_mcp
```
