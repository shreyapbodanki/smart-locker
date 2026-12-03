# Personal Smart Locker

ECE 2804 Integrated Design Project at Virginia Tech.
Shreya Bodanki and Vishnu Ramesh.

<p align="center">
  <img src="SL_Physical_Configuration.png" alt="Smart locker on the breadboard with keypad, servo and 9 V battery" width="450">
</p>

A keypad-controlled locker built on a bare ATmega328P (16 MHz) that runs from a 9 V battery through an MCP1702 5 V regulator. It uses no libraries. The servo PWM, EEPROM access, sleep and SHA-256 are all written against the registers.

## Features
- **Keypad on one analog pin.** All 12 keys are read through a resistor ladder on A0, averaged and debounced.
- **Servo lock.** Timer1 generates the 50 Hz PWM. An IRFZ44N cuts the servo's power between moves.
- **Blocked motor detection.** A 1 Ω shunt on A1 measures servo current. If the current stays high for 300 ms, the servo returns to its last position, so a blocked lock stays unlocked and a blocked unlock stays locked.
- **Power-down sleep.** The chip sleeps after 10 s idle and wakes on the lock button (INT0) or a keypress (PCINT8 on A0, keys 1 to 6). The brown-out detector and analog comparator are off during sleep. The meter reads 0.1 µA asleep, which is its resolution limit.
- **Low battery alert.** A divider is switched in by a TP0606 MOSFET only while measuring. The chip warns below 7.2 V.
- **Status LEDs and buzzer.** Green means unlocked, red means wrong code, and both mean reprogramming. Each state has its own buzzer pitch.
- **Secure password storage.** A salted SHA-256 hash, stretched 100 rounds, is stored in EEPROM, never the PIN itself. The hash is implemented from FIPS 180-4 and checked against the "abc" test vector at every boot.
- **Auto lock.** The locker locks itself 5 s after unlocking.

## Usage
- Default PIN is `1234`. Enter the 4 digits, then `#`.
- `*` clears the entry.
- To set a new PIN, unlock first, then press `*` twice, enter 4 digits and `#`. The locker saves it and locks itself.
- Flashing over ISP erases the EEPROM, so the PIN resets to 1234.

## Files
- `smart_locker.ino` is the full sketch.
- `SL_schematic.png` is the circuit schematic.
- `SL_Physical_Configuration.png` is a photo of the built board.
