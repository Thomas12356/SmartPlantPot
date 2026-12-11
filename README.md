
# SmartPlantPot

An ESP32-based IoT plant monitoring and automatic irrigation system, combining embedded C++ firmware, environmental sensors, automated pump control and a locally hosted web dashboard.

The system monitors plant conditions in real time and automatically waters the plant when required, incorporating sensor calibration, hysteresis, fault detection and pump safety mechanisms.


## Hardware Prototype

### Complete System

<img width="700" alt="SmartPlantPot assembled prototype" src="https://github.com/user-attachments/assets/1255aa40-b525-4b84-9c13-8d3f5cad34ab" />

The assembled prototype, including the plant pot, water reservoir and automatic irrigation system.

### Electronics and Sensors

<img width="400" alt="ESP32 control circuitry and sensors" src="https://github.com/user-attachments/assets/f0f628e5-00de-4925-bb25-5cfc8558042d" />

The ESP32-based control circuitry, including the soil moisture, temperature and humidity sensors.

## Web Dashboard

<img width="800" alt="SmartPlantPot web dashboard" src="https://github.com/user-attachments/assets/9b67d1c8-c47e-4dd6-ba1a-6bf553e2e07c" />

The locally hosted web interface provides real-time sensor monitoring, system configuration and manual pump control.


## Web Dashboard

<img width="800" alt="SmartPlantPot web dashboard" src="https://github.com/user-attachments/assets/9b67d1c8-c47e-4dd6-ba1a-6bf553e2e07c" />

## System Architecture

```mermaid
flowchart TD
    A[Soil Moisture Sensor] --> D
    B[AM2320 Temperature and Humidity Sensor] --> D
    C[Water Level Sensor] --> D

    subgraph ESP32 Firmware
        D[Sensor Processing]
        D --> E[System State]
        E --> F[Automatic Watering Logic]
        E --> G[Warning Logic]
        E --> H[Embedded Web Server]
        E --> M[Historical Data Buffer]
        M --> H
        N[Persistent Configuration] <--> D
    end

    F -->|I2C| I[Motor Driver]
    I --> J[5V Water Pump]
    G --> K[Warning LED]
    H <-->|Wi-Fi / HTTP| L[Web Dashboard]
```

## Features

- Real-time soil moisture and water level monitoring
- Temperature and humidity monitoring
- Automatic irrigation using hysteresis
- Pump fault detection and runtime protection
- Browser-based sensor calibration
- Persistent Wi-Fi and calibration configuration
- Automatic Wi-Fi reconnection
- 24-hour sensor history and graphs
- JSON API endpoints
- Manual pump testing
- Physical warning LED

## Technical Implementation

### Sensor Processing

Sensor readings are updated every two seconds.

Analogue soil moisture and water level readings are averaged and converted into percentages using calibration values. Calibration settings are stored in non-volatile memory using the ESP32 Preferences library.

### Automatic Watering

The irrigation controller uses hysteresis to prevent rapid switching around a single moisture threshold.

| Parameter | Default value |
|---|---:|
| Start watering | Below 30% |
| Stop watering | Above 40% |
| Low reservoir threshold | Below 20% |
| Reservoir recovery threshold | Above 30% |
| Maximum automatic pump runtime | 5 seconds |
| Pump cooldown | 10 seconds |
| Manual pump test duration | 1 second |

The pump is prevented from starting automatically when the reservoir is low, relevant sensor readings are invalid or a pump fault has been detected.

### Fault Handling

The firmware detects invalid sensor readings and I2C motor driver communication failures.

Pump runtime limits and cooldown periods reduce the risk of excessive watering, while reservoir monitoring helps prevent operation without sufficient water.

System warnings are communicated through both the web dashboard and a physical LED.

### Historical Data

Sensor readings are recorded every five minutes in a fixed-size circular buffer containing up to 288 samples.

This provides approximately 24 hours of historical data while maintaining predictable memory usage on the microcontroller.

The dashboard displays historical soil moisture, temperature and humidity graphs.

### Networking

The ESP32 operates in both Wi-Fi access point and station modes.

Users can connect directly to the device to configure their local network credentials. Saved credentials are retained across restarts, and failed network connections are retried in the background.

The web interface is hosted directly on the ESP32 without requiring an external server or cloud service.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/status` | Current sensor and system state |
| GET | `/api/history` | Historical sensor readings |
| POST | `/pump/test` | Short manual pump test |
| POST | `/pump/off` | Stop the water pump |

## Hardware

| Component | Purpose |
|---|---|
| Adafruit Feather HUZZAH32 | ESP32 microcontroller |
| AM2320 | Temperature and humidity |
| Soil moisture sensor | Soil moisture measurement |
| Water level sensor | Reservoir monitoring |
| I2C motor driver | Pump control |
| 5V water pump | Irrigation |
| LED | Physical system warnings |

## Technology Stack

- C++
- Arduino framework
- PlatformIO
- ESPAsyncWebServer
- AsyncTCP
- HTML, CSS and JavaScript
- HTTP and JSON
- I2C communication
- ESP32 Preferences

## Project Structure

```text
SmartPlantPot/
├── src/
│   ├── main.cpp       # Firmware and control logic
│   ├── app_state.h    # Shared application state
│   └── web_pages.h    # Web interface
├── platformio.ini     # Build configuration
└── README.md
```

## Installation

### Prerequisites

- Visual Studio Code with PlatformIO, or PlatformIO CLI
- Adafruit Feather HUZZAH32
- Required sensors and pump hardware

### Build and Upload

Clone the repository:

```bash
git clone https://github.com/Thomas12356/SmartPlantPot.git
cd SmartPlantPot
```

Build the firmware:

```bash
pio run
```

Connect the ESP32 and upload:

```bash
pio run --target upload
```

Open the serial monitor:

```bash
pio device monitor --baud 115200
```

### Initial Configuration

1. Connect to the SmartPlantPot Wi-Fi access point.
2. Use the access point password defined in `src/main.cpp`.
3. Open `http://192.168.10.1` in a browser.
4. Configure the local Wi-Fi connection.
5. Calibrate the soil moisture and water level sensors.

Change the default access point password before deployment. The prototype should be operated on a trusted local network.

## Project Status

Working hardware and software prototype completed.

## Future Improvements

- Persistent historical data storage
- Authentication and secure remote access
- Mobile notifications
- Improved enclosure design
- Support for multiple plants
- Automated firmware testing

## Author

Thomas Eardley
