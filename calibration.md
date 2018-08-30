## calibration

before using it, the module has to be calibrated, which is easy. you'll need a (ideally precise) voltage source (like o_C) and a patch-cable.

### procedure

#### enter calibration mode:
- 1. make sure **no** cables are plugged in and turn all the knobs to **zero** (fully CCW).
- 2. push down the "learn" button _while _powering up the module. the LED next to the "learn" button should light up: the module is in calibration mode.
#### calibration:
- 3. once in calibration mode, push the "learn" button once: the 5 LEDs next to the trigger/gate inputs will light up in sequence ( = calibrating the offsets).
- 4. next, we'll calibrate V/oct (using the voltage source) by feeding the module 1V and 3V: 
  - 1V: push the "learn" button again (only the top-most LED will light up) = feed the top-most pitch input (= channel 1) **1.000V. **
  - 3V: push the "learn" button again (the three top-most LED will light up) = feed the top-most pitch input (= channel 1) **3.000V. **
#### exit + save:
- push the "learn" button one more time to save + exit. power-cycle the module, done.