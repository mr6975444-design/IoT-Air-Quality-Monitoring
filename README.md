# IoT-Air-Quality-Monitoring
A Node-RED based simulated IoT air quality monitoring dashboard
# IoT-Based Air Quality & Pollution Monitoring Dashboard

## Overview
A software-based simulation of an IoT air quality monitoring system built using Node-RED and FlowFuse Dashboard.

The project simulates environmental readings and displays them through a live dashboard.

## Features
- Simulated PM2.5 and PM10 readings
- Temperature and humidity monitoring
- Simulated gas readings
- Live dashboard gauges
- Historical line charts
- Air quality status indicator
- PM2.5 alert demonstration
- Average, maximum, and minimum PM2.5 analysis
- Average PM10 analysis
- CSV data logging

## Technologies Used
- Node-RED
- FlowFuse Dashboard
- JavaScript
- JSON
- CSV

## Dashboard
The dashboard displays simulated readings, status indicators, alerts, statistics, and historical charts.

## How to Run
1. Install Node.js and Node-RED.
2. Install `@flowfuse/node-red-dashboard`.
3. Open Node-RED at `http://localhost:1880`.
4. Import `air-quality-flow.json`.
5. Deploy the flow.
6. Open `http://localhost:1880/dashboard/page1`.

## Important Note
This is currently a software-only simulation. No physical sensors or ESP32 hardware are connected. All readings are randomly generated demonstration values.

The PM2.5 status categories and alert threshold are simplified demo logic, not official AQI calculations or health guidance. Gas readings are raw simulated values, not calibrated gas concentrations.

## Future Scope
- Connect ESP32 hardware.
- Integrate physical air quality sensors.
- Add MQTT-based sensor communication.
- Implement calibrated air quality calculations.
- Add cloud storage and remote monitoring.
