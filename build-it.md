## main board:

#### top side, populated:

![](https://c2.staticflickr.com/2/1917/44261531035_da61e0260e_k.jpg)

#### bottom side, populated, w/ teensy 3.2 attached:
![](https://c2.staticflickr.com/2/1967/44261529515_c1cce44567_k.jpg)

## firmware:

#### step 1): get the IDE + teensyduino add-on. 

- if you don’t have it already, you need to install the arduino IDE as well as the teensyduino add-on.

#### step 2): clone or download the firmware source code repository to your computer.

- clone from https://github.com/mxmxmx/CV2Midi or download the .zip file. use the master branch (which is the default); the develop and other branches contain code which may or may not contain bugs.

#### step 3): compile

- open the file called C2M_X.ino. now make sure you:

 - 1) select teensy 3.2/3.1 in `Tools > Board`. and
 - 2) select 120MHz optimized (overclock) in `Tools > CPU Speed`. and
 - 3) select Faster (= o2) in `Tools > Optimize` (teensyduino 1.34 and 1.35)
 - 4) hit compile ... and download to your board 

#### step 4): calibrate

- if this is a newly built module, proceed to [calibration](https://github.com/mxmxmx/CV2Midi/wiki/calibration).
