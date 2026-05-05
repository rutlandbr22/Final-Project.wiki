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

#include <Wire.h>

#include <Adafruit_Sensor.h>

#include <Adafruit_ADXL345_U.h>

Adafruit_ADXL345_Unified accel = Adafruit_ADXL345_Unified();

// Set 1: Pins and States

int relayPin1 = 2;

int buttonPin1 = 4;

bool relay1State = false;

bool lastButton1State = HIGH;

// Set 2: Pins and States

int relayPin2 = 3;

int buttonPin2 = 6;

bool relay2State = false;

bool lastButton2State = HIGH;

// Accelerometer LED

int accelLedPin = 9;

float lastMagnitude = 0;

void setup() {

  pinMode(relayPin1, OUTPUT);

  pinMode(buttonPin1, INPUT_PULLUP);

  digitalWrite(relayPin1, LOW);

  pinMode(relayPin2, OUTPUT);

  pinMode(buttonPin2, INPUT_PULLUP);

  digitalWrite(relayPin2, LOW);

  pinMode(accelLedPin, OUTPUT);

  Serial.begin(9600);

  if (!accel.begin()) {

    Serial.println("No ADXL345 detected!");

    while (1);

  }

}

void loop() {

  sensors_event_t event;

  accel.getEvent(&event);

  // --- PART 1: BUTTON & RELAY LOGIC ---

  int button1State = digitalRead(buttonPin1);

  int button2State = digitalRead(buttonPin2);

  if (lastButton1State == HIGH && button1State == LOW) {

    relay1State = !relay1State;

    digitalWrite(relayPin1, relay1State ? HIGH : LOW);

    delay(50); 

  }

  lastButton1State = button1State;

  if (lastButton2State == HIGH && button2State == LOW) {

    relay2State = !relay2State;

    digitalWrite(relayPin2, relay2State ? HIGH : LOW);

    delay(50);

  }

  lastButton2State = button2State;

  // --- PART 2: ACCELEROMETER LED LOGIC ---

  float magnitude = sqrt(pow(event.acceleration.x, 2) + 

                         pow(event.acceleration.y, 2) + 

                         pow(event.acceleration.z, 2));

  if (abs(magnitude - 9.8) < 0.8 || magnitude < lastMagnitude) {

    digitalWrite(accelLedPin, HIGH);

  } else {

    digitalWrite(accelLedPin, LOW);

  }

  lastMagnitude = magnitude;

  Serial.print("Mag: "); 

  Serial.println(magnitude);
  
  delay(100); 
}

## Testing Results
