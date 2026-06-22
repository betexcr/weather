# Weather MCP Server

An MCP (Model Context Protocol) server that exposes US weather data from the [National Weather Service API](https://www.weather.gov/documentation/services-web-api).

## Tools

| Tool | Description |
|------|-------------|
| `get_alerts` | Returns active weather alerts for a US state (two-letter code, e.g. `CA`, `NY`). |
| `get_forecast` | Returns a multi-period forecast for a location given latitude and longitude. |

## Requirements

- Python 3.12+
- [uv](https://docs.astral.sh/uv/) (recommended)

## Setup

```bash
uv sync
```

## Run

The server uses stdio transport and is meant to be launched by an MCP client:

```bash
uv run weather.py
```

## Usage with the MCP client

From the `mcp-client` directory:

```bash
uv run client.py ../weather/weather.py
```

Then ask natural-language questions such as:

- "What are the active weather alerts in Texas?"
- "What's the forecast for San Francisco?" (latitude 37.7749, longitude -122.4194)

## Notes

- Data is sourced from `api.weather.gov` and is limited to US locations.
- No API key is required for the NWS API, but a `User-Agent` header is sent with each request.
