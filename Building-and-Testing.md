# BUILDING
The building of the PCB was fairly straight forward. All we did was use the solder mask to apply solder, then follow the schematic to put the ICs in the correct place. The only setback was some missing parts, which were fixed by using the leftover parts from Christian's power project. A pick and place machine was used for all of the surface mount components. The parts that could not be baked were soldered on by hand. The usb input and output of this board does not have pads for usb sockets this is because it was intended to use small breakout boards for the use of 3d printing or making a custom enclosure so the ports could be positioned anywhere the user wanted. 

![](https://media.discordapp.net/attachments/546956744954478592/719784278225059923/image0.jpg?width=816&height=612)

# TESTING
To test the design we performed a couple of different tests making sure that the switches were installed correctly and that none of the lines were accidentally connected to ground. 

The first test was done by applying a 5-volt input into the USB charge port and then measured across the switch, then toggled the switch, and power was driven to the solar charge controller ic. Voltage was then measured across the battery terminal connection pins which read around 0 which was expected because no battery was connected.
To emulate a battery we tried attaching a digital load to the battery terminals and this did not work because it itself is not a voltage source and so cannot trick the battery charge ic into thinking there is a battery there. We then were going to use a power supply to mimic an almost depleted battery voltage but decided to just throw a battery on it. 

We attached a 4.2v lipo that had been drained down to right around 3.4 +- about .02 and had a voltmeter connected to its terminals to monitor the charging. The voltage in the battery did not change for about 5 to 7 seconds and then very slowly went from 3.4 to 3.5 volts and then charged quite quickly up to 4.2 volts following the charge curve that is on the datasheet for the battery ic about.
The boost ic for boosting the battery voltage to the 5 volts required for the usb out was put on backwards and without either two soldering irons, solder wick, or the ic de-solderer it can't be fixed.  