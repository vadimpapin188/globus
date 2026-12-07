# Globus Weather API

Read-only REST interface for the live Globus Weather Firebase Realtime Database.

## Base URL

`https://globus-weather-default-rtdb.firebaseio.com`

## Endpoints

All endpoints are **GET-only** and return JSON.

| Method | Path | Description |
|---|---|---|
| GET | `/weather.json` | Current observation |
| GET | `/history.json` | Historical observations |

### Current observation

`GET https://globus-weather-default-rtdb.firebaseio.com/weather.json`

Observed fields:
- `city` — station city
- `temp` — temperature in °C (number)
- `condition` — condition text; may contain extra text such as humidity

### History

`GET https://globus-weather-default-rtdb.firebaseio.com/history.json`

The response is an object keyed by Firebase record IDs. Each value may contain:
- `temp` — temperature in °C
- `time` — station-provided time string
- `timestamp` — Unix timestamp in milliseconds

Sort history by numeric `timestamp` on the client before calculating trends. The current dataset may be small or incomplete; report the number of records actually returned.

## Read-only contract

This API intentionally exposes only GET requests. Do not use or document POST, PUT, PATCH, DELETE, Firebase writes, or administrative mutations. No weather observation can be added, edited, or deleted through this interface.

## Analytics guidance

Clients may calculate min/max/mean temperature, temperature trend, record count, and time-series summaries from the returned history. Clearly distinguish historical observations from forecasts: this data source does not provide a forecast. Do not invent wind, pressure, precipitation, UV, or humidity fields; humidity may only be extracted when explicitly present in the `condition` text.

## Data freshness

The current `weather` object does not expose a verified update timestamp. Do not claim an exact last-updated time unless a future source field explicitly provides one.
