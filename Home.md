Timothy Robinson's ECE 387 Midterm Wiki

You can see the [video demo](https://youtu.be/UWYLBJGlugk) here. 

## Items Needed
1. Arduino Uno [Link](https://www.amazon.com/Arduino-A000066-ARDUINO-UNO-R3/dp/B008GRTSV6)
2. Adafruit [Link](https://www.amazon.com/Adafruit-Controller-Shield-Arduino-Extras/dp/B00IQY2P82/ref=sr_1_4?keywords=nfc+shield&qid=1551241765&s=electronics&sr=1-4)
3. NFC tag (The nfc shield comes with one)


## Interfacing the Shield and Arduino
The first thing you will need to do is solder some leads onto the NFC shield so that it can make a good connection with the Arduino. The shield comes with leads that can be soldered, but I ordered a pack of stacking leads that make connections a little easier. They are available [here](https://www.amazon.com/Shield-Stacking-Header-Arduino-Pack/dp/B0756KRCFX/ref=sr_1_fkmr1_2?keywords=arduino+stacking+leads&qid=1551242017&s=electronics&sr=1-2-fkmr1). 

By default, this NFC shield is drop in compatible with the Arduino Uno. It will use the Digital pin 2. 

In order to program the shield to read and write to an NFC tag you will need to install two libraries. The first is available [here](https://github.com/don/NDEF), and the second is available [here](https://github.com/Seeed-Studio/PN532). 

Using the code available in this GitHub's repository you are currently able to read a tag, write to a tag, or clear a tag. To read, simply upload the program called reading-NFC, open your serial port and touch the NFC shield to the tag. To write, you must edit the line(s) of code that sets the message to whatever you want it to be. Currently there is one line for a URL and one for a text message. To clear the tag, upload clearing-nfc and, open your serial port and touch your tag to the shield. From Don's library (NDEF) there are three different methods to clear a tag. I used erase() in this program because it does not totally rest the tag, but instead puts an empty record on it. This is ideal because it can still easily be written over, unlike the other two methods that sometimes lead to difficulties writing to the tag. 

These three programs take methods from the libraries NDEF and PN532 and turn them into easily usable code that can be uploaded to your Arduino. 