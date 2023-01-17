# WARNING
  
This wiki has been succeeded by a proper documentation site. Visit it [here](https://unified-daughterboard.github.io/).  
**Content here is no longer maintained, and is out of date**. It remains solely for archiving reasons.  

---

## Circuitry choices
Since the new C3 variant carries most necessary protections onboard, the main PCB can be left fairly basic in terms of protection.  

## Cable considerations
A one-to-one JST-SH 4 pin cable is used to connect the daughterboard to the mainboard.  
Make sure that the cable is properly one-to-one; a cable which inverts the pinout will result in reverse voltage applied to the main PCB resulting in its destruction.  

***
![Correct Cable](https://github.com/ai03-2725/Unified-Daughterboard/blob/master/Images/jst-correct.png?raw=true)
***
![Incorrect Cable](https://github.com/ai03-2725/Unified-Daughterboard/blob/master/Images/jst-incorrect.png?raw=true)
***

One good option for testing and low quantity boards is the Sparkfun Qwiic cables; these are confirmed functional and compatible with the Unified USB Daughterboard series.  
Digikey carries both the "correct" and "incorrect" variants of the JST cables in various lengths; before ordering, check the specification/drawing PDF for the item and verify that the cable is of the correct type.  
The correct type is the 4-wire variant of the "Socket to Socket, Reversed" type cables listed [here](https://www.digikey.com/catalog/en/partgroup/sr-series/61200?col=number-of-positions&mpart=A04SR04SR30K152A&vendor=455).  

Make sure that no components block the zone in front of the JST connector; this will risk the cable not fitting or the part(s) being destroyed when attaching the cable.  

## Connector part and pinout
Use a 4 pin JST SH/SR series connector. The part number is SM04B-SRSS-TB(LF)(SN).  
The part can be found from many sources, such as LCSC, Digikey, Mouser, and similar.  
[Example](https://www.digikey.com/product-detail/en/jst-sales-america-inc/SM04B-SRSS-TB-LF-SN/455-1804-1-ND/926875)  

A footprint can be found in my [random keyboard parts library](https://github.com/ai03-2725/random-keyboard-parts.pretty).  
The pinout is as follows, viewed from the top of the connector.  

![Pinout](https://raw.githubusercontent.com/ai03-2725/Unified-Daughterboard/master/Design%20Resources/C3/Pinout-JST-4.jpg)  
This pinout is identical on both the daughterboard side and mainboard side.

## Electrical considerations
The JST SH/SR series are not rated for more than 1A@50V. There is a problem if 50V is coming out of the daughterboards anyways, but do not attempt to do ridiculous, dangerous things such as pulling 10A of current for RGB LEDs over the JST connection.  