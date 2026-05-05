Welcome to the Final-Project wiki!

# Final Project Online Design File

Group Members:

* Tom Beresnyak
* Brandon Rutland
* Patrick Faust

Date: 4/23/26



## Summary 

The purpose of this project was to design and implement an electronic system capable of automatically activating brake lights and turn signals on a bicycle. The system uses an accelerometer and user inputs to detect motion changes and trigger LED outputs that improve rider visibility and safety.

The system operates by reading acceleration data from an onboard sensor and processing it through a microcontroller to determine when the bike is braking. When a sufficient deceleration is detected, the brake lights are activated. Additional relay-controlled outputs allow manual control of lighting features.

The final system successfully demonstrated the ability to detect braking events and activate LEDs in real time. Sensitivity adjustments and signal filtering were required to ensure reliable performance under real riding conditions.


## Design Description

### Bicycle Design
<img width="1500" height="2000" alt="IMG_9763" src="https://github.com/user-attachments/assets/ddffd8a8-c10a-46df-a65f-a02aaad8aaef" />

### System Overview

The system follows a standard engineering pipeline:

* Sensor → Signal Processing → Decision Logic → Output (LEDs/Relays)

### Hardware Components

Sensors

* Adafruit ADXL345 Accelerometer
* Measures acceleration in 2 axes
* Used primarily for detecting braking (y-axis deceleration)

Microcontroller

* Arduino-compatible board
* Processes sensor data and executes logic

Outputs

* LEDs (brake lights)
* Relay modules (for expanded lighting control)

User Inputs

* Push buttons (manual override for relays)

### Circuit Design

Key Connections:

* Accelerometer connected via I2C (SDA/SCL)

* Relay pins:
* > Relay 1 → Pin 2
* > Relay 2 → Pin 3

* Button inputs:
* > Button 1 → Pin 4
* > Button 2 → Pin 6

* LED output:
* > Brake light → Pin 9

#### Schematic
<img width="890" height="632" alt="Updated schematic" src="https://github.com/user-attachments/assets/07849e94-25c9-407f-be01-55e0e1026f90" />

### Code

## Testing Results
