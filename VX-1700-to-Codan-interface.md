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

## Hardware
TBA - This hasn't even been prototyped or tested yet

## Pseudocode