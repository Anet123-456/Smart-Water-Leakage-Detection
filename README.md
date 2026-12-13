# 💧 SMART WATER LEAKAGE MONITORING SYSTEM
### An ESP32-Based IoT Water Leakage Detection and Monitoring System

## 1. Project Overview
The Smart Water Leakage Monitoring System is an IoT-based project designed to detect possible water leakage by continuously monitoring and comparing inlet and outlet water flow rates. Using an ESP32 microcontroller and water flow sensors, the system identifies unusual flow differences and provides alerts through an LCD display and buzzer. An Android application is also integrated for monitoring.

## 2. Aim and Objectives
- Develop an automatic water leakage detection system.
- Monitor inlet and outlet water flow continuously.
- Identify possible leakage through flow-rate comparison.
- Provide immediate alerts when unusual differences are detected.
- Minimise water wastage and improve water management.

## 3. Hardware Components
- ESP32 Microcontroller
- YF-S201 Water Flow Sensors
- 5V Relay Module
- Water Pump
- LCD Display
- 12V Buzzer
- Connecting Wires

## 4. Working Principle
1. Water flow sensors measure inlet and outlet flow rates.
2. The ESP32 receives and processes the sensor readings.
3. Both flow rates are compared.
4. If the difference exceeds the specified threshold, possible leakage is detected.
5. The buzzer and LCD provide leakage alerts.
6. The Android application supports system monitoring.

## 5. Project Design
The following section presents the system architecture, electrical connections and proposed physical model.

### 5.1 Block Diagram

### 5.2 Circuit Diagram

### 5.3 3D Model Design

## 6. Hardware Implementation
This section presents the assembled prototype and actual hardware implementation.

## 7. Software Flow and Logic
The software continuously reads sensor values, compares the flow rates and checks for possible leakage. Based on the detected condition, the system generates alerts or continues normal monitoring.

## 8. Working Demonstration
The working demonstration presents the system operation and leakage detection process.

## 9. Challenges Faced
- Integrating multiple hardware and communication components.
- Maintaining a stable power supply.
- Troubleshooting a damaged sensor received during the initial purchase.

## 10. Results and Observations
- Successfully demonstrated leakage detection through flow-rate comparison.
- Provided early warnings during testing.
- Continued operating after multiple leakage detections.
- Demonstrated the possibility of extending the system to multiple monitoring locations.

## 11. Future Scope
- Expand monitoring to multiple pipelines.
- Introduce improved remote monitoring.
- Implement data logging.
- Explore automatic water supply shut-off during leakage detection.

## 12. Project Documentation
Complete project documentation is available in the repository.

**Project Domain:** Internet of Things (IoT) | Embedded Systems | Water Conservation
