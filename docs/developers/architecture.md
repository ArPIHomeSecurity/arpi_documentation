<style>
/* Custom styles for architecture page */
.architecture-nav {
    position: fixed;
    bottom: 20px;
    right: 20px;
    z-index: 1000;
    display: flex;
    justify-content: flex-end;
    align-items: center;
}

.nav-button {
    background: #3f51b5;
    color: white !important;
    padding: 10px 20px;
    border: none;
    border-radius: 5px;
    text-decoration: none;
    font-weight: bold;
    box-shadow: 0 2px 5px rgba(0,0,0,0.2);
    transition: background 0.3s ease;
    cursor: pointer;
}

.nav-button:hover {
    background: #ff9800;
    color: white !important;
    text-decoration: none;
}

.fullscreen-btn {
    background: #ff9800;
}

.fullscreen-btn:hover {
    background: #f57c00;
}

.architecture-content {
    margin-top: 20px;
    padding: 20px;
    padding-bottom: 80px;
    min-height: calc(100vh - 120px);
}

.mermaid {
    background: white;
    border: 1px solid #e0e0e0;
    border-radius: 8px;
    padding: 20px;
    margin: 0;
    width: 100% !important;
    max-width: none !important;
    height: auto !important;
}

.mermaid svg {
    width: 100% !important;
    max-width: none !important;
    height: auto !important;
}

@media (max-width: 768px) {
    .architecture-nav {
        bottom: 10px;
        right: 10px;
    }
    
    .architecture-content {
        margin-top: 10px;
        padding-bottom: 120px;
        min-height: auto;
    }
    
}
</style>

<div class="architecture-nav">
    <button class="nav-button fullscreen-btn" onclick="toggleFullscreen()">⛶ Fullscreen</button>
</div>

<div class="architecture-content" id="architectureContent" markdown="1">

The diagrams separate client routing, backend data flow, and hardware and
external integrations. Service bindings differ between development and
production; the table below the backend diagram lists both.

## Client request flow

```mermaid
flowchart LR
    Browser["Web browser"] -->|HTTPS| Nginx["Nginx reverse proxy"]
    Android["Android app"] -->|HTTPS| Nginx
    Nginx -->|Static files| WebApp["Angular app"]
    Nginx -->|/api/| API["REST API"]
    Nginx -->|/socket.io/| Monitor["Monitor"]
    Nginx -->|/mcp| MCP["MCP server"]
```

| Client access | Address |
|---|---|
| Public web application | `https://app.arpi-security.info/` |
| Local device | `https://arpi.local` |
| Remote device | Configured Dynamic DNS hostname |

## Backend services and data

```mermaid
flowchart LR
    API["REST API"] <-->|IPC socket| Monitor["Monitor and Socket.IO"]
    API -->|psycopg2| Database[("PostgreSQL")]
    Monitor -->|psycopg2| Database
```

The backend runs from `/home/arpi/server`; Nginx serves the Angular files from
`/home/arpi/webapplication`. The REST API (`argus_server`) uses Flask; the
monitor (`argus_monitor`) handles system behavior and Socket.IO. The separate
MCP endpoint is provided by FastMCP (`argus_mcp`) and routed by Nginx at `/mcp`.

| Component | Development | Production |
|---|---|---|
| Nginx reverse proxy | HTTPS on port `8000` | HTTP on `80`, HTTPS on `443` |
| REST API (`argus_server`) | TCP `0.0.0.0:8080` | Unix socket `/run/argus/argus_server.sock` |
| Monitor (`argus_monitor`) | TCP `0.0.0.0:8081` | `localhost:8081` |
| MCP (`argus_mcp`) | TCP `0.0.0.0:7000` | Unix socket `/run/argus/argus_mcp.sock` |
| PostgreSQL | Port `5432` | Port `5432` |

## Hardware and external integrations

```mermaid
flowchart TB
    Monitor["Monitor service"] --> GPIO["GPIO"]
    Monitor --> GSM["GSM"]
    Monitor --> RTC["RTC"]
    Monitor -. in-process .-> ZHA["ZHA gateway"]
    ZHA -->|Serial| Coordinator["Zigbee coordinator"]
    Coordinator -->|Zigbee radio| Devices["Zigbee devices"]

    Server["REST API"] -->|Paho MQTT| Broker["MQTT broker"]
    Monitor -->|Paho MQTT| Broker
    Automation["Home automation"] -->|MQTT| Broker
```

The ZHA gateway runs inside the monitor service. Hardware and integration
details:

| Component | Details |
|---|---|
| GPIO | Raspberry Pi; NC/NO sensor inputs; relay, siren, and keypad outputs |
| GSM | SIM900; `/dev/ttyAMA0`; 9600 baud |
| Hardware clock | DS1307; `/dev/i2c-1` |
| Zigbee | Configurable serial coordinator; default `/dev/ttyUSB0` at 115200 baud |
| MQTT | Mosquitto; port `1883`; Paho clients; TLS when configured |
| Certificates | `argus_certbot` renews certificates through Let's Encrypt |
| Dynamic DNS | `argus_dyndns`; supports No-IP, Duck DNS, and DynDNS |

</div>

<script>
function toggleFullscreen() {
    const button = document.querySelector('.fullscreen-btn');
    
    if (!document.fullscreenElement) {
        // Enter fullscreen
        if (document.documentElement.requestFullscreen) {
            document.documentElement.requestFullscreen();
        } else if (document.documentElement.webkitRequestFullscreen) {
            document.documentElement.webkitRequestFullscreen();
        } else if (document.documentElement.msRequestFullscreen) {
            document.documentElement.msRequestFullscreen();
        }
        button.textContent = '✕ Exit Fullscreen';
        document.body.style.overflow = 'auto';
    } else {
        // Exit fullscreen
        if (document.exitFullscreen) {
            document.exitFullscreen();
        } else if (document.webkitExitFullscreen) {
            document.webkitExitFullscreen();
        } else if (document.msExitFullscreen) {
            document.msExitFullscreen();
        }
        button.textContent = '⛶ Fullscreen';
    }
}

// Listen for fullscreen change events
document.addEventListener('fullscreenchange', function() {
    const button = document.querySelector('.fullscreen-btn');
    if (!document.fullscreenElement) {
        button.textContent = '⛶ Fullscreen';
    }
});

// Keyboard shortcuts
document.addEventListener('keydown', function(event) {
    if (event.key === 'F11') {
        event.preventDefault();
        toggleFullscreen();
    }
    if (event.key === 'Escape' && document.fullscreenElement) {
        toggleFullscreen();
    }
});
</script>
