# VayuMitra

**Predictive irrigation and farm water management**

[Project overview](#project-overview) · [Farm configurations](#farm-configurations) · [Setup summary](#setup-summary) · [Usage](#usage) · [Repository structure](#repository-structure) · [Development](#development) · [References](#references)

## Project overview

VayuMitra helps a farmer decide when to irrigate, how much water to apply and whether the water delivered matches the plan. The farmer can work from the pump, use a keypad phone or review a dashboard, depending on the equipment and network available at the farm.

Two soil probes monitor the same irrigation zone at different depths. After a brief shower, the shallow probe may show wet soil while the deeper probe still shows a deficit. VayuMitra uses both readings, the crop’s root depth and growth stage, and the weather outlook to estimate how much water the roots can access.

The water balance model estimates losses through evaporation and plant transpiration. The scheduler compares watering immediately, waiting, splitting delivery across multiple runs and skipping irrigation. It accounts for pump capacity, watering hours and the daily water allowance. Flow monitoring helps distinguish a delivery shortfall from excess flow or water moving while the pump is idle.

## Farm configurations

Start with how the farmer checks the field and controls irrigation. Then choose the smallest controller that can handle the required measurements, communication and calculations. Farm size is only one part of that decision.

| Farm situation | How the farmer uses VayuMitra | Suggested hardware |
| --- | --- | --- |
| No phone or reliable network | Check status at the pump, use physical controls and hear a local fault alert | Standalone microcontroller, field sensors, pump controls, OLED and buzzer |
| Keypad phone with cellular coverage | Request water status by SMS, receive alerts and use phone keys during a call to control irrigation | Microcontroller and a modem compatible with the local network. SMS and calls need no Linux processor or web server. |
| Medium-sized farm with a smartphone | Check moisture, water use and pump status over local Wi-Fi, even when internet access is intermittent | Wi-Fi microcontroller with a lightweight local web interface and enough storage for recent readings |
| Commercial farm with forecasting and reporting needs | Compare watering schedules, review metered delivery across runs and inspect crop images | Arduino UNO Q or a similar combination of a microcontroller and a Linux computer for the dashboard, analysis and storage |

### Why this repository uses the UNO Q

The Arduino UNO Q puts a microcontroller and a Linux processor on one board. That lets us demonstrate the different farm configurations on a common platform. The microcontroller handles field signals and timing. Linux adds the resources to run the full dashboard, process forecasts and keep historical records.

The setup below covers the **UNO Q reference implementation**. For a smaller installation, choose the modules needed for that farm and adapt the firmware to the target controller’s pins, libraries and communications hardware. The App Lab project and deployment scripts in this repository target the UNO Q.

## Setup summary

### 1. Assemble the field hardware

The table lists the full set of modules for the single-zone UNO Q installation. The connections below follow the pin assignments in [hardware_diagnostics.h](sketch/hardware_diagnostics.h). Check the [wiring and power guide](HARDWARE_DIAGNOSTICS.md) and [UNO Q pinout](https://docs.arduino.cc/resources/pinouts/ABX00162-full-pinout.pdf) before connecting modules.

| Hardware | UNO Q connection | Role in the installation |
| --- | --- | --- |
| Two soil moisture probes | A0 shallow, A1 deep | Measure water availability in the upper and lower root layers |
| BME280 | I²C on D20 SDA and D21 SCL | Measure air temperature, humidity and pressure |
| DHT11, if fitted | D3 | Alternate temperature and humidity input |
| Solar cell | A2 via signal conditioning | Measure relative sunlight intensity |
| Raindrop module | A3 analogue, D4 digital | Detect the start of rainfall |
| Ultrasonic sensor and collection bottle | D5 trigger, D6 echo | Measure the change in collected water level to calculate rainfall |
| Pulse-output flow meter | D2 | Measure water passing through the irrigation line |
| Pump and two relay channels | D7 reserved for pump, D8 reserved for rain-gauge power | Separate switching circuits for the pump and ultrasonic sensor supply |
| SIM800L with SIM and antenna | D0 RX, D1 TX | Provide cellular communication where compatible 2G service is available |
| I²C OLED and buzzer | D20/D21 shared with BME280, D9 reserved for buzzer | Provide local status and audible alerts |
| USB webcam | Linux USB host through a compatible powered hub | Observe the crop canopy |

Place both probes in the same soil profile and record their installation depths. Measure the rain collector opening and bottle cross-section for calibration. Record the flow meter’s pulses per litre and the pump’s delivery rate.

### 2. Prepare the UNO Q and deployment computer

- Connect the UNO Q over a USB-C data cable. Select it in Arduino App Lab and connect it to the Wi-Fi network used by the dashboard device.
- On the computer, install Git, Node.js 22.12+ with npm, and [Android Platform-Tools](https://developer.android.com/tools/releases/platform-tools). The commands below use PowerShell with `adb` on the PATH.
- For Google Weather, copy [.env.example](.env.example) to `.env` and set `GOOGLE_WEATHER_API_KEY`. Open-Meteo works without a key. The Windows deployment script copies the entire file to the board when the key is populated, so keep unrelated credentials out of it.

### 3. Deploy the app over USB

From the repository root, install the dashboard dependencies and identify the board. Replace the placeholder with the serial printed by `adb devices`.

```powershell
npm.cmd --prefix frontend ci
adb devices
$serial = "<UNO-Q-serial>"
adb -s $serial shell hostname
```

Check that the hostname matches your board, then deploy the app and look up its Wi-Fi address.

```powershell
.\deploy.ps1 -Serial $serial
adb -s $serial shell ip -4 -brief addr show wlan0
```

The script builds the React dashboard, transfers the app to `/home/arduino/ArduinoApps/vayumitra`, verifies the uploaded files and starts the app through Arduino App CLI. The board keeps its database across normal deployments. Bash users can run `bash deploy.sh <serial>` with the actual serial in place of the placeholder.

Open **`http://<board-ip>:8000`** on a phone or computer connected to the same network. Use the IPv4 address from `wlan0` without the subnet suffix. Once the app is running, the UNO Q serves the dashboard independently of the development computer.

## Usage

The following steps use the full dashboard hosted on the UNO Q. A phone or computer on the same local network can open it without internet access. Online forecasts supplement local readings when available.

### Check the installation

1. Open **Operations** (`/operations`) and check that Arduino Bridge is connected. A successful ping and an advancing heartbeat confirm communication in both directions.
2. Open **Hardware** (`/hardware`). Check that readings refresh about every two seconds. Compare the two probe readings, check the rain detector and watch the flow count while water passes through the meter.
3. Check the OLED and BME280 addresses, modem response and USB camera entry. A modem response confirms serial communication. Network registration needs a separate check.

### Configure the plot

In **Operations → Plot configuration**, enter the zone area, crop stage, root depth, soil properties, pump capacity and daily water allowance. Enter the depth of each probe. The shallow probe belongs in the upper layer and the deep probe below that layer but within the root zone.

Under **Sensor calibration and rain gauge**, enter each probe’s readings at wilting point and field capacity, the sunlight reference values, gauge dimensions and flow calibration. Confirm that you verified both installed probes, then select **Save plot**. Set the farm location in the weather panel to load forecasts for that plot.

### Read the irrigation recommendation

Open **Overview** (`/`) and check for **Field advisory**. This label confirms that the recommendation uses live readings from both calibrated soil probes. If it is absent, check the hardware timestamp, calibration confirmation and probe depths.

Compare the shallow and deep moisture values with the estimated root-zone moisture. Review the next 24 hours of demand alongside expected rain and the recommended watering time. For example, a net demand of 2 mm across 100 m² represents 200 litres of water in the root zone.

Use **Operations** to inspect irrigation policy, run history and flow incidents. Compare expected and metered litres for each run. A missing meter reading leaves the delivered volume unknown. Use the Hardware page to check the pulse signal before interpreting a shortfall.

## Repository structure

The UNO Q implementation is packaged as an [Arduino App Lab app](https://docs.arduino.cc/software/app-lab/apps/about-apps) with two entry points. The STM32 runs Arduino C++ for sensor timing and pin access. The Linux processor runs Python for calculations, storage, network requests and the web server. App Lab uses the paths below to find the app manifest, sketch and Python entry point. Keep those paths intact when adding features.

```text
vayumitra/
├── app.yaml                    Arduino app name, exposed port and Bricks
├── sketch/                     Firmware compiled for the STM32
│   ├── sketch.ino              Arduino setup(), loop() and Bridge handlers
│   ├── sketch.yaml             Arduino Zephyr build profile
│   └── hardware_diagnostics.h  Pin map, sensor reads and telemetry format
├── python/                     Services running on UNO Q Linux
│   ├── main.py                 App Lab entry point, Bridge and HTTP server
│   ├── requirements.txt        Python dependencies
│   ├── api.py                  FastAPI routes and background tasks
│   ├── hardware_diagnostics.py Incoming frame validation and device readings
│   ├── runtime_status.py       Bridge health, uptime and heartbeat
│   ├── overview.py             Live field readings and dashboard advisory
│   ├── models.py               Data types and configuration validation
│   ├── weather.py              Forecast providers and cache management
│   ├── twin*.py                Root-zone water balance and evapotranspiration
│   ├── irrigation.py           Schedule alternatives and recommendations
│   ├── pump_control.py         Controller state, commands and limits
│   ├── flow_monitor.py         Flow checks and incident detection
│   ├── storage.py              SQLite schema, settings and observations
│   ├── flow_storage.py         Meter totals, incidents and run history
│   └── static/                 Generated dashboard files served by FastAPI
├── frontend/                   React and Vite source, built on the computer
│   ├── src/                    Pages, panels, navigation and styles
│   ├── package.json            Dependencies and build commands
│   └── vite.config.js          API proxy and production output directory
├── data/                       Persistent database and board configuration
├── tests/                      Python regression tests
├── output/pdf/                 Requirements and system diagrams
├── deploy.ps1                  Windows deployment
└── deploy.sh                   Bash deployment
```

### How a soil reading reaches the dashboard

1. **STM32** reads A0 and A1 in [hardware_diagnostics.h](sketch/hardware_diagnostics.h). The sketch sends the raw counts, sequence number and timing information in a `hardware_raw` message over Arduino Bridge.
2. **Linux** receives the message in [main.py](python/main.py). [hardware_diagnostics.py](python/hardware_diagnostics.py) checks the frame and makes the latest readings available at `/api/hardware`.
3. **Field model** in [overview.py](python/overview.py) converts the counts using each probe’s calibration. It checks the depths, combines the layers and passes valid field readings to the water balance model and scheduler.
4. **Dashboard** in [OverviewPage.jsx](frontend/src/OverviewPage.jsx) displays the results from `/api/overview`. The phone only needs a browser.

This split keeps pulse counting and sensor timing on the microcontroller while Linux handles slower tasks such as forecast requests. When adding a sensor, update the sketch’s frame format and the Python decoder together. Add the new measurement to the API and dashboard after checking its units and calibration.

### Why the frontend lives separately

The computer uses Node.js to build the dashboard from `frontend/src/`. Vite writes the finished HTML, JavaScript and CSS into `python/static/`. FastAPI then serves the dashboard and API together on port 8000. Edit the React source directly because the next build replaces `python/static/`.

The app creates `data/vayumitra.sqlite3` at runtime. Keeping the database outside the application source lets the board retain plot settings, forecast caches and history when the code changes.

## Development

Run the following checks on the development computer with Python 3.13 or newer and the frontend dependencies installed.

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r python/requirements.txt
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
npm.cmd --prefix frontend run build
```

For a running board, open `http://<board-ip>:8000/docs` to inspect the API. To follow Bridge messages and startup errors over USB, use the serial selected during setup.

```powershell
adb -s $serial shell arduino-app-cli app logs user:vayumitra --follow
```

## References

- [Hardware diagnostics](HARDWARE_DIAGNOSTICS.md) covers module connections, power requirements and expected responses.
- [Technical reference](TECHNICAL_REFERENCE.md) documents the API, data formats, model assumptions and flow thresholds.
- [Project plan](PROJECT_PLAN.md) and [system diagrams](output/pdf/VayuMitra_Project_Plan_Diagrams.pdf) explain processor responsibilities, the irrigation cycle and rain gauge operation.
- [Business requirements](output/pdf/VayuMitra_Business_Requirements_Document.pdf) describes farm use cases and evaluation criteria.
- [Development tracker](TASK.md) records implementation and board testing history.
