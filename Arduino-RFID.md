# Purpose  
Will read and write to an nfc tag to store PokePucks data.

# Setup 
Download Arduino IDE at https://www.arduino.cc/en/software and select windows 10 or newer.  
Download or fork the IRL-Tech repository.  
Open the sketch 'ArduinoRFID.ino' in Arduino IDE.  

# How to use
To read the entire tag type in read  
  
To read specific records type:  
  
r0/ to read the first record  
r1/ to read the second record  
r2/ to read the third record  
r3/ to read the fourth record  
  
To write to a specific record type:  
  
w0/messageToWrite to write to the first record  
w1/messageToWrite to write to the second record  
w2/messageToWrite to write to the third record  
w3/messageToWrite to write to the fourth record  
  
To erase the tag type in erase

# Libraries  
All the libraries can be found in the file explorer under documents then arduino once downloaded and installed.  
Libraries that need to be installed are MFRC522, and Adafruit PN532.





