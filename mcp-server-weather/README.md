# Weather MCP Server

A Model Context Protocol (MCP) server that provides weather forecasts and alerts using the National Weather Service API.

## Features

- **Get Weather Alerts**: Retrieve active weather alerts for any US state
- **Get Forecast**: Get detailed weather forecast for specific coordinates

## Setup

### 1. Create Virtual Environment

```bash
cd /Users/apil/Documents/mcp_server/weather
python3 -m venv .venv
```

### 2. Install Dependencies

```bash
source .venv/bin/activate
pip install --upgrade pip
pip install httpx "mcp[cli]>=1.19.0"
```

## Running the Server

### Direct Execution (stdio transport)

The server runs on stdio transport by default, which is the standard way to run MCP servers:

```bash
# Activate venv first
source .venv/bin/activate

# Run the server
python weather.py
```

Or use the venv Python directly without activation:

```bash
.venv/bin/python weather.py
```

## MCP Host Configuration

If you're configuring an MCP host (like Claude Desktop) to connect to this server, update your MCP configuration file.

