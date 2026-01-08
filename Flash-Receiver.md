# Flash Receiver

If you have a spare TTGO V2, this should be quite easy! Otherwise, it should still be very much doable. To install the receiver firmware follow these steps:
<br/><br/>

### Install VS Code and Platform IO

If you haven't already, go ahead an install the Editor VS Code. There is a pluging called Platform IO. You can find many guides for that on the internet so I will not explain it further for now.
<br/><br/>

### Download and open the project

Go ahead and download this repository and unpack it if you downloaded it using the Github website. Then go into VS Code. On the left, you will see the Platform IO logo (Alien head). Click on it and choose a folder to open. You will select the folder ReSonde Receiver. It might take a while to load.
<br/><br/>

### Edit the settings

If main.cpp isn't open already, open it. It is located in ReSonde Receiver/src. Assuming you have a ttgo V2, you will only have to edit your WIFI credentials. Please keep in mind that currently, the receiver will only attempt to connect to the WiFi network at startup and not reattempt to reconnect when the connection is lost.

If you don't have a ttgo V2, you might need to change the pins for the LoRa module, the oled display and the LED. You can easily look those pins up on the internet.
<br/><br/>

### Upload the firmware

At the far bottom of the VS Code window you will see a row with multiple symbols. Click the arrow pointing to the right to build and upload the firmware to the receiver which you should have connect using USB.
<br/><br/>

### Test if everything works

Assuming everything works you should see the text "ReSonde Receiver". After that, you will see whether it's connected to WiFi or not. If the radio got set up correctly, it will display "Receiving!" until the first packet is received when it will show the data the packet contained. 

If every time a new packet was received it will also show, whether the WiFi is still connected. I will work on a better solution.