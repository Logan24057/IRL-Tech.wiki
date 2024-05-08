# Purpose  
Will read and write to an nfc tag to store PokePucks data.

# Setup 
Download Arduino IDE at https://www.arduino.cc/en/software and select windows 10 or newer.
Download or fork the IRL-Tech repository.  
Open the file 'ArduinoRFID.ino' in Arduino IDE.

# Libraries  
All the libraries can be found in the file explorer under documents then arduino once downloaded and installed.  
Libraries that need to be installed are NDEF_MFRC522, and Adafruit PN532.
If this does not work copy the libraries from the needed libraries folder and paste them into the library folder under the Adruino folder in documents.

# How to use  
Arduino:  
Take the Arduino and plug it into the usb port on your computer/laptop.
Open the Arduino IDE app.  
In the top left where it says select board, choose the one that says com4.
After making changes to the code, in the top left click sketch then upload. Make sure the Arduino is plugged in.   
To restart the Arduino press the button on top of the Arduino.  
  
Commands:  
To type in commands in the top right click the serial monitor, if it is says the Arduino is not connected make sure the correct board is selected. If it still says the Arduino is not connected restart the Arduino.  
Once the serial monitor is up on the top right corner of the serial monitor select the baud rate and choose 115200. The baud rate will also be defined near the top of the code.    
  
read to read the entire tag  
  
r0/ to read the first record  
r1/ to read the second record  
r2/ to read the third record  
r3/ to read the fourth record    
    
w0/(insert message) to write to the first record  
w1/(insert message)  to write to the second record  
w2/(insert message) to write to the third record  
w3/(insert message) to write to the fourth record  

erase to erase the tag  





