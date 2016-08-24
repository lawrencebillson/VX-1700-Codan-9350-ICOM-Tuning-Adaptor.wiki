From the [9350 information page](http://www.hfradiosales.com.au/codan_%20barrett_hf_radio_information/9350/9350_information_page.htm) we get these pinouts:

**15 pin D                         6 Pin Mil. Connector                    Configuration**
  
12, 13                            A                                                    +12VDC
  
14,15                             B                                                    Gnd
  
4                                    C                                                    Tune
  
5                                    D                                                    Scan
  
11                                  E                                                    Tuned Indicator
 

## Tuning cycle
As best as I can tell - this is how a 9350 and Codan radio communicate:
* The radio pulls the 'Tune' line low
* The antenna holds the 'Tune' and 'IND' lines low
* The radio sends RF down the line
* The antenna tunes
* The radio sends a pass or fail signal

The pass signal: IND = high, then Tune = high
The fail signal: Tune = high, then IND = high
