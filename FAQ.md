# Rasberry Pie

### What type of Rasberry Pie do I need?
This RGB matrix is compatible with anything except a Pi Zero, except you’ll get the best performance on a 3B+ / 4B.

### Will the Rasberry Pie fit into a standard case after the mod?
No, the case/fan may not fit with a bonnet attached.

### How to set up a Rasberry Pi
If you are new to raspberry pi's I recommend watching this step-by-step tutorial on how to set up, install your OS, and basic intro tips. 
[Watch the how-to video](https://www.youtube.com/watch?v=BpJCAafw2qE)

# Adafruit RGB Matrix
### What Size of LED Matrix should I get?
There are two factors in selecting a matrix; the number of pixels and the pitch of the pixels "aka distance". A 64x64 or 64x128 will create a better picture when you are closer up, while a 32x32 or 32x64 is better at a distance around 6+ feet.

For example; my 32x32 at 6mm pitch is about 7.5 inches big, whereas my 64x64 at 2.5mm Pitch is 6.25 inches big.

Note: If you purchase a 64x64 you will need to mod your bonnet ([How To Guide](https://cdn-learn.adafruit.com/assets/assets/000/063/007/medium640/led_matrices_addr-e-pad-bonnet.jpg?1538677462))

### Should I get RGB Matrix HAT or the RGB Matrix Bonnet?
Simple, have you ever soldered before? Are you good at soldering? Then get the [Adafruit RGB Matrix Hat](https://www.adafruit.com/product/2345)because you will be soldering around 30pins. Otherwise, get the [Adafruit RGB Matrix Bonnet](https://www.adafruit.com/product/3211). It just snaps right on your Pi.

### What are Adafruit RGB Matrix Bonnet criteria?
The RGB Matrix Bonnet boards work on any Raspberry Pi with a 40-pin GPIO header — Zero, Zero W/WH, Model A+, B+, Pi 2, Pi 3, and Pi 4.

### My Bonnet doesn't fit on my pi
If you have a pi4, there is a high possibility your power over the ethernet port will be blocking your bonnet. You can either remove those pins or purchase header extenders. [Buy the extender (Adafruit)](https://www.adafruit.com/product/4079)

# Setup
## How do I use flags?
You can use multiple of these flags to modify your led matrix. The full list is found here - https://github.com/MLB-LED-Scoreboard/mlb-led-scoreboard#flags

This is an example of what adjustments you might put in to turn on the scoreboard

`sudo python main.py --led-gpio-mapping="adafruit-hat" --led-slowdown-gpio=4 --led-brightness=80`

Remember you need to be in your mlb-led-scoreboard directory. 

To get into your directory, type the following command in.
 
`cd /home/pi/mlb-led-scoreboard`

# Trouble Shooting

### My Led Matrix is Flickering or Glitching
This seems to be a common occurrence for multiple users.
First, try slowing down GPIO. You will need to do this for faster Pis and/or slower panels. You have the ability to set it from 0-4. The default is 1.

`sudo python main.py --led-gpio-mapping="adafruit-hat" --led-slowdown-gpio=4`

If that doesn't work, try following the troubleshooting steps found here https://github.com/hzeller/rpi-rgb-led-matrix#troubleshooting. Sometimes it could be other services that might be causing the issue.

### I am getting a low voltage warning
There are three ways to solve this issue;
First, lower your led brightness level to reduce your energy usage. You can do this by using the --led-brightness flag. You have the ability to set your brightness from 0-100

`sudo python main.py --led-gpio-mapping="adafruit-hat" --led-brightness=80`

Second, try adding powering your raspberry pi as well as the bonnet. It's not the most appealing method, but it works.

Third, try purchasing a higher voltage power supply. Try using a 5v 10amp power adapter - https://www.adafruit.com/product/658 

# Additional Mods
### Scoreboard Case Ideas
Some used a shadowbox frame that you can get on amazon or Micheals. You can explore https://www.thingiverse.com/ for 3d printed ideas
* https://www.thingiverse.com/thing:3247669
* https://www.thingiverse.com/thing:2732552
* https://www.thingiverse.com/thing:4248711 

### 64x64 Panel Mod
If you are using a bonnet, you will need to place a dot of solder on 8 on the E. I recommend looking over the this [How To Guide](https://cdn-learn.adafruit.com/assets/assets/000/063/007/medium640/led_matrices_addr-e-pad-bonnet.jpg?1538677462)

### Creating a timer to turn on and off your scroreboard
You might not always want your scoreboard on. This is how you can set up a timer to turn and off your scoreboard.

First, following the steps listed here to create the service - https://github.com/MLB-LED-Scoreboard/mlb-led-scoreboard/wiki/Creating-a-systemd-startup-script

Second, create cron job to trigger the event and you do this within the terminal

`crontab -e`

Now add the times you want it to start and stop

This starts the scoreboard at 7am

`0 7 * * * sudo service mlb-led-scoreboard start`

This stops the scoreboard at 8pm

`0 20 * * * sudo service mlb-led-scoreboard stop`

To understand cron time, here a resource for you https://crontab.guru/

### Can I add additional panels?
You’ll want to refer to https://github.com/hzeller/rpi-rgb-led-matrix (The matrix driver the scoreboard uses)
* Short answer: it is that simple, you just pass a --led-chain or --led-parallel to determine the size of the chain and orientation
* Long answer: There are probably caveats (i.e. panels with different sizes, orientations, etc.) The scoreboard will need to support whatever matrix size the total of the panels creates