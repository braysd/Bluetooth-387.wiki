# Hardware Used
## HC-06 Bluetooth Chip
![](http://www.robotistan.com/hc06-serial-port-bluetooth-module-12526-82-B.jpg)

This chip is the primary focus of the project and connects directly the Rx/Tx pins as well as PWR and Ground on the Arduino. It reads the trasmitted data from the computer and spits it into the Arduino Rx Tx pins as if it were from the physical Serial COM itself.
**Features:**
**2.4GHz communication band**
**Ability to be both in slave and master mode, (set to slave in this project)**
**Adaptive Frequency Hopping**
**3.3v Voltage usage**
## Arduino Uno

![](https://cdn-shop.adafruit.com/970x728/50-07.jpg)
## WS2812B LED Driver Strip
![](https://a.pololu-files.com/picture/0J4992.600x480.jpg?a82dc26372d553f1bb7e46b4af03602f)
60ct LED strip that communicates directly with the Uno.
## Computer with Bluetooth Master Chip
Connected to the HC-06 using Tera Term and the integrated chip within the Computer over bluetooth.
# Software Used
## Arduino IDE
![](https://images.g2crowd.com/uploads/product/image/social_landscape/social_landscape_1489713252/arduino-ide.png)
Free C based IDE that is used to program all the logic for the Arduino UNO.
## Tera Term
![](https://cdn.sparkfun.com/assets/c/2/f/e/9/521e9419757b7fab768b456a.png)
Open-Source Virtual Terminal that connects over Bluetooth with the HC-06 chip, takes input for the lights to display.