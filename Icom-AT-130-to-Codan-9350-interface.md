# Interface between an ICOM AT-130 and a Codan Radio
So I only need to build a single interface for my VX-1700, I'm standardising on the Codan 9350 signalling. This means I need to convert the signalling from my AT-130 into the same format that Codan use.

This has a side benefit - I'll be able to use my AT-130 directly with an old Codan radio I have. Neat.

# Hardware
Plan is to use an ATTiny85. I'll probably knock up a prototype with an Arduino.

# Pseudocode

Loop forever:

  Wait for TUNE = low
  
