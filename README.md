# Arduino Assignment 1 — Smart Countdown

This project is a simple Arduino countdown program created for Assignment 1 in the **Programming C++ for Engineers Using Arduino** course at **Ghana Communication Technology University**.

## What it does

The program counts down from 5 to 1. For each number, it:

1. Prints `count: N` to the Serial Monitor.
2. Blinks the LED connected to digital pin 7 exactly `N` times.
3. Keeps the LED on for 500 milliseconds and off for 500 milliseconds for each blink.
4. Waits 2 seconds before moving to the next number.

After the final count, it prints **Countdown is Complete**.

## Hardware and software

- Arduino Uno
- LED connected to digital pin 7
- Arduino IDE

## Upload and run

1. Open the assignment's `.ino` sketch in the Arduino IDE.
2. Connect the Arduino Uno to your computer with a USB cable.
3. In the IDE, select **Tools → Board → Arduino Uno**.
4. Select the Arduino's port from **Tools → Port**.
5. Upload the sketch.
6. Open **Tools → Serial Monitor** and set the baud rate to **9600**.

## Concepts practiced

- Integer variables
- Functions with parameters (`flashled`)
- `for` loops
- Digital output with `pinMode()` and `digitalWrite()`
- Serial output with `Serial.begin()`, `Serial.print()`, and `Serial.println()`

## Author

**Benjamin Agalisi**  
Student ID: **2526401587**  
BSc Computer Engineering  
Software Development  
Ghana Communication Technology University
