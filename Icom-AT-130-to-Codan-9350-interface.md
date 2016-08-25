# Interface between an Icom AT-130 and a Codan Radio
So I only need to build a single interface for my VX-1700, I'm standardising on the Codan 9350 signalling. This means I need to convert the signalling from my AT-130 into the same format that Codan use.

This has a side benefit - I'll be able to use my AT-130 directly with an old Codan radio I have. Neat.

# Hardware
This hasn't been tested, but I'm planning on testing based on this schematic:
![Schematic for AT-130 to Codan 8528 9323 NGT HF radio](https://raw.githubusercontent.com/lawrencebillson/VX-1700-Codan-9350-ICOM-Tuning-Adaptor/master/AT130-to-Codan-Interface/Icom-AT-130-to-Codan-HF-Radio-Tuner-Adaptor.png)

This is designed in Upverter - feel free to fork the project if you like. The link is here: [Upverter Project](https://upverter.com/lawrencebillson/82cf78b241895d50/Icom-AT-130-to-Codan-HF-Radio-Tuner-Adaptor/)

# IO
From the Codan radio:
* TUNE = Input and output (normally pulled to +5 from the Codan)
* IND = Input to the radio (normally pulled to +5 from the Codan)

From the AT-130
* Start = Start tuning (normally pulled to +5v from the AT-130)
* Key = Send CW to me please (open collector, seems to need an external pullup resistor)

# Pseudocode

Loop forever:
* Does TUNE = low ?
     1. Set TUNE and IND to be outputs
     2. Set TUNE = low
     3. Set IND = low
     4. Set START = low for 20ms
     5. Wait (while KEY = low) and (timer is less than 10 seconds)
          1. Flash the status LED slowly
     6. If timer is longer than 10 seconds (tune fail):
          1. Set TUNE= high
          2. Sleep 50ms
          3. Set IND = high
          4. Blink the LED fast (use the PWM?)
     7. If timer is shorter than 10 seconds:
          1. Set IND = high
          2. Sleep 50ms
          3. Set TUNE = high
          4. Set the LED on
     8. Sleep for 500ms
     9. Set TUNE and IND to be inputs
* end loop


  