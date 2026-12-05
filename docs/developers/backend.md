The backend system has four major components:

1. **REST API Server** - Flask-based web server providing HTTP REST endpoints for system configuration and status
2. **Monitor Service** - Core monitoring daemon handling hardware I/O, real-time clock, GSM communication, and system state management
3. **MCP Server** - FastMCP interface for communication with AI agents
4. **PostgreSQL Database** - Persistent storage for configurations, user data, alerts, and system logs


## Source code

The source code of the backend system:
 [arpi_server](https://github.com/ArPIHomeSecurity/arpi_server).
It is a sub-module of the arpi_management project:
[arpi_management](https://github.com/ArPIHomeSecurity/arpi_management.git)

You find how to get the source code [here](index.md#getting-the-code)!

## Architecture

```mermaid
erDiagram
  NGINX }|--|{ WEBAPP-SOURCE : "static files"
  NGINX }|--|| SERVER : "REST API"
  NGINX }|--|| MONITOR : SOCKET-IO
  NGINX }|--|| MCP : SSE
  SERVER ||--|| MONITOR : IPC-SOCKET
  SERVER {
    type flask
  }
  MONITOR }|--|| DATABASE : psycopg2
  MONITOR {
    type python-threading
    server socket-io
  }
  MCP {
    type fastmcp
  }
  SERVER }|--|| DATABASE : psycopg2
  DATABASE {
    type postgresql
  }
```

## Port Configuration

| Connection | Development | Production |
|------------|-------------|------------|
| NGINX communication | 8000 | 80, 443 |
| SERVER REST API | 8080 | file socket |
| MONITOR socket-io | 8081 | 8081 |
| MCP server | 7000 | 7000 |
| DATABASE psycopg2 | 5432 | 5432 |

## Preparing the database for development

When you want to run the system on your local machine, prepare the development environment and
review the database settings in `server/.env`.

```bash
# go to the server folder
cd server
# create the virtual environment and install dependencies
task create:environment
# start the database
task start:database
# prepare a configuration
uv run --env-file .env argus-data --delete --create test_with_v3
```

## Starting the backend services in development mode

You can run the backend services in development mode locally with mock adapters.

```bash
# go to the server folder
cd server
# start the database
task start:database
# start the REST API
task start:server

# in another terminal start the monitoring service
task start:monitor

# optionally start the MCP server in a third terminal
task start:mcp
```

The REST API is available at `http://localhost:8080`, the monitor service at
`http://localhost:8081`, and the MCP server at `http://localhost:7000`.

For development access through a reverse proxy, start the local nginx container:

```bash
task start:nginx
```

## Deploying the backend services to Raspberry

```bash
# go to the arpi_management project
pipenv run ./install.py --env install server --prepare --bootstrap --deploy --restart
```

## Starting the backend services in production mode

On the Raspberry PI the backend services can be managed as systemd services.

```bash
sudo systemctl start argus_server
sudo systemctl start argus_mcp
sudo systemctl start argus_monitor
```
