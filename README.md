# IoT-Enabled Smart Alcohol Sensing and Engine Control with GPS/GSM Alerts

## Project Overview
This project improves vehicle safety by detecting alcohol consumption before driving. If alcohol is detected, the engine ignition is disabled and an alert message containing the vehicle's GPS location is sent through GSM.

## Features
- Alcohol Detection using MQ-3 Sensor
- Engine Lock Control
- GPS Location Tracking
- GSM Alert Messages
- Real-Time Monitoring

## Components Used
- Arduino Uno
- MQ-3 Alcohol Sensor
- GPS Module
- GSM Module
- Relay Module
- Buzzer
- Power Supply

## Working
1. Driver breath is detected by MQ-3 sensor.
2. If alcohol level exceeds the threshold:
   - Engine start is blocked.
   - Buzzer alert is activated.
   - GPS location is obtained.
   - SMS alert is sent through GSM.
3. If alcohol is not detected, the engine can start normally.

## Applications
- Vehicle Safety Systems
- Fleet Management
- Accident Prevention
- Smart Transportation

## Authors
Sharmila A