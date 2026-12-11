# Soil Moisture Monitoring System

## Project Overview
This project demonstrates sensor-based output control using Arduino UNO in the Wokwi simulator.

A potentiometer is used to simulate an analog soil moisture sensor. The Arduino reads the analog input and automatically controls an LED based on the sensor reading.

## Components Used
- Arduino UNO
- Potentiometer
- LED
- 220Ω resistor

## Circuit Connections

| Component | Arduino UNO Pin |
|---|---|
| Potentiometer VCC | 5V |
| Potentiometer GND | GND |
| Potentiometer SIG | A0 |
| LED Anode (+) | D13 through 220Ω resistor |
| LED Cathode (-) | GND |

## Working Principle
1. The Arduino reads the analog input from the potentiometer.
2. The sensor reading is checked every 2 seconds.
3. If the reading is above 500, the LED turns ON.
4. If the reading is 500 or below, the LED turns OFF.

## Software Used
- Arduino IDE
- Wokwi Simulator

## Expected Output
- Reading above 500: LED ON.
- Reading at or below 500: LED OFF.

## How to Run
1. Open the project in Wokwi.
2. Start the simulation.
3. Rotate the potentiometer to change the analog reading.
4. Observe the LED response in the circuit.
5. Open the Serial Monitor to view sensor readings.

## Project Outcome
Successfully implemented sensor reading at regular intervals and automatic output control based on the sensor input.

**Note:** The potentiometer is used to simulate soil moisture sensor readings. It does not measure actual soil moisture.