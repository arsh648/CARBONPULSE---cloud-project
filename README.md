# CarbonPulse

CarbonPulse is a local Windows demo that translates CPU-package power readings into energy and carbon-dioxide-equivalent (CO₂e) metrics. A lightweight Python server serves a live dashboard, optional Electricity Maps grid data, simulated workload and grid scenarios, a Prometheus metrics endpoint, and a print-ready architecture poster.

## Project description (350 characters)

CarbonPulse is a Windows dashboard that converts CPU-package power into energy and CO₂e metrics. It combines PowerJoular readings with regional grid intensity from Electricity Maps, displays carbon rates and session totals, and exposes Prometheus metrics. Simulated workloads and grid scenarios show clearly how operating conditions affect emissions.

## What it does

- Samples power about once per second and integrates it into session energy (Wh) and CO₂e totals.
- Reads CPU-package watts from a PowerJoular CSV when a compatible reading is available.
- Clearly labels estimated baseline or workload-linked readings when hardware telemetry is unavailable.
- Optionally fetches regional lifecycle carbon intensity from Electricity Maps. The API value is hourly and the service refreshes it every five minutes.
- Displays power, grid intensity, carbon rate, session totals, source labels, and a short history chart.
- Provides a bounded demo CPU workload and simulated CLEAN, GRID, and PEAK carbon-intensity scenarios.
- Exposes Prometheus metrics and a health check.
- Serves a one-page architecture poster at `/poster` for printing or saving as PDF.

## Scope and measurement notes

CarbonPulse is a local dashboard demo. It is not a scheduler and does not move real workloads between regions or grids. The CLEAN/GRID/PEAK values are simulated overrides.

PowerJoular CPU-package readings are not whole-laptop or wall-plug measurements. They exclude components such as the display, battery charging, and power-supply losses. If hardware readings are unavailable, the dashboard labels its estimate instead of presenting it as measured power. Electricity Maps data may be unavailable; the service retains the last successful factor and reports errors, and uses a visible fallback before the first successful connection.

## Requirements

- Windows 10/11
- Python 3.10 or newer recommended
- A web browser
- Optional: PowerJoular for CPU-package power readings
- Optional: Electricity Maps API token and internet access for a live regional grid factor

The server uses Python's standard library; no third-party Python packages are needed to run it. `requirements.txt` is included in the archive, but the current server and dashboard do not import its listed Streamlit or pandas packages.

## Setup and start

1. Install Python 3.10+ for Windows and make sure `py` or `python` is available in PowerShell.
2. Extract the project folder.
3. Start the server from the project folder:

```powershell
cd C:\CarbonPulse
py server.py
```

If the Python launcher is unavailable, use:

```powershell
python server.py
```

You can also double-click `start.bat`; it starts the server from its own folder and keeps the window open.

Open the address printed by the server, by default:

```text
http://127.0.0.1:8765
```

To print or save the architecture poster, open:

```text
http://127.0.0.1:8765/poster
```

## Optional PowerJoular telemetry

1. Download the Windows PowerJoular release from the [official releases page](https://github.com/joular/powerjoular/releases) and extract it, for example, to `C:\Tools\PowerJoular`.
2. In a separate PowerShell terminal, start PowerJoular and write its readings to a CSV:

```powershell
cd C:\Tools\PowerJoular
.\powerjoular.exe -o "$env:TEMP\carbonpulse-power.csv"
```

3. Start CarbonPulse with the same CSV path configured:

```powershell
cd C:\CarbonPulse
$env:POWERJOULAR_OUTPUT = "$env:TEMP\carbonpulse-power.csv"
py server.py
```

Start PowerJoular before the server. Hardware reading support depends on the device, Windows build, and available measurement backend. If CarbonPulse cannot read a valid CPU-package value, it continues in a clearly labeled estimate mode.

To check the CSV and current service reading:

```powershell
Test-Path "$env:TEMP\carbonpulse-power.csv"
Get-Content "$env:TEMP\carbonpulse-power.csv" -Tail 5
Invoke-RestMethod http://127.0.0.1:8765/api/metrics | Select-Object power_source,measured_watts,watts,mode
```

## Use the dashboard

- **Connect a grid factor:** Enter an Electricity Maps API token and a zone (for example `IN` or `IN-WE`), then select **CONNECT**. The token is held in server memory and is not saved to disk.
- **Start/stop workload:** Use **START STRESS** and **STOP STRESS** to enable or stop the bounded demo workload. PowerJoular, if running, continues measuring normal CPU activity after the demo workload stops.
- **Compare grid scenarios:** Choose **CLEAN · 100**, **GRID · 720**, or **PEAK · 850** to simulate different factors. Select **LIVE** to return to the latest available API factor or the labeled fallback.
- **Reset the session:** **RESET SESSION** resets energy/carbon counters and stops the workload.

The grid API value is hourly; clicking LIVE restores the most recently fetched value and does not force an immediate API request.

## HTTP endpoints

| Method and path | Purpose |
|---|---|
| `GET /` or `/index.html` | Dashboard |
| `GET /poster` | Print-ready architecture poster |
| `GET /api/metrics` | Current state and recent sample history |
| `GET /metrics` | Prometheus text exposition |
| `GET /health` | Service health response |
| `POST /api/config` | Set grid zone and API token; optional fallback factor |
| `POST /api/stress` | Start or stop the demo workload |
| `POST /api/scenario` | Set a simulated intensity factor from 0 to 3000 gCO₂e/kWh |
| `POST /api/scenario/reset` | Clear the simulated override and resume live/fallback factor |
| `POST /api/reset` | Reset session counters and stop the workload |

The server binds to `127.0.0.1` and port `8765` by default. `HOST` and `PORT` environment variables can override these values.

## Prometheus metrics

Scrape `http://127.0.0.1:8765/metrics`. Exposed metrics include current power, carbon rate, grid intensity, cumulative session energy, cumulative session CO₂e, and modeled CPU activity. CPU activity is a demo estimate, not an operating-system utilization measurement.

## Project files

| File | Purpose |
|---|---|
| `server.py` | Python standard-library HTTP service, sampler, API, PowerJoular CSV reader, and Prometheus endpoint. |
| `index.html` | Interactive dashboard UI and browser-side API client. |
| `poster.html` | Print-ready one-page architecture poster. |
| `start.bat` | Windows launcher for the server. |
| `requirements.txt` | Included dependency list; the current server does not require these packages. |

## Calculation model

For each sample interval:

```text
energy (Wh) = power (W) × elapsed seconds / 3600
CO₂e (g) = power (W) × elapsed seconds × intensity (gCO₂e/kWh) / 3,600,000
carbon rate (g/hour) = power (W) × intensity / 1000
```

## Troubleshooting

**Dashboard does not open**

- Confirm the server terminal is still running.
- Open `http://127.0.0.1:8765` on the same computer.
- If port 8765 is already in use, stop the other CarbonPulse server or set a different `PORT` before starting this server.

**Power source is labeled estimated**

- Confirm PowerJoular is running and updating the CSV.
- Confirm PowerJoular and CarbonPulse use the same CSV path.
- Set `POWERJOULAR_OUTPUT` before starting the server, then restart it.
- Check whether the device and Windows setup support the PowerJoular measurement backend.

**Electricity Maps connection fails**

- Check the API token and zone.
- Check network access and the dashboard's displayed API error.
- The app retains the last successful factor; before the first successful fetch, it uses the visible fallback value.

## References

- [Electricity Maps API documentation](https://app.electricitymaps.com/docs/reference/carbon-intensity/latest)
- [PowerJoular project and releases](https://github.com/joular/powerjoular)
- [PowerJoular options documentation](https://joular.github.io/powerjoular/ref/options.html
