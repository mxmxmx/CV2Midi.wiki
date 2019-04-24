The module features a basic **"learn" mode**, which can be used to reconfigure 

- midi-channel (per channel), 
- a channel's default note-number (= whatever corresponds to 0V), and 
- the behaviour of the secondary CV input/knob (make it send CC rather than velocity). 

as things are, when listening to incoming midi messages, the module will adjust either midi channel and the channel default pitch (if receiving note-on messages) **and/or** midi channel and CC control numbers (0-127) (if receiving CC messages); any other message type will be ignored. 

"learn" mode is entered by (simply) hitting the learn button during normal operation. select a channel by pressing the button (repeatedly). double-click to arm a channel:

- **channel select**: pressing the learn button will cycle through the 5 channels

- **arm channel**: double-click. the channel LED will start flashing and listen to incoming midi messages. (press the button again to disarm the channel).

- **exit/save**: long-press

- to **reset** the module to defaults (note/velocity): in normal operation, press the learn button for ca. 7 seconds or so (until the LED next to the button lights up). release the button.

## note
when re-mapping the secondary CV inputs/knobs to some control change message, the module simultaneously sets a **fixed velocity value** for that channel, based on the position of the knob (so you typically don't what to have a CV source plugged into the velocity input while doing this): turn it all the way up for 127, center-position for ~60 velocity, or all the way down to make it 0 (this will essentially silence the channel as far as note-on messages are concerned, ie only make it output CC).

the default settings are: 

- channel 1: midi channel 1 / note number 60 / velocity
- channel 2: midi channel 2 / note number 60 / velocity
- channel 3: midi channel 3 / note number 60 / velocity
- channel 4: midi channel 4 / note number 60 / velocity
- channel 5: midi channel 5 / note number 60 / velocity

NB: these values can be adjusted in [C2M_options.h](https://github.com/mxmxmx/CV2Midi/blob/master/software/C2M_X/C2M_options.h)
