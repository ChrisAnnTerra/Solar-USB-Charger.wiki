# Problems
There are multiple problems with the current build of the board and schematic version. 

## Schematic v1
There are some fixes and improvements that can easily be made to the schematic. The first is that when designing the circuitry for the solar charge ic (BQ24210) the circuitry for pin 9 and pin 7 got swapped. Additionally, instead of just switching the circuitry on these pins pin 7 could be tied to ground so it is in the low state. Another improvement would be to move the capacitors on the solar input to after the input switch along with adding a diode before the switch on the solar input. 

## PCB v1 Build
The current build of the project has the boost IC on backward which makes the output circuitry useless. It would also be good to acquire a better battery as the one we have for testing is not quality. With a new battery, a battery holder would also be good to obtain. 

The solar input works with 5v from a power supply/USB powered but because of the problem in the schematic that switched pins 7 and 9 the solar/battery tracking mode that is used does not get enabled. While fixing the schematic will improve future boards, it is possible to cut some traces and reroute using jumper wires. 