Welcome to the Solar-USB-Charger wiki!

The purpose of this project was to create a charger for a LiPo battery using a solar panel provided to us from our power electronics class. 

The solar panel specifications can be seen here https://www.amazon.com/ALLPOWERS-Battery-Charger-Encapsulated-130x150mm/dp/B074TYH68Z.

Designing for a 4.2V LiPo battery was chosen as it was a readily available battery that we had on hand. 

The design is really simple. It is made of three ICs: the battery charger IC, battery protection IC, and a boost IC going up to 5V. The battery charger and battery protection are straight forward in thought. Charge a battery and make sure the battery does not get fried while charging. The boost IC is meant to boost the output voltage of the battery to 5V.  