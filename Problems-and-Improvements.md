# Problems
There are multiple problems with the current build of the board and schematic version. 

## Schematic
There are some problems and improvements that can be made to the schematic that are easily done. The first is that when designing the circuitry for the solar charge ic (BQ24210) the circuitry for pin 9 and pin 7 got swapped. Additionally instead of just switching the circuitry on these pins pin 7 could be tied to ground so it is in the low state. Another improvement would be to move the capacitors on the solar input to after the input switch along with adding a diode before the switch on the solar input. 

## Current Build
The current build of the project has the boost ic on backwards which makes the output circuitry useless. It would also be good to acquire a better battery as the one we have for testing is not quality. With a new battery a battery holder would also be good to obtain. 

The solar input works with 5v from a power supply/usb powered but because of the problem in the schematic that switched pins 7 and 9 the solar/battery tracking mode that is uses do not get enabled. The fix to this is just making the fix to the schematic and making a new board although it probably would be possible to cut some traces and make some jumper wires to fix this for testing and temporary usage. 