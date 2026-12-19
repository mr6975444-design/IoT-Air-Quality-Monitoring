# IoT-Based Air Quality & Pollution Monitoring Dashboard

## Overview

This project is a software-based simulation of an IoT air quality and pollution monitoring system developed using **Node-RED** and **FlowFuse Dashboard**.

It simulates environmental sensor readings and displays them on a live, interactive dashboard. The project demonstrates how IoT-based environmental monitoring systems can collect, visualize, and analyze air quality data.

## Features

- Simulated PM2.5 readings
- Simulated PM10 readings
- Temperature monitoring
- Humidity monitoring
- Simulated gas readings
- Live dashboard gauges
- Historical data visualization using line charts
- Air quality status indicator (Good, Moderate, Poor)
- PM2.5 alert demonstration
- Average PM2.5 calculation
- Average PM10 calculation
- Maximum PM2.5 calculation
- Minimum PM2.5 calculation
- CSV data logging
- Automatic data updates every 5 seconds

## Technologies Used

- Node-RED
- FlowFuse Dashboard
- JavaScript
- JSON
- CSV
- Node.js

## Project Structure

```text
IoT-Air-Quality-Monitoring/
│
├── README.md
├── air_quality_monitoring.json
└── air_quality_data.csv
```

## Dashboard

The dashboard displays:

- PM2.5 and PM10 readings
- Temperature and humidity values
- Simulated gas readings
- Live gauges
- Historical charts
- Air quality status
- Pollution alerts
- Statistical analysis of recent readings

## How to Run the Project

### Prerequisites

1. Install Node.js.
2. Install Node-RED.
3. Install the FlowFuse Dashboard package.

### Installation

Install the dashboard package in your Node-RED user directory:

```bash
npm install @flowfuse/node-red-dashboard
```

### Import the Flow

1. Start Node-RED.
2. Open `http://localhost:1880`.
3. Open the Node-RED menu.
4. Select **Import**.
5. Select the file `air_quality_monitoring.json`.
6. Import the flow.
7. Click **Deploy**.

### Open the Dashboard

Open the following address in your browser:

```text
http://localhost:1880/dashboard/page1
```

The dashboard will display automatically generated air quality readings.

## Sample Dataset

The file `air_quality_data.csv` contains sample simulated air quality readings.

The dataset includes:

- Timestamp
- PM2.5
- PM10
- Temperature
- Humidity
- Gas

**Note:** The CSV file contains example data for demonstration purposes.

## Working Principle

1. A Node-RED Inject node triggers the simulation periodically.
2. A Function node generates random environmental readings.
3. The generated values are processed using JavaScript functions.
4. The dashboard displays the readings using gauges and charts.
5. Air quality status and alerts are generated using simplified PM2.5 thresholds.
6. Statistical values are calculated from recent readings.
7. Readings can be stored in CSV format.

## Important Notes

- This project is currently a software-only simulation.
- No physical sensors or ESP32 hardware are connected.
- All sensor readings are randomly generated demonstration values.
- The air quality categories and alert thresholds are simplified demonstration logic, not official AQI calculations or health guidance.
- Gas readings are simulated raw values, not calibrated gas concentrations.
- The CSV dataset included in this repository is sample data, not a record of actual environmental measurements.

## Future Scope

- Integrate ESP32 microcontroller hardware.
- Connect physical air quality sensors.
- Implement MQTT communication.
- Add real-time environmental data collection.
- Implement calibrated air quality calculations.
- Store readings in a cloud database.
- Add remote monitoring and notifications.
- Develop mobile-friendly monitoring features.

## Author

**GitHub:** [mr6975444-design](https://github.com/mr6975444-design)

## License

This project is available for educational and demonstration purposes.

## Project Screenshots

### Node-RED Flow
![Node-RED Flow](screenshots/node-red-flow.png)

### Air Quality Monitoring Dashboard
![Air Quality Dashboard](screenshots/air-quality-dashboard.png)
