# Initial installation and configuration
------------------------------------------------------------------------------------------------------------------------

## Raspberry PI operating system
I'm using Raspbian (stretch NOT compatible) as it have full support for Raspberry PI, simple package manager and it's pretty stable I'm using this; https://downloads.raspberrypi.org/raspbian/images/raspbian-2019-04-09/ (needs alsamixer)

```
sudo passwd root
```
 (here because I'm lazy, copy pasta ftw)

```
sudo raspi-config 
```
( Interfacing Options) enable ssh

## Required packages and software

```
sudo apt-get update
sudo apt-get upgrade
sudo reboot
```

```
sudo apt-get install predict python-setuptools ntp cmake libusb-1.0-0-dev git sox at nginx build-essential
```

check alsa:

```
aplay --version
```
to fix alsa: https://scribles.net/updating-alsa-on-raspbian-stretch/
------------------------------------------------------------------------------------------------------------------------

## Install rtl_sdr

```
sudo vi /etc/modprobe.d/rtlsdr.conf
```

copy:

```
blacklist dvb_usb_rtl28xxu
blacklist rtl2832
blacklist rtl2830
```

esc Shift-z-z

------------------------------------------------------------------------------------------------------------------------

clone rlt-sdr git repo:

```
cd /tmp/
git clone https://github.com/osmocom/rtl-sdr
cd rtl-sdr/
mkdir build
cd build
cmake ../ -DINSTALL_UDEV_RULES=ON -DDETACH_KERNEL_DRIVER=ON
make
sudo make install
sudo ldconfig
cd /tmp/
sudo cp ./rtl-sdr/rtl-sdr.rules /etc/udev/rules.d/
```

------------------------------------------------------------------------------------------------------------------------

## Install WXToIMG

```
cd ~
wget https://wxtoimgrestored.xyz/beta/wxtoimg-armhf-2.11.2-beta.deb
sudo dpkg -i wxtoimg-armhf-2.11.2-beta.deb
```

------------------------------------------------------------------------------------------------------------------------

> REBOOT DEVICE! (changes need to take effect)

```
sudo shutdown -r now
```

```
rtl_test
```

confirm radio is working.


FOR MULTI RTL-SDR setups changing the serial may be beneficial. [ http://www.airnavsystems.com/forum/index.php?topic=19831.msg268761#msg268761 ]

```
rtl_eeprom -s 00000101 
```

NOTE:
Please do NOT use 00000000, 00000001, 00000002, 0, 1, 2 etc, as these numbers will cause conflict with device index which are 0, 1, 2, etc.

Use 00000101, 00000102, 00000103 etc.
------------------------------------------------------------------------------------------------------------------------

set ground position in predict; https://gps-coordinates.org/ (need North and west, enter the non decimal version as it is too stupid to accept negatives)

https://www.whatismyelevation.com/ elevation in meters

```
predict
```

### wxtoimg must be run once;

```
wxtoimg
```

exit, now if on "desktop" run

```
xwxtoimg
```

set ground position in predict; https://gps-coordinates.org/ (need North and east)
mess with xwxtoimg settings. remind users to update and enter product code.

2018 Professional Edition Upgrade Key
Given that the original dev seems to have wanted to make the full version available to everyone before disappearing, I'm putting a valid license key/info here - if someone wants this removed, feel free to get in touch and I'll take it down. 

```
Full Name: Kevin Schuchmann
Email Address: your email address 
Upgrade Key: CGHZ-PP9G-EAJZ-AWKK-NDNX
```

If you are running through ssh

[cd /home/<username>]

```
cd /home/pi 
```

```
vi wxtoimgrc
```

paste this into the file with your relevant changes

```
latitude: <your latitude>
longitude: <your longitude( negative numbers for west)>
altitude: <altitude in meters!>


Registration Name: Kevin Schuchmann
Registration Email: your email address
Registration Key: CGHZ-PP9G-EAJZ-AWKK-NDNX
```

shift zz to save and exit (make sure it copied correctly)

make the directories

```
cd ~
mkdir weather
cd weather
mkdir predict
cd predict
```
--------------------------------------------------------------------------------------------------------------
### GOES 

https://gist.github.com/lxe/c1756ca659c3b78414149a3ea723eae2


--------------------------------------------------------------------------------------------------------------

### Install Twython
Twitter upload

Install python 3

```
sudo apt-get install python3
sudo apt-get install python3-pip
```

(this will uninstall pip and replace it with a version that works).

```
sudo pip install twython
```

--------------------------------------------------------------------------------------------------------------

### Imgur bot
https://github.com/Imgur/imgurpython

```
sudo pip install imgurpython
```

--------------------------------------------------------------------------------------------------------------

### Instagram bot
https://github.com/instabot-py/instabot.py

--------------------------------------------------------------------------------------------------------------
### Discord bot
Discord upload [based on this: https://www.gngrninja.com/code/2017/3/24/python-create-discord-bot-on-raspberry-pi ]

install python3 and pip if not done in twython

```
sudo apt-get install python3
sudo apt-get install python3-pip
```

```
sudo python3 -m pip install -U discord.py[voice]
```

```
mkdir ~/pipy_bot
cd ~/pipy_bot
touch bot.py
vi bot.py
```

```
import discord
from discord.ext import commands

TOKEN = ''

description = '''ninjaBot in Python'''
bot = commands.Bot(command_prefix='?', description=description)

@bot.event
async def on_ready():
    print('Logged in as')
    print(bot.user.name)
    print(bot.user.id)
    print('------')


@bot.command()
async def hello(ctx):
    """Says world"""
    await ctx.send("world")


@bot.command()
async def add(ctx, left : int, right : int):
    """Adds two numbers together."""
    await ctx.send(left + right)

bot.run(TOKEN)

```


Run the bot [need to add to cron later and a cleanup

```
python3 bot.py
```

--------------------------------------------------------------------------------------------------------------
## scripts
--------------------------------------------------------------------------------------------------------------

```
cd ~
git clone https://github.com/Tom-Neverwinter/NOAA.git
```

```
mv /home/pi/raspberry-noaa/weathertweeter.py /home/pi/weather/predict
mv /home/pi/raspberry-noaa/receive_and_process_satellite.sh /home/pi/weather/predict
mv /home/pi/raspberry-noaa/schedule_all.sh /home/pi/weather/predict
mv /home/pi/raspberry-noaa/schedule_satellite.sh /home/pi/weather/predict
```

```
cd weather/predict/
chmod +x weathertweeter.py
chmod +x schedule_satellite.sh
chmod +x schedule_all.sh
chmod +x schedule_satellite.sh
```

Set your Twitter credentials
Go to Twitter Developer site and apply for a developer account.
Set your credentials on weathertweeter.py
```
CONSUMER_KEY = ''
CONSUMER_SECRET = ''
ACCESS_TOKEN_KEY = ''
ACCESS_TOKEN_SECRET = ''
```

Set Nginx vhost
Copy the nginx.cfg file to `/etc/nginx/conf.d/` folder. 

```
cd /home/pi/NOAA
sudo mv nginx.cfg /etc/nginx/conf.d/
sudo mv /home/pi/NOAA/index.html /var/www/
sudo systemctl reload nginx
```

Cron the scheduling job
```
crontab -e 1 0 * * * /home/pi/weather/predict/schedule_all.sh
```

```
scheadule
```

run it!!!

```
/home/pi/weather/predict/schedule_all.sh
```

------------------------------------------------------------------------------------------------------------------------
I still have not gotten this part to work properly.
------------------------------------------------------------------------------------------------------------------------
Original article on this build:
https://www.instructables.com/id/Raspberry-Pi-NOAA-Weather-Satellite-Receiver/

plagerized from the instructable:
https://www.element14.com/community/docs/DOC-91312/l/episode-370-raspberry-pi-noaa-satellite-receiver

http://voiceoverman.wixsite.com/noaam2/setting-up-ubuntu-

https://github.com/evansgp/raspbian-sdr

https://drive.google.com/drive/folders/1WViWl7iWC1_keWlAQevRP7une2DGdugp

https://do7psl.de/weather-fax-wxtoimg-raspberry-pi-wetterdaten-weewx/

adds twitter functionality:
https://github.com/reynico/raspberry-noaa/wiki/Initial-installation-and-configuration

https://voiceoverman.wixsite.com/noaam2/setting-up-ubuntu-

http://wx.philandmel.com/receiver-control/

star-track kepler updating 
https://www.space-track.org/documentation#howto