NOTICE: These instructions are still a WIP! Currently there is no program autostart or case/assembly info

# You Will Need
 - Raspberry Pi Zero W ($10)
    - MicroSD Card
 - [Adafruit 9DOF Absolute Orientation IMU Fusion Breakout BNO055](https://www.adafruit.com/product/2472#technical-details) ($34.95)
 - [Adafruit I2S MEMS Microphone Breakout SPH0645LM4H](https://www.adafruit.com/product/3421) ($6.95)
 - WaveShare UPS HAT (C) ($24)
 - HiLetGo 3-01-0420-A (any cheap 433mHz transmitter should work) (~$5)
 - Fast vibration sensor switch SW-18010P (>$1)
 - E-Sky 998DR-1
    - These can be tricky to find; similar possibly compatible collars exist, but may operate on a different protocol or frequency. YMMV)
    - DO NOT use the shock function of this device on the wearer's neck -- I recommend the thigh
    - DO NOT lock this device to the wearer -- I haven't done enough testing yet to verify that the app won't crash in a weird and possibly dangerous way, so it's important to be able to remove the device quickly
 - MicroUSB to magnetic charging cable adapter (~$15/3 pack)
 - 3v Piezo Buzzer PS1240 ($1.50)

## Note
There's a lot of GPIO action going on in this build. I recommend using https://pinout.xyz to keep track of which GPIO pins correspond to which board pins and vice-versa

# Prepare the Software
 - Prepare the OS
    - Install Raspbian Lite
      - Enable SSH `touch ssh` and set up headless Wi-Fi (`wpa_supplicant.conf`) from the boot partition
    - Use `raspi-config` to
      - Enable I2C
      - Turn on console autologin
    - We need to edit boot/config.txt to change the pins the Pi uses for I2C, since we'll need GPIO 3 free for the power switch
      - In your editor of choice, open /boot/config.txt as root (`sudo nano /boot/config.txt`) and add the following line at the bottom of the document:
      - `dtoverlay=i2c-gpio,bus=0,i2c_gpio_sda=0,i2c_gpio_scl=1` To enable I2C bus 0 on GPIO 0 and 1
    - Set up Wi-Fi config file permissions
      - `sudo chmod -R o+rwx /etc/dnsmasq.conf`
      - `sudo chmod -R o+rwx /etc/hostapd/hostapd.conf`
 - Install and configure dependencies
    - `sudo apt update ; sudo apt upgrade`
    - `sudo apt install python3-pip git i2c-tools pigpio dnsmasq hostapd`
      - Enable pigpio daemon service using `sudo systemctl enable pigpiod`
      - Stop dnsmasq and hostapd using `sudo systemctl stop dnsmasq ; sudo systemctl stop hostapd`
      - Set up hostapd
        - Tell hostapd where to find its config file by editing `sudo nano /etc/default/hostapd`
        - Find the line with `#DAEMON_CONF` and replace it with `DAEMON_CONF="/etc/hostapd/hostapd.conf"`
        - Refresh and enable hostapd with `sudo systemctl unmask hostapd ; sudo systemctl enable hostapd`
    - `sudo pip3 install Flask flask-socketio pigpio smbus pgpy adafruit-python-shell adafruit-circuitpython-bno055 dbus-python`
    - Install microphone driver
      - `wget https://raw.githubusercontent.com/adafruit/Raspberry-Pi-Installer-Scripts/master/i2smic.py`
      - `sudo python3 i2smic.py`
      - Choose 'yes' when asked if you want to auto-load the module at boot
 - Install Behavior Bracket software
    - `git clone https://github.com/DollgirlMonster/behavior-bracket.git`
 - Reboot `sudo reboot`

# Prepare the Hardware
 - Connect the buzzer
   - TBD

 - Connect the IMU board
   - TBD

 - Connect the Microphone board
   - TBD

 - Connect the 433mHz transmitter
   - Connect 5v PWR to RasPi board pin 2
   - Connect GROUND to the ground of your choice, I used RasPi board pin 9
   - Connect DATA to RasPi board pin 22 (GPIO 25)

 - Connect the vibration switch
   - Connect the vibration switch to board pins 5 and 6 (GPIO 3 and ground)

 - Hack the UPS to communicate on GPIO 5 and 6

By default, the Waveshare UPS HAT communicates with the Raspberry Pi using I2C on GPIO 2 and 3. The Raspberry Pi has a built-in power switch function that lets us pull GPIO 3 low to wake the Pi from sleep, and shut it down while turned on. In order to take advantage of this feature, we need to reroute the signal from the Waveshare UPS HAT so that it doesn't interfere.
   - Ensure the UPS is switched OFF and the battery is disconnected from the board
   - Desolder ONLY the pogo pins that correspond to RasPi board pins 3 and 5 from the power supply
   - Wire the pin that previously went to RasPi board pin 3 (I2C SDA) to board pin 31 (GPIO 6)
   - Wire the pin that previously went to RasPi board pin 5 (I2C SCL) to board pin 29 (GPIO 5)

# Test I2C connections
 - To verify the connection to the Adafruit IMU, use `i2cdetect -y 0`
    - The correct output looks like this:
```
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- -- 
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
20: -- -- -- -- -- -- -- -- 28 -- -- -- -- -- -- -- 
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
70: -- -- -- -- -- -- -- --  
```

 - To verify the connection to the Waveshare UPS HAT, use `i2cdetect -y 1`
    - The correct output looks like this:
```
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- -- 
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
40: -- -- -- 43 -- -- -- -- -- -- -- -- -- -- -- -- 
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
70: -- -- -- -- -- -- -- -- 
```

Start the Behavior Bracket server using `python3 behavior-bracket/smart-collar.py`. You can connect to the test server at `http://[BRACKET IP]:5000`, and view debug information for development and troubleshooting at `http://[BRACKET IP]:5000/debug`.

# Pair Behavior Bracket with the E-Sky 998DR-1
 - Follow the instructions included with your shock unit to put it into pairing mode
 - While the shock unit is in pairing mode, tap the Punish button on Behavior Bracket's remote to pair the devices