Timothy Robinson's ECE 387 Midterm Wiki

You can see the [video demo](https://youtu.be/UWYLBJGlugk) here. 

## Items Needed
1. Arduino Uno [Link](https://www.amazon.com/Arduino-A000066-ARDUINO-UNO-R3/dp/B008GRTSV6)
2. Adafruit [Link](https://www.amazon.com/Adafruit-Controller-Shield-Arduino-Extras/dp/B00IQY2P82/ref=sr_1_4?keywords=nfc+shield&qid=1551241765&s=electronics&sr=1-4)
3. NFC tag (The nfc shield comes with one)
4. Soldering Equipment


## Interfacing the Shield and Arduino
The first thing you will need to do is solder some headers onto the NFC shield so that it can make a good connection with the Arduino. The shield comes with headers that can be soldered, but I ordered a pack of stacking leads that make connections a little easier. They are available [here](https://www.amazon.com/Shield-Stacking-Header-Arduino-Pack/dp/B0756KRCFX/ref=sr_1_fkmr1_2?keywords=arduino+stacking+leads&qid=1551242017&s=electronics&sr=1-2-fkmr1). 

By default, this NFC shield is drop in compatible with the Arduino Uno. It will use the Digital pin 2. 

In order to program the shield to read and write to an NFC tag you will need to install two libraries. The first is available [here](https://github.com/don/NDEF), and the second is available [here](https://github.com/Seeed-Studio/PN532). 

Using the code available in this GitHub's repository you are currently able to read a tag, write to a tag, or clear a tag. To read, simply upload the program called reading-NFC, open your serial port and touch the NFC shield to the tag. To write, you must edit the line(s) of code that sets the message to whatever you want it to be. Currently there is one line for a URL and one for a text message. To clear the tag, upload clearing-nfc and, open your serial port and touch your tag to the shield. From Don's library (NDEF) there are three different methods to clear a tag. I used erase() in this program because it does not totally rest the tag, but instead puts an empty record on it. This is ideal because it can still easily be written over, unlike the other two methods that sometimes lead to difficulties rewriting to the tag. 

The final program in this repository is called authenticating-nfc. This program simply checks if the unique id of the tag scanned matches the one that it has entered in its code. If they do match it responds with ----Authentication Successful----. Otherwise it responds with ----Authentication Failure----. Using this program, one could do all sorts of things such as unlocking a door/locker, or releasing hidden information to the user. 

These four programs take methods from the libraries NDEF and PN532 and turn them into easily usable code that can be uploaded to your Arduino and used to achieve a wide variety of things. 

## Sources
https://www.allaboutcircuits.com/projects/read-and-write-on-nfc-tags-with-an-arduino/
https://learn.adafruit.com/adafruit-pn532-rfid-nfc/shield-wiring
https://github.com/don/NDEF
https://github.com/Seeed-Studio/PN532
http://nearfieldcommunication.org/
