Welcome to the VX-1700-Codan-9350-ICOM-Tuning-Adaptor wiki!

## What is it?
This is a hardware/software project to interface Vertex Standard VX-1700 commercial radios with some existing antenna tuners I have around the house.

I'm planning on using it on an AT-130 (which is probably very similar to other ICOM units, e.g. the AT-120) and a Codan 9350.

## What's the status?
We're still at proof of concept stage. There's a few things on the TODO list

So far I've done some research into the gear:
* [VX-1700 inputs and outputs](https://github.com/lawrencebillson/VX-1700-Codan-9350-ICOM-Tuning-Adaptor/wiki/Vertex-Standard-VX-1700---ALC-and-Contol-Signal-Voltages)
* [ICOM AT130 Control signals and voltages](https://github.com/lawrencebillson/VX-1700-Codan-9350-ICOM-Tuning-Adaptor/wiki/ICOM-AT-130-Control-Signals)
* [Codan 9350 signals and tuning sequence](https://github.com/lawrencebillson/VX-1700-Codan-9350-ICOM-Tuning-Adaptor/wiki/Codan-9350-Inputs-and-Outputs)

Achievements:
* Made the AT-130 behave like a Codan 9350. [Details here](https://github.com/lawrencebillson/VX-1700-Codan-9350-ICOM-Tuning-Adaptor/wiki/Icom-AT-130-to-Codan-9350-interface)

## The to-do list
Next on my to-do list:
* Design the interface to go between the VX-1700 and the 9350 (or AT-130 pretending to be a 9350)
     * Chose a topology - there are some design decisions that need to be made
     * Design schematic
     * Build a test system
     * Layout board