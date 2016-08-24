# Interface between an ICOM AT-130 and a Codan Radio
So I only need to build a single interface for my VX-1700, I'm standardising on the Codan 9350 signalling. This means I need to convert the signalling from my AT-130 into the same format that Codan use.

This has a side benefit - I'll be able to use my AT-130 directly with an old Codan radio I have. Neat.

# Hardware
Plan is to use an ATTiny85. I'll probably knock up a prototype with an Arduino.

# IO
From the Codan radio:
* TUNE = Input and Output
* IND = Tuning indicator

From the AT-130
* Start = Start tuning
* Key = Send CW to me please!

# Pseudocode
Loop forever:
* Wait for TUNE = low
1. Set TUNE = low
2. Set IND = low
3. Set START = low for 20ms
* Wait (while KEY = low) and (timer is less than 15 seconds)
* If timer is longer than 15 seconds:
1. Set TUNE= high
2. Sleep 50ms
3. Set IND = high
* If timer is shorter than 15 seconds:
1. Set IND = high
2. Sleep 50ms
3. Set TUNE = high


  