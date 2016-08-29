## Requirements
### Input
The inputs to the interface are:
* Button to start tuning

### Output
Either a display or indicator lights to signal:
* Tuning in progress
* Tune pass
* Tune fail

## Interfaces
To/From the VX-1700:
* ALC - negative voltage to lower TX output power. Need to set to ~ -2.5v
* TX-REQ - instructs the radio to send CW

To/from the Codan 9350:
* TUNE - Starts the tuning cycle, indicates completion
* IND - Indicates completion status

Misc:
* Status LED
* Power in / out

## Hardware
Currently in development! 

![](https://raw.githubusercontent.com/lawrencebillson/VX-1700-Codan-9350-ICOM-Tuning-Adaptor/master/Vertex-Standard-VX-1700-to-Codan-9350-Interface.png)

## Pseudocode