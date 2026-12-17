# Project Day 3 - Button-Controlled LED

## 1. Project Overview

This project demonstrates how to use a push button as a digital input to control an LED using an Arduino Uno.

The LED turns ON when the button is pressed and turns OFF when the button is released.

The project was developed and tested using the Wokwi online simulator.

## 2. Objectives

- Understand digital inputs and outputs.
- Learn how push buttons work.
- Understand HIGH and LOW logic states.
- Use the Arduino `INPUT_PULLUP` configuration.
- Read input signals using `digitalRead()`.
- Apply `if` and `else` conditional statements.

## 3. Components Used

- Arduino Uno
- Push button
- Red LED
- Wokwi online simulator

## 4. Circuit Connections

| Component | Arduino Pin |
|---|---|
| Push button | Digital pin 2 |
| Push button other terminal | GND |
| LED anode (+) | Digital pin 13 |
| LED cathode (-) | GND |

**Note:** For a physical circuit, use a 220Ω–330Ω current-limiting resistor in series with the LED.

## 5. How It Works

The Arduino uses its internal pull-up resistor to read the button state.

- Button released: HIGH
- Button pressed: LOW
- When the button is pressed, the LED turns ON.
- When the button is released, the LED turns OFF.

## 6. Source Code

The Arduino program is available in `sketch.ino`.

The circuit configuration is available in `diagram.json`.

## 7. Simulation

Simulation platform: Wokwi

Wokwi Project Link: https://wokwi.com/projects/483664390596543489

## 8. Test Results

| Test | Expected Result | Status |
|---|---|---|
| Button released | LED OFF | PASS |
| Button pressed | LED ON | PASS |
| Button released again | LED OFF | PASS |

## 9. Skills Learned

- Arduino programming
- Digital input and output
- Push button interfacing
- Internal pull-up resistors
- Conditional statements
- Basic circuit design and simulation

## 10. Future Improvements

- Implement LED toggle functionality.
- Learn button debouncing.
- Add multiple buttons and LEDs.
- Build more advanced embedded systems projects.

---

**Project Status:** Successfully simulated in Wokwi.

**Learning Stage:** Beginner Embedded Systems Engineering.
