# Software dependencies

The original verified build reported 11,866 bytes of flash and 1,304 bytes of SRAM in the optimized firmware. These values are historical observations; compiler and library versions can change the result. Exact installed version numbers were not recorded.

| Tool / library | Purpose | Installation |
| --- | --- | --- |
| Arduino IDE | Build, upload, serial monitor | Arduino IDE |
| Arduino AVR Boards | UNO / ATmega328P compiler and core | Boards Manager |
| Wire | I2C bus for LCD | Bundled with Arduino AVR core |
| LiquidCrystal_I2C | 16×2 I2C LCD at address 0x27 | Library Manager; choose a compatible implementation exposing init(), backlight(), print(), write(), clear(), setCursor() |
| Stepper | 28BYJ-48 motor sequencing | Library Manager / Arduino standard Stepper library |
| math.h | sqrt(), ceil(), log(), fabs() | AVR compiler standard library |
| avr/pgmspace.h | PROGMEM and flash access | AVR compiler bundled with the board core |
| OpenSCAD (optional) | Edit mechanical design | Only required if modifying prototype.scad |
| STL slicer (optional) | Prepare printable geometry | Only required if printing |

No Python, external server, RTOS or internet connection is required to run the uploaded firmware. Third-party library source is not bundled; the Arduino IDE dependency installation step is required on a new machine.
