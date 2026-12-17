# Project 02: Traffic Light Controller

## 1. Project Overview

This project uses an Arduino Uno to control a traffic light system with three LEDs: red, yellow, and green.

The system changes the lights in a programmed sequence.

## 2. Project Objectives

- Learn to control multiple LEDs independently.
- Understand digital output pins.
- Practice sequential programming.
- Learn to control timing using `delay()`.

## 3. Components Used

| Component | Quantity |
|---|---:|
| Arduino Uno | 1 |
| Red LED | 1 |
| Yellow LED | 1 |
| Green LED | 1 |
| 220 Ω resistor | 3 |

## 4. Pin Connections

| LED | Arduino Pin |
|---|---:|
| Red | 13 |
| Yellow | 12 |
| Green | 11 |

Each LED has its own current-limiting resistor. All LED cathodes connect to GND.

## 5. Working Principle

The Arduino controls the LEDs in this sequence:

1. Red LED ON for 5 seconds.
2. Green LED ON for 5 seconds.
3. Yellow LED ON for 2 seconds.
4. The sequence repeats continuously.

Only one LED is ON at a time.

## 6. Programming Concepts Learned

- `pinMode()` — Configures output pins.
- `digitalWrite()` — Turns LEDs ON or OFF.
- `delay()` — Controls timing.
- `setup()` — Runs once at startup.
- `loop()` — Repeats the traffic light sequence.

## 7. Simulation and Testing

**Platform:** Wokwi

**Microcontroller:** Arduino Uno

**Test result:** Successful. The simulated LEDs changed in the expected red → green → yellow sequence.

This project was tested in simulation, not on physical hardware.

## 8. Skills Developed

- Multiple digital output control.
- Basic circuit connections.
- Current-limiting resistor usage.
- Sequential programming.
- Timing and logic control.

## 9. Future Improvements

- Add a pedestrian crossing button.
- Add a pedestrian signal.
- Introduce a countdown display.
- Improve timing and safety logic.

## 10. Project Status

Completed — simulation tested successfully.
