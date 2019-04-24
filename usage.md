### first things first:

- before using the module, make sure it's properly [calibrated](https://github.com/mxmxmx/CV2Midi/wiki/calibration).
- also make sure you have a suitable midi/TRS cable, [such as this one](https://www.arturia.com/store/accessories/beatstepproreplacementcablekit) (ie, the "grey" ones).
- finally, make sure the module is set to the correct "type A/B"-setting to work with your midi device / adapter cable (that's the A/B switches on the back of the module)

### basic usage:

... is simple: there's five channels, each with (from left to right): 

   - a trigger input, 
   - primary CV input (pitch) (-/+ 5V), 
   - and secondary CV input (10VPP) + offset (velocity). 

where both CV inputs track V/oct. highlighted below is channel #1: 

![](https://c2.staticflickr.com/8/7903/46824572161_924fb54f63_k.jpg) <!-- .element style="border: 0; background: white; box-shadow: None" -->


each channel is basically a **sample+hold stage**, so to send a note from, say, channel 3, patch a **clock signal** into channel 3's trigger input (that's the leftmost jack) and **turn up** the velocity pot (zero velocity notes won't be sent, and neither will the corresponding channel LED light up if/when hit by a trigger). if using the default settings (see below), this should send a note (note number 60) on midi channel **3**, 60 being the default note number (= 0V); the velocity will depend on the potentiometer setting.  

to send, say, midi note number 48, the straightforward way would be to patch -1V into the pitch input; the alternative is to set the default pitch (0V) to note number 48 using the [learn mode](https://github.com/mxmxmx/CV2Midi/wiki/learn), which you'd also use to change the midi channel.

**NB**: note-off messages (or technically, 0 velocity messages) are sent on the _falling_ edge of the clock signal; the duty-cycle of a/your clock signal thus makes a difference to the sounding of a note.

### the default settings are:

channel 1: midi channel 1 / note number 60 / velocity

channel 2: midi channel 2 / note number 60 / velocity

channel 3: midi channel 3 / note number 60 / velocity

channel 4: midi channel 4 / note number 60 / velocity

channel 5: midi channel 5 / note number 60 / velocity

### advanced usage:

to change the default settings, see [here](https://github.com/mxmxmx/CV2Midi/wiki/learn) for how to use the "learn" mode. alternatively, you may want to take a look at the [code](https://github.com/mxmxmx/CV2Midi/blob/master/software/C2M_X/APP_CV2MIDI.ino) and change the channel behaviour in the firmware.



