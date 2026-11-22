<div align="center">
  
# FruitFresh-AI

### AI-Powered Fruit Condition Monitoring & IoT Alert System

**Computer Vision · Embedded Systems · Environmental Monitoring · Cloud
Connectivity**

[![Frontend](https://img.shields.io/badge/Frontend-React%20%2B%20Vite-61DAFB?logo=react&logoColor=black)](#software-stack)
[![Backend](https://img.shields.io/badge/Backend-Node.js%20%2B%20Express-339933?logo=nodedotjs&logoColor=white)](#software-stack)
[![AI](https://img.shields.io/badge/AI-Roboflow-7B61FF)](#ai-detection)
[![IoT](https://img.shields.io/badge/IoT-ESP8266-00979D?logo=espressif&logoColor=white)](#hardware)
[![Cloud](https://img.shields.io/badge/Cloud-Adafruit%20IO-FF8C00)](#cloud-data--feeds)

*An integrated prototype that combines live visual fruit-condition
screening with environmental sensing and cloud-connected hardware
alerts.*:::
------------------------------------------------------------------------
</div>

## Contents

-   [Project overview](#project-overview)
-   [Key features](#key-features)
-   [System architecture](#system-architecture)
-   [How it works](#how-it-works)
-   [Hardware](#hardware)
-   [Wiring reference](#wiring-reference)
-   [Cloud data and feeds](#cloud-data--feeds)
-   [Software stack](#software-stack)
-   [Getting started](#getting-started)
-   [Local development](#local-development)
-   [Deployment](#deployment)
-   [Alert logic and configuration](#alert-logic-and-configuration)
-   [Firmware modes](#firmware-modes)
-   [Security checklist](#security-checklist)
-   [Troubleshooting](#troubleshooting)
-   [Limitations and safety](#limitations-and-safety)
-   [License](#license)

------------------------------------------------------------------------

## Project overview

FruitFresh-AI is an AI- and IoT-based fruit condition monitoring
prototype. A webcam captures fruit images for hosted inference through a
Roboflow model. The web dashboard presents the analyzed image,
prediction labels, bounding boxes, and confidence scores.

An ESP8266-based hardware unit separately monitors ambient temperature,
relative humidity, and a broad gas-sensor response. Sensor readings are
sent to Adafruit IO, where the backend can retrieve them for display.
When the visual detection logic meets its configured trigger conditions,
the backend publishes a spoilage-alert state to Adafruit IO. The ESP8266
can use that state to operate local indicators.

> **Important:** FruitFresh-AI is a prototype for visual screening and
> environmental monitoring. AI predictions and MQ-135 readings do not
> establish whether food is safe or unsafe to eat. Do not use this
> prototype as a substitute for inspection or established food-safety
> practices.

## Key features

  -----------------------------------------------------------------------
  Area                                Features
  ----------------------------------- -----------------------------------
  Live camera                         Webcam selection and live image
                                      capture through the browser

  AI detection                        Hosted Roboflow inference for the
                                      configured fruit-condition model

  Visual results                      Prediction labels, bounding boxes,
                                      and confidence scores

  Environmental sensing               DHT22 temperature/humidity and
                                      MQ-135 gas-response readings

  Cloud connectivity                  Adafruit IO feeds for sensor values
                                      and alert state

  Alert handling                      Configurable confidence threshold
                                      and consecutive-frame trigger/clear
                                      logic

  Hardware feedback                   Red/green LEDs, buzzer, and I²C LCD

  Web application                     React + Vite dashboard with a
                                      Node.js/Express backend

  Deployment                          Render hosting; a separate Netlify
                                      frontend deployment is also
                                      possible when configured

  Data retention                      Detection-history storage is not
                                      included in the no-history version
  -----------------------------------------------------------------------

## System architecture

``` mermaid
flowchart TD
    CAM[USB Webcam] --> UI[React + Vite Dashboard]
    UI <--> API[Node.js / Express Backend]
    API <--> AI[Roboflow Hosted AI Model]
    API <--> AIO[Adafruit IO Cloud]

    DHT[DHT22] --> ESP[ESP8266 ESP-12E]
    MQ[MQ-135] --> ESP
    ESP <--> AIO

    ESP --> LED[Green / Red LEDs]
    ESP --> BUZ[Buzzer]
    ESP --> LCD[I2C LCD]
```

**Data-flow summary**

1.  The browser captures a frame from the selected webcam.
2.  The dashboard sends the frame for processing through the backend.
3.  The backend requests inference from the configured Roboflow model.
4.  The prediction results are returned to the dashboard for display.
5.  The ESP8266 publishes sensor readings to Adafruit IO.
6.  The backend reads the configured sensor feeds and publishes the
    spoilage-alert state when the AI trigger logic is met.
7.  The ESP8266 receives the alert state and operates the configured
    local outputs.

The exact device credential flow depends on the firmware mode selected.
See [Firmware modes](#firmware-modes).

## How it works

### 1. Visual fruit detection

-   Select a webcam and grant the browser camera permission.
-   Present the fruit clearly in the camera view.
-   The dashboard sends captured frames for Roboflow inference through
    the backend.
-   The dashboard displays the model's returned class, confidence, and
    bounding box information.

The configured model is documented as `fruit-ripening-process/2`.
Confirm that this is the intended model version in the Roboflow account
and backend configuration.

### 2. Environmental monitoring

-   The DHT22 measures ambient temperature and relative humidity.
-   The MQ-135 provides a broad gas-response signal.
-   The ESP8266 sends the readings to the corresponding Adafruit IO
    feeds.
-   The dashboard obtains the latest readings through the backend.

The MQ-135 value is a raw sensor/ADC signal in this project. It is
**not** a calibrated gas concentration in ppm and cannot identify a
specific gas or prove fruit spoilage.

### 3. Spoilage alert

The backend evaluates visual predictions using the configured class,
confidence threshold, and consecutive-frame rules. When the trigger
condition is satisfied, it publishes `1` to the `spoilage-alert` feed.
When the clear condition is satisfied, it publishes `0`.

The ESP8266 uses the received alert state to operate the red LED and
buzzer. The green LED can indicate the normal/clear state if that
behavior is enabled in the selected firmware.

## Hardware

  -----------------------------------------------------------------------
  Component                           Purpose
  ----------------------------------- -----------------------------------
  ESP8266 ESP-12E / NodeMCU           Reads sensors and communicates over
                                      Wi-Fi

  DHT22 module                        Ambient temperature and relative
                                      humidity

  MQ-135 module                       Broad gas-response signal for
                                      experimental monitoring

  I²C LCD, commonly 16×2              Displays local readings and device
                                      status

  Green LED                           Normal/clear status indicator

  Red LED                             Spoilage-alert indicator

  Active buzzer or driven buzzer      Audible warning
  module                              

  Resistors, jumper wires, suitable   Circuit connections and power
  power supply                        

  USB webcam and computer/browser     Image capture and dashboard access
  -----------------------------------------------------------------------

## Wiring reference

The following pin assignments assume a NodeMCU-style ESP8266 ESP-12E
board. Check the labels and electrical limits of your exact board and
modules before connecting anything.

### DHT22 module

  DHT22 pin      ESP8266 connection
  -------------- --------------------
  VCC / `+`      3V3
  DATA / `OUT`   D4 (GPIO2)
  GND / `-`      GND

### I²C LCD

  LCD pin   ESP8266 connection
  --------- -----------------------------------------------
  GND       GND
  VCC       Supply appropriate for the LCD module
  SDA       D2 (GPIO4), with level shifting when required
  SCL       D1 (GPIO5), with level shifting when required

> Many I²C LCD backpacks operate at 5 V and may pull SDA/SCL up to 5 V.
> ESP8266 GPIO pins are **not 5 V tolerant**. Check the bus voltage and
> use a bidirectional I²C level shifter if the bus is pulled to 5 V.

### MQ-135 module

  MQ-135 pin   Connection
  ------------ ----------------------------------------------------------------
  VCC          Suitable module supply, often 5 V
  GND          Common GND with ESP8266
  AO           A0 only after checking the module output and board input range
  DO           Not used unless implemented in the selected firmware

> **ADC caution:** The bare ESP8266 ADC input is nominally limited to
> about 1.0 V. Some development boards include an onboard divider, so
> the A0 range varies by board. Do not connect MQ-135 AO directly to A0
> until you have checked both specifications. A 47 kΩ series resistor
> and a 10 kΩ resistor from the A0 junction to GND can reduce a 5 V
> signal to about 0.88 V, but verify the actual voltage with a
> multimeter first. This additional divider may produce lower readings
> on boards that already include an onboard divider.

### LEDs and buzzer

  -----------------------------------------------------------------------
  Output                  ESP8266 pin             Connection
  ----------------------- ----------------------- -----------------------
  Green LED               D7 (GPIO13)             GPIO → 220--330 Ω
                                                  resistor → LED anode;
                                                  cathode → GND

  Red LED                 D5 (GPIO14)             GPIO → 220--330 Ω
                                                  resistor → LED anode;
                                                  cathode → GND

  Buzzer module input     D6 (GPIO12)             Module signal/input pin
  -----------------------------------------------------------------------

-   Use one current-limiting resistor per LED.
-   Never connect an LED directly to a GPIO without a resistor.
-   Use a transistor/driver for a buzzer that needs 5 V or draws more
    current than a GPIO can safely supply.
-   Connect required grounds together.
-   Disconnect power before changing wiring.

## Cloud data & feeds

Create these feed keys in the Adafruit IO account used by the project:

  Feed key           Data
  ------------------ ---------------------------------------
  `temperature`      DHT22 temperature in °C
  `humidity`         DHT22 relative humidity in %
  `mq135`            Raw MQ-135 ADC signal; not ppm
  `spoilage-alert`   `1` = alert active, `0` = alert clear

Feed names must match the firmware and backend environment
configuration. The Adafruit IO username and key must belong to the same
account that owns these feeds.

## Software stack

  Layer                       Technology
  --------------------------- ------------------------------
  Frontend                    React, Vite, JavaScript, CSS
  Backend                     Node.js, Express
  AI inference                Roboflow hosted model
  IoT cloud                   Adafruit IO
  Microcontroller             ESP8266 ESP-12E / NodeMCU
  Firmware development        Arduino IDE
  Backend hosting             Render
  Optional frontend hosting   Netlify

### Requirements

-   Node.js and npm
-   Git
-   Arduino IDE with ESP8266 board support
-   Roboflow account and configured model/API key
-   Adafruit IO account and required feeds
-   Render account for backend hosting
-   Netlify account only if deploying the frontend separately

Typical Arduino libraries used by the firmware include:

-   Adafruit MQTT Library
-   Adafruit DHT sensor library
-   Adafruit Unified Sensor
-   LiquidCrystal I²C library
-   ArduinoJson, if required by the selected firmware version

Use library versions compatible with the actual firmware source.

## Getting started

### Repository configuration

Keep the real `.env` file and private firmware credentials out of
version control. Provide example files containing placeholders only.

Create a root-level `.env` for local development, next to the `server/`
and `web/` directories.

### Environment variable template

``` env
NODE_ENV=development
PORT=5000

ROBOFLOW_API_KEY=YOUR_ROBOFLOW_API_KEY

AIO_USERNAME=YOUR_ADAFRUIT_USERNAME
AIO_KEY=YOUR_ADAFRUIT_IO_KEY

AIO_TEMPERATURE_FEED=temperature
AIO_HUMIDITY_FEED=humidity
AIO_MQ135_FEED=mq135
AIO_SPOILAGE_FEED=spoilage-alert

ROTTEN_ALERT_THRESHOLD=0.70
ROTTEN_TRIGGER_FRAMES=2
ROTTEN_CLEAR_FRAMES=3
```

This is a template, not a complete guarantee of the variables required
by every project revision. Match the names to the `server/index.js`
version you deploy.

If using the client-managed Settings bridge, additional variables may be
required:

``` env
RENDER_API_KEY=YOUR_PRIVATE_RENDER_API_TOKEN
RENDER_SERVICE_ID=YOUR_RENDER_SERVICE_ID
DASHBOARD_SETTINGS_PASSWORD=YOUR_STRONG_ADMIN_PASSWORD
DEVICE_CONFIG_TOKEN=YOUR_DEVICE_CONFIG_TOKEN
```

Set these bridge variables in the hosting provider's private environment
settings, not in the public frontend. Follow the dedicated setup guide
for the bridge firmware. Do not combine the direct-Adafruit firmware
credential flow with the Settings-bridge firmware flow.

## Local development

Run commands from the repository root.

### 1. Install backend dependencies

``` bash
npm install --prefix server
```

### 2. Install frontend dependencies

``` bash
npm install --prefix web --include=dev
```

### 3. Start the backend

In terminal 1:

``` bash
node server/index.js
```

### 4. Start the frontend

In terminal 2:

``` bash
npm run dev --prefix web
```

Open the local URL printed by Vite, usually `http://localhost:5173`.

During local development, ensure the frontend API configuration points
to the local backend at `http://localhost:5000` if the current frontend
version uses an explicit API base URL.

## Deployment

### Deploy the backend and frontend together on Render

The repository should contain `render.yaml` at its root if using the
configured Render Blueprint. A typical single-service setup builds the
React app and lets Express serve the production frontend.

**Build command**

``` bash
npm install --prefix server && npm install --prefix web --include=dev && npm run build --prefix web
```

**Start command**

``` bash
node server/index.js
```

**Health check path**

``` text
/api/health
```

Add real secret values in the Render service's Environment settings. Do
not commit secrets to `render.yaml`, README files, React source, or
public firmware templates.

Common backend variables:

``` env
NODE_ENV=production
ROBOFLOW_API_KEY=...
AIO_USERNAME=...
AIO_KEY=...
AIO_TEMPERATURE_FEED=temperature
AIO_HUMIDITY_FEED=humidity
AIO_MQ135_FEED=mq135
AIO_SPOILAGE_FEED=spoilage-alert
ROTTEN_ALERT_THRESHOLD=0.70
ROTTEN_TRIGGER_FRAMES=2
ROTTEN_CLEAR_FRAMES=3
```

If the client-managed Settings bridge is enabled, add its required
Render API/service/password/device-token variables according to that
version's setup guide. Keep the Render API token on the server only.

### Optional: deploy the frontend separately on Netlify

For a separate Netlify frontend deployment, configure the frontend build
from the `web` directory:

  Setting             Value
  ------------------- -----------------
  Base directory      `web`
  Build command       `npm run build`
  Publish directory   `dist`

Configure the required SPA fallback and API proxy/rewrite so frontend
API requests reach the Render backend. Confirm that the rewrite target
matches the actual deployed Render service URL. Do not put private
backend credentials in Netlify frontend variables or React code.

### Verify the deployment

Use the actual public service URL:

  -----------------------------------------------------------------------
  Route                               Purpose
  ----------------------------------- -----------------------------------
  `/`                                 Dashboard

  `/api/health`                       Backend status and configuration
                                      flags

  `/api/sensors`                      Latest cloud sensor readings

  `/api/alerts`                       Alert state, if this route is
                                      enabled in the deployed backend
  -----------------------------------------------------------------------

A route is available only if it is implemented in the deployed backend
version.

## Alert logic and configuration

Typical defaults:

``` env
ROTTEN_ALERT_THRESHOLD=0.70
ROTTEN_TRIGGER_FRAMES=2
ROTTEN_CLEAR_FRAMES=3
```

  -----------------------------------------------------------------------
  Variable                            Meaning
  ----------------------------------- -----------------------------------
  `ROTTEN_ALERT_THRESHOLD`            Minimum confidence required for a
                                      `rotten` prediction

  `ROTTEN_TRIGGER_FRAMES`             Number of consecutive qualifying
                                      frames required to activate the
                                      alert

  `ROTTEN_CLEAR_FRAMES`               Number of consecutive clearing
                                      frames required to clear the alert
  -----------------------------------------------------------------------

With the example values:

1.  The model must return the `rotten` class at confidence `0.70` or
    higher.
2.  The condition must be met for two consecutive analyzed frames.
3.  The backend publishes `1` to `spoilage-alert` when the alert
    activates.
4.  The configured clear logic publishes `0` when the alert is cleared.
5.  The ESP8266 receives the feed state and controls its configured
    outputs.

Lowering the confidence threshold can increase sensitivity and false
alarms. Raising it can reduce false alarms but may miss some detections.
Test with multiple fruit types, distances, backgrounds, and lighting
conditions before choosing final values.

## Firmware modes

The project documentation describes two different ESP8266 credential
flows. Select the one that matches the firmware actually installed on
the device.

### Direct-Adafruit firmware

-   The ESP8266 connects to Adafruit IO directly.
-   It publishes sensor readings to the configured feeds.
-   It subscribes to `spoilage-alert`.
-   The device has its own Adafruit IO credentials in its private
    firmware configuration.

### Client-managed Settings bridge firmware

-   The ESP8266 communicates with the hosted backend using the
    configured device-token mechanism.
-   The backend manages the Adafruit IO connection.
-   Follow the dedicated Settings-bridge README for the exact firmware
    setup and API behavior.

> **Do not mix the two modes.** They use different credential and
> communication flows. Confirm which firmware is installed before
> changing credentials or troubleshooting connectivity.

## Security checklist

-   [ ] Keep `.env` out of Git.
-   [ ] Keep `firmware/secrets.h` out of Git.
-   [ ] Commit only `.env.example` and `secrets.example.h` files with
    placeholders.
-   [ ] Rotate any API key exposed in screenshots, logs, commits, or
    public files.
-   [ ] Keep Roboflow and Adafruit IO secrets out of browser-delivered
    React code.
-   [ ] If using client-managed Settings, protect it with a strong
    administrator password.
-   [ ] Keep the Render API token exclusively on the backend.
-   [ ] Use a private device token for the Settings-bridge firmware.
-   [ ] Configure TLS certificate validation for ESP8266 HTTPS
    connections before production or commercial use.

## Troubleshooting

  ------------------------------------------------------------------------------
  Problem                             What to check
  ----------------------------------- ------------------------------------------
  Render reports `vite: not found`    Install frontend dependencies with
                                      `npm install --prefix web --include=dev`
                                      before building.

  Build cannot resolve `./index.css`  Confirm `web/src/index.css` exists if
                                      imported by `web/src/main.jsx`, or remove
                                      the unused import.

  Adafruit IO returns HTTP 401        Verify the username and key belong to the
                                      same account; update credentials in the
                                      correct locations for the selected
                                      firmware mode.

  ESP8266 MQTT connection fails       Check Wi-Fi access, MQTT port/TLS support,
                                      username/key, and feed names. Some
                                      networks block port 8883.

  LCD is blank                        Check supply, contrast, I²C address (often
                                      `0x27` or `0x3F`), SDA=D2, SCL=D1, and bus
                                      voltage.

  DHT22 readings fail                 Check 3V3, GND, DATA=D4, sensor type, and
                                      library compatibility.

  MQ-135 reading looks wrong          Check warm-up, module supply, A0 input
                                      range, and voltage-divider wiring. Values
                                      are raw and uncalibrated.

  LED is dim or does not light        Check polarity, GPIO assignment, and a
                                      220--330 Ω resistor for each LED.

  AI alert does not reach hardware    Check the backend alert state,
                                      `spoilage-alert` feed value, ESP8266
                                      subscription/bridge connection, and output
                                      wiring.

  Webcam does not start               Check browser camera permission, selected
                                      camera, and whether another application is
                                      using the webcam.
  ------------------------------------------------------------------------------

## Limitations and safety

-   Visual model performance depends on training data, lighting, camera
    quality, fruit variety, and presentation.
-   A visual prediction is not a laboratory test or a food-safety
    assessment.
-   MQ-135 is a broad-response sensor. Its raw reading is not a specific
    gas identification or calibrated ppm measurement.
-   DHT22 measures ambient temperature and humidity; it does not
    directly measure the internal condition of fruit.
-   Network, cloud, or hosting outages can delay sensor updates and
    alerts.
-   Validate the wiring, power supply, alert behavior, and TLS
    configuration before any extended or client-facing deployment.

## License

Add a `LICENSE` file only after choosing the license that applies to
this project. Until then, no license is implied by this README.

------------------------------------------------------------------------

::: {align="center"}
**FruitFresh-AI**\
*Combining computer vision and connected sensing for fruit-condition
monitoring.*
:::
