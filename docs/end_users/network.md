# Network
<img src="https://img.shields.io/badge/Access-Administrator-red?style=square">

Configure remote web access, terminal access, MQTT, and MCP connectivity.

## Remote web access

ArPI is normally installed behind a router or firewall. For remote HTTPS access, forward port **443** to the ArPI system. Port **80** is used for the Let's Encrypt certificate challenge and can redirect HTTP requests to HTTPS.

## Dynamic DNS

Dynamic DNS keeps a hostname pointed to the system when its public IP address changes. Configure:

* **Provider**: No-IP, DynDNS, or Duck DNS.
* **Hostname**: Public hostname used to reach the system.
* **Username** and **Password**: Dynamic DNS provider credentials.
* **Certbot email**: Contact address used for certificate management.
* **Restrict access to host**: Accepts web requests only through the configured hostname.

!!! Note
    Using the public hostname inside the local network requires NAT loopback, local DNS, or a matching entry in the client device's hosts file.

## Terminal access

* **Enable SSH connection**: Enables or disables the SSH server.
* **Restrict SSH connection to local network**: Prevents SSH access from outside the local network.
* **Enable SSH password authentication**: Allows password login. Disable it to require an installed SSH key.

!!! Warning
    Keep password authentication disabled when possible, especially if SSH is reachable remotely.

SSH keys are managed in [Users](users.md#ssh-keys).

## MQTT

When supported by the installed backend, MQTT publishes ArPI state to an internal or external broker.

* **Internal broker**: Displays separate system-managed credentials for read-only clients and clients that can also control the system.
* **External broker**: Configure the hostname, port, username, password, TLS, and TLS validation behavior.
* **Allow insecure TLS connection**: Disables hostname verification only; use it only when required by the certificate setup.

Disabling MQTT keeps the saved configuration but stops publishing.

## MCP access

The MCP panel provides client configuration for local access through `https://arpi.local/mcp` and remote access through the configured Dynamic DNS hostname.

An MCP client authenticates with a user bearer token:

```text
Authorization: Bearer <token>
```

Generate the token from the user's configuration. Keep the token private; it grants API access with that user's permissions.

## Related pages

- [Users](users.md): Manage SSH keys and generate MCP access tokens.
- [Notifications](notifications.md): Subscribe to local-network and internet connectivity events.
- [System logs](../security_engineers/system_logs.md): Inspect network-service errors and connection issues.
