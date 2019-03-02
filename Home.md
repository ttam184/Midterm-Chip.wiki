### Welcome to the wiki for the Arduino Network Midterm Chip Project.

The Arduino Network Project utilizes both the Arduino Ethernet Shield and RF24 Transceiver chips to create a system of Arduinos that can be controlled from any computer with internet access. 

### How it Works:

The Arduino network is comprised of two main systems: a sending system and a receiving system. The sending system is comprised of two Arduinos, one hooked up with an Arduino Ethernet Shield and the other with a RF24 Transceiver Chip. The Shield Arduino hosts a chat server and constantly scans the chat server for commands once a user connects to it. Once a command word is found in the chat, the Shield Arduino sends a high or low signal to the Transceiver Arduino, which then sends the command referenced by that high or low signal to the receiving system. The receiving system is comprised of an Arduino hooked up with a RF24 Transceiver Chip and some sort of component waiting for a command. In this demo, receiving system contains an LED that turns on and off based on the commands that the receiving system receives. However, this setup is capable of having multiple receiving systems and operating more complex components like servo motors or LCD screens.

### Links:

Check out my [references page!](https://github.com/ttam184/Midterm-Chip/wiki/References) If you're planning on making a similar project, I highly recommend checking out my references page, it contains a great source both the Arduino Ethernet Shield and RF24 Transceiver Chip.

Want to recreate my project? You can find all of my commented code in the repository [here](https://github.com/ttam184/Midterm-Chip) and a step by step guide on how to set up the non-coding portion of the project [here](https://github.com/ttam184/Midterm-Chip/wiki/Tutorial-Set-Up-Guide).

Want to see my demo in action? You can check it out on [YouTube!](https://www.youtube.com/watch?v=PVqK51qtP1c&feature=youtu.be)
