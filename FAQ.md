## Required Parts
### Rasberry Pie

**What type of Rasberry Pie do I need?**
> This board is compatible with anything except a Pi Zero. With that being said you’ll get the best performance on a 3B+ / 4B


**Will the Rasberry Pie fit into a standard case after the mod?**
> The case/fan may not fit with a bonnet attached.


### Adafruit RGB Matrix
**What are Adafruit RGB Matrix Bonnet criteria?**
> "Bonnet" boards work on any Raspberry Pi with a 40-pin GPIO header — Zero, Zero W/WH, Model A+, B+, Pi 2, Pi 3, and Pi 4.

**What happens if my Adafruit RGB Matrix Bonnet doesn't fit?**
> You will need to purchase header extenders:https://www.adafruit.com/product/1979

## Setup
Coming soon

## Customization
Coming soon

### Additional Boards
**Is daisy chaining boards is a difficult process?**
> You’ll want to refer to https://github.com/hzeller/rpi-rgb-led-matrix (The matrix driver the scoreboard uses)
> Short answer: it is that simple, you just pass a --led-chain or --led-parallel to determine the size of the chain and orientation
> Long answer: There are probably caveats (i.e. panels with different sizes, orientations, etc.) The scoreboard will need to support whatever matrix size the total of the panels creates