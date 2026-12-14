# cloud-final-2026512845
# SenseCloud – Smart Environmental Monitoring System

## 1. Student and Project Information

| Item         | Details                    |
| ------------ | -------------------------- |
| Student Name | ISLAM SHAFAYET UL          |
| Student ID   | 2026512845                 |
| Scenario     | S26                        |
| Customer     | Hanok Guesthouse, Gyeongju |
| Project Name | SenseCloud                 |
|              |                            |

## 2. System Architecture and Data Flow

SenseCloud is an IoT-based environmental monitoring system that collects temperature and humidity data from an ESP32-S3 device using a DHT22 sensor. The telemetry is transmitted to Azure IoT Hub using MQTT over TLS.

### Architecture Diagram

```mermaid
flowchart TD
    A["Wokwi Simulator"]
    B["ESP32-S3 + DHT22"]
    C["Azure IoT Hub - ShafayetIOT"]
    D["Azure Function - processTelemetry"]
    E["Azure Cosmos DB - telemetry"]
    F["Azure SignalR Service - sensors"]
    G["Live Dashboard"]
    H["Azure Event Grid"]
    I["Logic App - Humidity Alert"]
    J["Email Notification"]
    K["Azure Function - silentDeviceAlert"]
    L["Azure Monitor"]
    M["Action Group"]
    N["Silent Device Alert Email"]
    O["Azure Storage - shafayetsa"]
    P["Blob Container - raw-telemetry"]
    Q["Azure Function - getReadings"]

    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
    F --> G
    E --> Q
    Q --> G
    C --> H
    H --> I
    I --> J
    E --> K
    K --> L
    L --> M
    M --> N
    C --> O
    O --> P
```

### Data Flow Description

1. ESP32-S3 reads temperature and humidity from the DHT22 sensor.
2. The device sends telemetry to Azure IoT Hub through MQTT over TLS.
3. The `processTelemetry` Azure Function processes incoming telemetry.
4. The function calculates the Discomfort Index (DI) and environmental status.
5. Processed readings are stored in Azure Cosmos DB.
6. Azure SignalR Service broadcasts real-time readings to the dashboard.
7. The dashboard displays live temperature, humidity, DI, status and trend information.
8. The `getReadings` Function provides historical data through the History API.
9. Event Grid triggers the humidity-alert Logic App when telemetry arrives.
10. The Logic App checks humidity conditions and sends email notifications.
11. The `silentDeviceAlert` Function checks whether telemetry has stopped for 10 minutes.
12. Azure Monitor detects the silent-device alert log and sends notifications through an Action Group.
13. IoT Hub routing archives raw telemetry in Azure Blob Storage.

## 3. Azure Resource Inventory

| Resource Name               | Resource Type              | Tier / Plan         | Region          |
| --------------------------- | -------------------------- | ------------------- | --------------- |
| ShafayetCC                  | Resource Group             | N/A                 | Korea Central   |
| ShafayetIOT                 | Azure IoT Hub              | Free                | Korea Central   |
| Dht22Fun                    | Azure Function App         | App Service Plan    | Korea Central   |
| shafayetsa                  | Storage Account            | Provisioning state  | Korea Central   |
| shafayet-cosmos-db          | Azure Cosmos DB            | Free Tier Discount  | Korea Central   |
| sensingcloud-signalr        | Azure SignalR Service      | Free_F1             | Korea Central   |
| DefaultWorkspace-...        | Log Analytics Workspace    | Pay-as-you-go       | [Verify region] |
| Application Insights        | Application Insights       | [Verify]            | Korea Central   |
| S26-Hanok-EmailAlert        | Logic App                  | Consumption         | Korea Central   |
| S26-SilentDevice-EmailAlert | Logic App                  | Consumption         | Korea Central   |
| S26-SilentDevice-AG         | Azure Monitor Action Group | N/A                 | Global          |
| S26-SilentDevice-Alert      | Azure Monitor Alert Rule   | Integration account | Korea Central   |

**Tags:** course = cloud-final, scenario = S26

## 4. Derived Metric and Environmental Status

The system calculates the Discomfort Index (DI) using temperature and relative humidity.

### DI Formula

[
DI = 0.81T + 0.01RH(0.99T-14.3)+46.3
]

Where:

- T = Temperature in Celsius (°C)
- RH = Relative Humidity (%)

The calculated DI is rounded to two decimal places.

### Environmental Status Classification

| DI Value     | Status     |
| ------------ | ---------- |
| DI < 68      | FRESH      |
| 68 ≤ DI < 75 | PLEASANT   |
| 75 ≤ DI < 80 | HUMID      |
| DI ≥ 80      | OPPRESSIVE |

### Test Vector Results

| Test Vector   | Temperature (°C) | Humidity (%) | Expected DI | Expected Status |
| ------------- | ---------------: | -----------: | ----------: | --------------- |
| Test Vector 1 |        **20 °C** |     **50 %** |   **65.25** | **FRESH**       |
| Test Vector 2 |        **29 °C** |     **75 %** |    **80.6** | **OPPRESSIVE**  |

## 5. Project Extension: C3 – Historical Data API and Chart

The selected extension is **C3 – History API + Chart**.

### What It Does

The extension allows users to retrieve and visualize historical temperature and humidity readings for the registered IoT device.

### How It Works

1. The `getReadings` Azure Function receives an HTTP request.
2. The API accepts the device ID as a query parameter.
3. The function retrieves historical records from Azure Cosmos DB.
4. The API returns up to 20 readings in JSON format.
5. The dashboard uses the returned readings to display temperature and humidity history charts.

### API Endpoint

```text
/api/readings?deviceId=*******
```

### Why This Extension Was Selected

This extension was selected because historical data visualization helps the customer understand environmental changes over time, identify temperature and humidity trends, and make better decisions about guest comfort at Hanok Guesthouse.

## 6. Problems Encountered and Solutions

### Problem 1: MQTT Authentication with Azure IoT Hub

**Problem:** Connecting the ESP32-S3 device to Azure IoT Hub required correct MQTT authentication and SAS token configuration.

**Solution:** Configured the device connection details, MQTT topic and TLS communication. Verified that telemetry messages were successfully received by Azure IoT Hub.

### Problem 2: Azure Function Dependency and Runtime Issues

**Problem:** The telemetry-processing Function encountered dependency and runtime configuration issues.

**Solution:** Corrected the Function App configuration, verified the Node.js runtime, and installed the required Azure Cosmos DB package.

### Problem 3: Logic App Email Alert Configuration

**Problem:** The Logic App initially had issues with the incoming Event Grid payload structure and email field expressions.

**Solution:** Corrected the trigger schema, configured the humidity condition and fixed the email subject and body expressions.

### Problem 4: Silent Device Detection

**Problem:** Detecting a device that stopped sending telemetry required tracking its last received reading.

**Solution:** Developed a timer-triggered Azure Function that checks the last telemetry timestamp, detects 10 minutes of inactivity, and sends a notification through a Logic App. Azure Monitor was also configured to detect the corresponding log event.

### Problem 5: Historical Data Retrieval

**Problem:** Historical readings needed to be retrieved for a specific IoT device.

**Solution:** Implemented the `getReadings` HTTP Function to query Cosmos DB using the device ID and return historical readings to the dashboard.

## 7. Demo Video

**Demo Video Link:** [Insert unlisted YouTube or Google Drive link]

The demonstration video is no longer than five minutes and shows:

1. Wokwi ESP32-S3 and DHT22 simulation.
2. Sensor telemetry being sent to Azure IoT Hub.
3. Azure Function processing incoming telemetry.
4. Data storage in Cosmos DB.
5. Real-time updates on the SenseCloud dashboard.
6. Historical temperature and humidity charts.
7. Humidity alert email notification.
8. Silent-device alert notification.

The video serves as a backup demonstration in case the live system demonstration fails during the examination.

## 8. Evidence Screenshots

The following screenshots demonstrate the successful implementation and operation of SenseCloud.

| No. | Screenshot                      | Filename                             |
| --: | ------------------------------- | ------------------------------------ |
|   1 | Wokwi Serial Monitor            | `01-wokwi-serial-monitor.png`        |
|   2 | Azure IoT Hub Messages Received | `02-iot-hub-messages-received.png`   |
|   3 | Blob Storage Archive            | `03-blob-storage-archive.png`        |
|   4 | Cosmos DB Document              | `04-cosmos-db-document.png`          |
|   5 | Azure Function Log Stream       | `05-processTelemetry-log-stream.png` |
|   6 | Live Dashboard                  | `06-dashboard-live-widget.png`       |
|   7 | Humidity Alert Email            | `07-humidity-alert-email.png`        |
|   8 | Azure Monitor Silent Alert      | `08-azure-monitor-silent-alert.png`  |
|   9 | Extension History Chart         | `09-extension-history-chart.png`     |
|  10 | Azure Remaining Credit          | `10-cost-management-credit.png`      |



## 9. Repository Structure

```text
cloud-final-2026512845/
│
├── firmware/
│   └── wokwi/
│       └── sketch.ino
│
├── functions/
│   ├── processTelemetry/
│   ├── getReadings/
│   └── negotiate/
│
├── dashboard/
│   └── index.html
│
├── logic-apps/
│   ├── README.md
│   ├── humidity-alert-workflow.json
│   └── silent-device-alert-workflow.json
│
├── docs/
│   ├── PROJECT_DOCUMENTATION.md
│   └── evidence/
│       ├── README.md
│       ├── 01-wokwi-serial-monitor.png
│       ├── 02-iot-hub-messages-received.png
│       ├── 03-blob-storage-archive.png
│       ├── 04-cosmos-db-document.png
│       ├── 05-processTelemetry-log-stream.png
│       ├── 06-dashboard-live-widget.png
│       ├── 07-humidity-alert-email.png
│       ├── 08-azure-monitor-silent-alert.png
│       ├── 09-extension-history-chart.png
│       └── 10-cost-management-credit.png
│
└── README.md
```

## 10. Security and Repository Hygiene

The repository must not contain:

- `local.settings.json`
- `node_modules/`
- SAS tokens
- Azure connection strings
- Function keys
- API keys
- Passwords or other secrets

