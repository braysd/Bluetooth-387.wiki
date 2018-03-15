# Hardware Used
## HC-06 Bluetooth Chip
This chip is the primary focus of the project and connects directly the Rx/Tx pins as well as PWR and Ground on the Arduino. It reads the trasmitted data from the computer and spits it into the Arduino Rx Tx pins as if it were from the physical Serial COM itself.
**Features:**
**2.4GHz communication band**
**Ability to be both in slave and master mode, (set to slave in this project)**
**Adaptive Frequency Hopping**
**3.3v Voltage usage**
## Arduino Uno
free C based IDE that programmed the Arduino. 
## WS2812B LED Driver Strip
60ct LED strip that communicates directly with the Uno.
## Computer with Bluetooth Master Chip
connected to the HC-06
# Software Used
## Arduino IDE
Free C based IDE that is used to program all the logic for the Arduino UNO.
## Tera Term
Open-Source Virtual Terminal that connects over Bluetooth with the HC-06 chip, takes input for the lights to display.