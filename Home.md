Welcome to the Solar-USB-Charger wiki!

This project was done for the ENGR 460 power electronics class. 
The purpose of this project was to create a charger for a LiPo/Lion battery and power/charge anything that needs 5V. This would be accomplished using either USB power or a solar panel. 

The solar panel specifications can be seen here, [panel specs](https://www.amazon.com/ALLPOWERS-Battery-Charger-Encapsulated-130x150mm/dp/B074TYH68Z).

Designing for a 4.2V LiPo battery was chosen as it was a readily available battery that we had on hand. 

The design is really simple. It is made of three ICs: the battery charger IC, battery protection IC, and a boost IC. The battery charger and battery protection are straight forward in thought. Charge a battery and make sure the battery does not get fried while charging. The boost IC is meant to boost the output voltage of the battery to 5V. This allows for the Solar-USB-Charger to power/charge anything that needs 5V using the LiPo battery. 

When designing the circuitry around these ICs the datasheets were heavily referenced and the app notes for them were followed closely in most cases. 

## Design
The design started with picking a solar charge ic that worked with a low enough voltage for our solar panel as our panel at max outputs 6.2 volts. The Ti bq24210 was chosen because of its price, availability during the crisis and its very detailed application notes that would make implementing it easy. The two other ic's were chosen for similar reasons. The battery protection ic chosen was the ti bq29700 and for the boost ic the  ‎Richtek rt4812gj8f which takes the battery power and boosts it up to 5v. 
![Schematic](https://cdn.discordapp.com/attachments/696153819586887760/720692419301212220/Schematic.JPG)

[Build and Testing](https://github.com/ChrisAnnTerra/Solar-USB-Charger/wiki/Building-and-Testing)

[Problems/Improvements](https://github.com/ChrisAnnTerra/Solar-USB-Charger/wiki/Problems-Improvements)