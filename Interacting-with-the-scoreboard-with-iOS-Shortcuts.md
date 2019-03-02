With the [Shortcuts](https://itunes.apple.com/us/app/shortcuts/id915249334?mt=8) app on iOS you can easily ssh into the scoreboard to interact with it.

These steps assume you've created the [systemd service script](https://github.com/MLB-LED-Scoreboard/mlb-led-scoreboard/wiki/Creating-a-systemd-startup-script) for starting your scoreboard when you boot your Pi.

# Setup
1. From Shortcuts create a new custom Shortcut using the + button in the top right corner.
2. Search for "ssh" and select "Run Script Over SSH"
3. For "Host" you'll need to know the hostname or IP address of your scoreboard in order to proceed. You can set the hostname with [raspi-config](https://geek-university.com/raspberry-pi/change-raspberry-pis-hostname/) or you can find the IP address with [ifconfig](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-3-network-setup/finding-your-pis-ip-address). I use hostname since the IP address can change over time.
4. Port stays at 22.
5. User is pi and password is the password you set with raspi-config.

# Scripts
1. Restart/Stop/Start the board - Pick one action! 
`sudo service mlb-led-scoreboard restart/stop/start`
2. Updating the board from git
`cd mlb-led-scoreboard ; sudo ./install.sh -n ; sudo service mlb-led-scoreboard restart`

# Using Siri with the actions 
1. Tap the Switch icon in the top right (under Done)
2. Name the shortcut and give it an icon if you want
3. Set up the Siri phrase to use with the script.
4. Save and you're done!