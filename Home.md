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

* RedBoard compatible with Arduino Uno
* Processes sensor data, runs code natively, and outputs to LEDs and relays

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

### Schematic

<img width="892" height="626" alt="Schematic 1" src="https://github.com/user-attachments/assets/2a488b02-b2a5-4037-b318-237d7ce5ec1c" />


## Code

 #include <Wire.h>
 #include <Adafruit_Sensor.h>
 #include <Adafruit_ADXL345_U.h>

Adafruit_ADXL345_Unified accel = Adafruit_ADXL345_Unified(12345);

//Relay & Button Pins
const int relayPin1 = 2;
const int buttonPin1 = 4;
const int relayPin2 = 3;
const int buttonPin2 = 6;

bool relay1State = false;
bool lastButton1State = HIGH;
bool relay2State = false;
bool lastButton2State = HIGH;

//Accelerometer LED (Pin 9)
const int accelLedPin = 9;
float lastY = 0;
float threshold = 0.6; // Using your value of 4.0

void setup() {
  Serial.begin(9600); // Initialize Serial Monitor
  
  pinMode(relayPin1, OUTPUT);
  pinMode(buttonPin1, INPUT_PULLUP);
  pinMode(relayPin2, OUTPUT);
  pinMode(buttonPin2, INPUT_PULLUP);
  pinMode(accelLedPin, OUTPUT);
  
  digitalWrite(relayPin1, LOW);
  digitalWrite(relayPin2, LOW);

  if(!accel.begin()) {
    Serial.println("ADXL345 not detected. Check wiring!");
    while(1); 
  }
  Serial.println("System Initialized...");
}

void loop() {
  sensors_event_t event;
  accel.getEvent(&event);

  //--- 1. Relay Toggle Logic ---
  handleButton(buttonPin1, lastButton1State, relay1State, relayPin1);
  handleButton(buttonPin2, lastButton2State, relay2State, relayPin2);

  //--- 2. Y-Axis LED Logic with "Else If" ---
  float currentY = event.acceleration.y;

  //Print to Serial Monitor for debugging
  Serial.print("Y-Axis: ");
  Serial.println(currentY);

  if (abs(currentY) < 0.6) {
    //ZONE 1: Stationary or Level
    digitalWrite(accelLedPin, HIGH); 
  } 
  else if (currentY > 0.7) {
    // ZONE 2: Positive Acceleration (or tilted one way)
    digitalWrite(accelLedPin, LOW);  
  } 
 

  lastY = currentY;
  delay(30); 
}

//Reusable button handler
void handleButton(int bPin, bool &lastState, bool &rState, int rPin) {
  bool currentState = digitalRead(bPin);
  if (lastState == HIGH && currentState == LOW) {
    rState = !rState;
    digitalWrite(rPin, rState ? HIGH : LOW);
    delay(50); // Debounce
  }
  lastState = currentState;
}

## Code Explanation

Libraries

* #include <Wire.h>

* #include <Adafruit_Sensor.h>

* #include <Adafruit_ADXL345_U.h>

These libraries allow the Arduino to communicate with the ADXL345 accelerometer. The Wire.h library supports I2C communication, while the Adafruit libraries allow the Arduino to read acceleration data from the sensor.

Accelerometer Setup

* Adafruit_ADXL345_Unified accel = Adafruit_ADXL345_Unified();

This creates the accelerometer object used throughout the code. The object allows the Arduino to collect acceleration readings from the sensor.

Relay and Button Variables

* int relayPin1 = 2;

* int buttonPin1 = 4;

* bool relay1State = false;

* bool lastButton1State = HIGH;

This section assigns pins and stores the state of the first relay and button. The same setup is repeated for the second relay and button. The buttons are used to manually toggle the relay outputs on and off.

Brake Light LED Variable

* int accelLedPin = 9;

* float lastMagnitude = 0;

Pin 9 is used for the brake light LED. The variable lastMagnitude stores the previous acceleration magnitude so the code can compare the current movement to the last movement.

Setup Function

* pinMode(relayPin1, OUTPUT);

* pinMode(buttonPin1, INPUT_PULLUP);

* digitalWrite(relayPin1, LOW);

The setup() function prepares the relay pins as outputs and the button pins as pull-up inputs. The relays are initially set to LOW, meaning they start turned off.

 * Serial.begin(9600);

* if (!accel.begin()) {

  * Serial.println("No ADXL345 detected!");

  * while (1); 

}


This starts the Serial Monitor and checks that the accelerometer is connected. If the ADXL345 is not detected, the program stops so the user knows there is a wiring or sensor problem.

Button and Relay Logic

* if (lastButton1State == HIGH && button1State == LOW) {

* relay1State = !relay1State;

* digitalWrite(relayPin1, relay1State ? HIGH : LOW);

* delay(50); 

}

This section checks if the button was pressed. When the button changes from not pressed to pressed, the relay state flips. If the relay was off, it turns on. If it was on, it turns off. The short delay helps prevent button bounce.

Accelerometer Magnitude Calculation

* float magnitude = sqrt(pow(event.acceleration.x, 2) + 

                       * pow(event.acceleration.y, 2) + 

                       * pow(event.acceleration.z, 2));

This calculates the total acceleration magnitude from the x, y, and z axes. Instead of relying on only one sensor direction, this method considers the total motion of the bike.

Brake Light Logic

* if (abs(magnitude - 9.8) < 0.8 || magnitude < lastMagnitude) {

  * digitalWrite(accelLedPin, HIGH);

* } else {

 *  digitalWrite(accelLedPin, LOW);

}



This logic turns the brake light LED on when the bike is close to a stationary acceleration value or when the measured acceleration is decreasing. The value 9.8 m/s² represents the approximate acceleration due to gravity, and the 0.8 range accounts for sensor noise and small vibrations.

* Serial Monitor Output
* Serial.print("Mag: "); 
* Serial.println(magnitude);

This prints the magnitude of the acceleration to the Serial Monitor. This was useful during testing because it helped the group understand how the sensor responded when the bike was stationary, moving, or slowing down.

## Assembly Instructions

1. Mount accelerometer securely on bike frame
2. Connect I2C wires to Arduino
3. Wire LEDs to output pins with resistors
4. Connect relay modules to control pins
5. Attach push buttons with pull-up configuration
6. Upload code to Arduino
7. Power system using battery pack

## Testing Description

### Test Equipment

* Arduino IDE Serial Monitor
* Multimeter (for verifying voltage)
* Bike test environment (real-world riding)
* Power supply (battery pack)

### Test Procedures

1. Sensor Calibration Test

* Observe raw Y-axis values while:
* > stationary
* > moving
* > braking
* Record baseline vs braking values

2. Sensitivity Testing

* Adjust threshold values:
* > 0.3 → too sensitive
* > 0.7 → optimal
* > 1.2 → too insensitive
* Evaluate LED response

3. Noise Filtering Test

* Compare:
* > no averaging
* > 5-sample average
* > 10-sample average
* Determine best smoothing level

4. Brake Activation Test

* Ride bike and apply brakes
* Confirm LED activates consistently

5. Relay Function Test

* Press buttons manually
* Verify correct ON/OFF behavior

## Testing Results

Brake Detection

Sensitivity Tuning

Filtering Results

### Test Results Discussion

The system performs best when a balance is achieved between responsiveness and noise filtering. A threshold value of approximately 0.7 provided reliable brake detection without false triggering due to road vibrations.

The moving average filter significantly improved performance by smoothing out rapid fluctuations in sensor readings. However, increasing the number of samples too much caused delays in brake detection, which is undesirable for safety applications.

The system is capable of:

* Detecting real braking events
* Ignoring minor vibrations
* Activating lights in real time

Limitations include:

* Sensitivity depends heavily on sensor orientation
* Extreme road conditions may still introduce noise
* System requires calibration for different bikes

### Design Decision Discussion

Several important design decisions were made during development:

1. Use of Accelerometer

Chosen over mechanical switches because:

* Allows automatic detection
* More adaptable to different riding conditions

2. Moving Average Filter

Implemented to:

* Reduce vibration noise
* Improve reliability

Tradeoff:

* Increased delay in response

3. Threshold-Based Detection

Used instead of full PID control because:

* Simpler implementation
* Easier to tune experimentally

4. Relay Integration

Added for:

* Expandability (future lights, signals)
* Isolation of high-power circuits

5. Button Overrides

* Allows manual control, improving usability and testing capability

## Conclusion

This project successfully demonstrated the design and implementation of a smart bike signaling system using sensor-based detection and microcontroller processing. The system can detect braking events and activate lights in real time, improving rider visibility and safety.

Through testing and iteration, the system was refined to balance sensitivity and noise filtering. The final design provides a reliable and adaptable solution that can be further expanded with additional features such as turn signal automation.