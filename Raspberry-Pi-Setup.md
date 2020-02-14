# Setting up TABLE to run on a dedicated Raspberry Pi setup:

### Materials

1. Raspberry Pi and everything you need to run it (monitor mouse keyboard power cable hdmi cable) The newer it is the better it will run. I haven't tested which one is the best, but it runs pretty bad on an original Raspberry Pi A
2. An SD card (the faster the better, minimum 4gb)
3. Available network connection

### Raspberry Pi initial setup

1. Download [NOOBS](https://www.raspberrypi.org/downloads/noobs/)
2. Format sd card
3. Copy NOOBS files to the sd card
4. Boot up the Raspberru Pi with with network connection (I plugged mine into an ethernet cable because it doesn't have wifi, I think the newer ones can connect to wifi during setup)
5. Select Raspbain Lite
6. After it finishes installing and reboots log in with default credentials 
    - username - pi 
    - password - raspberry

### Update system:

`sudo apt-get update`

`sudo apt-get upgrade`

### Install prerequisites for TABLE:

All the "sudo apt-get install" lines can be combined into one, with the packages separated by commas, if you want.

`sudo apt-get install xorg`

`sudo apt-get install git`

`sudo apt-get install python3`

`sudo apt-get install python3-pip`

`sudo apt-get install python3-tk`

`sudo apt-get install libopenjp2-7`

`sudo apt-get install libtiff5`

`python3 -m pip install --upgrade pip`

`pip3 install pillow`

### Test Run

`cd ~`

`git clone https://www.github.com/wdesmidt/table`

`startx` (this should start xwindows and a terminal)

`cd ~/table`

`python3 table.py`

To Do: instructions to make it start automatically at boot
