# Smart Indoor Automation System (Arduino)

An Arduino-based system that monitors indoor conditions with motion, light, temperature and humidity sensors, and automatically controls a light through a relay. It also runs a lightweight logistic (sigmoid) scoring model on the device and compares its decisions with the rule-based controller in real time.

## Hardware

| Component | Purpose | Pin |
|---|---|---|
| Arduino Uno | Microcontroller | |
| PIR sensor | Motion detection | D2 |
| DHT11 | Temperature and humidity | D3 |
| LDR | Ambient light level | A0 |
| Relay module | Switches the light | D8 |

## How it works

1. Every 2 seconds the Arduino reads the PIR, LDR and DHT11 sensors.
2. The LDR reading is classified as **Bright**, **Moderate** or **Dark**.
3. **Rule-based control:** the relay is switched when motion is detected and the LDR reading is above 600.
4. **On-device scoring model:** motion and normalised light level are combined in a weighted sum and passed through a sigmoid function to give a probability. A probability above 0.6 counts as a positive decision.
5. The model's decision is compared with the rule-based decision, and the running agreement rate is printed as accuracy.
6. All readings and decisions are printed to the Serial Monitor.

## Sample Serial output

```
--------------------------------------
   REGRESSION MODEL OUTPUT
--------------------------------------
PIR Sensor (Motion Detection) : Detected
LDR Sensor (Light Intensity)  : 720  -> BRIGHT
Temperature (DHT11)           : 28.0 C
Humidity (DHT11)              : 61.0 %

[Machine Learning Decision]
Predicted Probability         : 0.12
Final Output (Relay Control)  : ...
Model Accuracy                : ... %
```

## Tech Stack

Arduino (C++), DHT sensor library, Serial Monitor

## Repository Structure

```
AI_Light_Regression_Arduino/
  SmartIndoorSystem.ino   # Sensor reading, scoring model and relay control
```

## How to run

1. Install the **DHT sensor library** (Adafruit) in the Arduino IDE.
2. Wire the sensors and relay to the pins listed above.
3. Open `AI_Light_Regression_Arduino/SmartIndoorSystem.ino`, then upload it to the board.
4. Open the Serial Monitor at **9600 baud**.

## Future improvements

- Drive the relay directly from the model's prediction
- Use temperature and humidity as model inputs (e.g. fan control)
- Train the model weights from logged sensor data
- Add Wi-Fi monitoring with an ESP32

---
**Author:** Bhavini Verma, B.Tech ECE, VIT Vellore
