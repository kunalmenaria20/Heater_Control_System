# Heater Control System (ESP32)

A temperature-based heater control system using an **ESP32**, **DS18B20 temperature sensor**, and a state machine approach.  
The system uses timer interrupts for non-blocking temperature checks and controls a heater (LED in simulation) based on temperature thresholds.

---

## Features
- 5 operational states:
  - Idle
  - Heating
  - Stabilizing
  - Target Reached
  - Overheat
- Configurable temperature thresholds
- Non-blocking temperature measurement using `Ticker`
- Easy-to-adapt code for real heater control

---

## Circuit Diagram
You can simulate this project on Wokwi:  
[🔗 Wokwi Simulation Link](https://wokwi.com/projects/439300417385564161)

---

## Hardware Required
- ESP32 Development Board
- DS18B20 Temperature Sensor
- LED or heater
- 4.7kΩ resistor (for DS18B20 data line)
- 220Ω resistor (for LED)
- Jumper wires

---

## Libraries Required
Listed in `libraries.txt`:
- OneWire
- DallasTemperature

Install them from Library Manager.

---

## Example Serial Output
**CIRCUIT**
![Wokwi Circuit](Screenshots/circuit.png)

**IDLE**
![Wokwi Circuit](Screenshots/idle.png)

**HEATING**
![Wokwi Circuit](Screenshots/heating.png)

**TARGET REACHED**
![Wokwi Circuit](Screenshots/targetreached.png)

**OVERHEATING**
![Wokwi Circuit](Screenshots/overheat.png)


