# ArduinoNFC 

ArduinoNFC is a node.js http server meant to handle the inputs and requests of an HTML page and pass them to a physical Arduino which communicate with an NFC

# Setup

assuming you followed Arduino RFID you arduino should already be set up.

Open VS Code

go to the top left and click file. in the dropdown click open folder and find the folder ArduinoNFC is located and open app.js

at the top right of VSCode there are three squares that have lines through them. hover your cursor over the middle and click it.

In the new terminal at the top bar check your in the terminal section.

type "node app.js" into the terminal

# UI

Go to google or any search engine and type "127.0.0.1:5500" and you'll be taken to the UI

There are two text forms and buttons that submit the form their next to

assuming your arduino is plugged in and your NFC is in writing range you can type whatever into the form next to the button that states "write"

the bottom text field only takes the commands of '0r', '1r', '2r', '3r', and 'read'

whilst reading it will write what was read to the white box at the bottom