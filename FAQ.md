# Required Parts
## Rasberry Pie

### What type of Rasberry Pie do I need?
This RGB matrix is compatible with anything except a Pi Zero, except you’ll get the best performance on a 3B+ / 4B.

### Will the Rasberry Pie fit into a standard case after the mod?
No, the case/fan may not fit with a bonnet attached.

## Adafruit RGB Matrix
### What are Adafruit RGB Matrix Bonnet criteria?
"Bonnet" boards work on any Raspberry Pi with a 40-pin GPIO header — Zero, Zero W/WH, Model A+, B+, Pi 2, Pi 3, and Pi 4.

### My Adafruit RGB Matrix Bonnet doesn't fit
If you have a pi4, there is a high possibility your power over the ethernet port will be blocking your bonnet. You can either remove those pins or purchase header extenders: https://www.adafruit.com/product/4079

## Trouble Shooting

### Led Matrix is Flickering
This seems to be a common occurrence for multiple users.
* First try slowing down GPIO. You will need to do this for faster Pis and/or slower panels. You have the ability to set it from 0-4. The default is 1.

`sudo python main.py --led-slowdown-gpio=0`
* Follow the troubleshooting steps found here https://github.com/hzeller/rpi-rgb-led-matrix#troubleshooting

## Additional Boards
### Is daisy chaining boards is a difficult process?
You’ll want to refer to https://github.com/hzeller/rpi-rgb-led-matrix (The matrix driver the scoreboard uses)
* Short answer: it is that simple, you just pass a --led-chain or --led-parallel to determine the size of the chain and orientation
* Long answer: There are probably caveats (i.e. panels with different sizes, orientations, etc.) The scoreboard will need to support whatever matrix size the total of the panels creates