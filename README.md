# Automatic Guitar Tuner with Arduino

**Course:** Microprocessors and Microcontrollers — Midterm Project, Group A / Project 11  
**Student:** Yasemin Özkan — 24040102010  
**Intended public repository:** https://github.com/yasemin232/Automatic-Guitar-Tuner

## Project overview

An Arduino UNO samples an analog microphone signal, estimates the fundamental frequency of a selected guitar string with normalized autocorrelation, compares the measured pitch with its reference, and displays the state on a 16×2 LCD. Three buttons select a string and start or stop measurement. A ULN2003 driver controls a 5 V geared stepper motor in small, bounded increments. The printed enclosure houses the electronics.

This submission contains the Guitar10.1 firmware used for the working electronic prototype. Guitar11, mentioned in the report, was a proposed future revision and is not included as a second runnable sketch. Version 10.1 is the firmware to build and demonstrate.

## Files

- `BenchFirmware/Guitar10/Guitar10.ino` — final working Arduino sketch (Guitar10.1).
- `Hardware/Wiring.svg` — labeled electrical interconnection diagram.
- `Hardware/Wiring.md` — complete pin assignments, power wiring and hardware list.
- `Mechanical/` — original five printable STL designs, editable OpenSCAD source, and print notes.
- `Guitar10_1_Project_Report (1).pdf` — five-page project report, supplied by the student without changes.
- `TESTING.md` — reproducible bench checks and known limitations.
- `DEPENDENCIES.md` — required Arduino tools and libraries.

The student must add the actual demonstration video to this folder before final submission.

## Software setup

1. Install Arduino IDE and the Arduino AVR Boards package.
2. Install the libraries in DEPENDENCIES.md. In Library Manager, the LCD library must provide `LiquidCrystal_I2C(address, columns, rows)`, `init()` and `backlight()`.
3. Connect the Arduino UNO to the computer via USB. With power disconnected, wire the components according to Hardware/Wiring.md and Hardware/Wiring.svg.
4. Open `BenchFirmware/Guitar10/Guitar10.ino`.
5. Select **Tools > Board > Arduino AVR Boards > Arduino Uno** and the detected serial port.
6. Click Verify, then Upload. Open Serial Monitor at 115200 baud for diagnostics if needed.
7. Power the motor separately with the regulated 5 V adapter. The Arduino and driver must share GND; do not join the independent positive supply rails.

## Operation

| Control | Function |
| --- | --- |
| Left (D2) | Select previous string; stops active tuning |
| Middle (D3) | Start / stop tuning |
| Right (D4) | Select next string; stops active tuning |

| Guitar string | Note | Reference (Hz) |
| --- | --- | ---: |
| 6 (thickest) | E2 | 82.41 |
| 5 | A2 | 110.00 |
| 4 | D3 | 146.83 |
| 3 | G3 | 196.00 |
| 2 | B3 | 246.94 |
| 1 (thinnest) | E4 | 329.63 |

Select the string and press the middle button. Pluck the open string or use a reference tone for a motor-disconnected bench demonstration. The selected reference is displayed. The interface indicates LOW (flat), HIGH (sharp), OK (within ±5 cents), Checking, or Play string. When an accepted measurement is within tolerance, firmware stops the motor. Press the middle button to stop an ongoing session.

## Test and safety

The electrical bench tests are documented in TESTING.md and the report. The firmware bounds movement to 10 groups, 120 total steps and a nominal 30-second session. These software limits do not guarantee mechanical safety. The motor direction is fixed in software and must be calibrated for each mounting/string arrangement. The rigid coupler has no torque limiter. Do not demonstrate on a valuable guitar. For bench tests keep the motor detached from a tuning peg; for mechanical tuning use a low-cost string fixture only after direction, alignment, torque limits and stopping behavior have been verified. Do not use force on the peg. A mechanical cutoff switch was planned but is not installed in the documented prototype.

## Submission

Use the actual operating-prototype video (show the student's face and correct operation; no more than 30 seconds, 720p, 60 fps). Add it to the root of this folder. Publish the same complete folder to the public GitHub repository linked above, then compress the entire folder into a single ZIP and upload that ZIP through ALMS. Verify the repository URL is real, public and opens the submitted contents. Print the provided five-page report double-sided and sign it for presentation.
