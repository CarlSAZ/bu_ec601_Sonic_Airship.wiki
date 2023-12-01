Initially creating the raspberry pi image was a lot of trial and error due to learning ROS and catkin. Below are the expected sequence of commands to setup up the development environment, though need testing from scratch.

Installing dependencies:
```
sudo apt-get upgrade
sudo apt-get update
sudo apt-get install python3
sudo apt-get install catkin
sudo apt-get install setuptools
sudo apt-get install pip
sudo apt-get install pip3
sudo apt-get install vcs
python3 -m pip install setuptools
sudo apt-get install python3-setuptools
sudo apt-get install python3-dev
sudo apt-get install pythonlibs
sudo pip3 install rospkg catkin_pkg rosdistro
```


Installing BNO08x library:

```
sudo pip3 install adafruit-circuitpython-bno08x
pip3 install --upgrade adafruit-python-shell
wget https://raw.githubusercontent.com/adafruit/Raspberry-Pi-Installer-Scripts/master/raspi-blinka.py
sudo -E env PATH=$PATH python3 raspi-blinka.py
sudo raspi-config nonint do_i2c 0
sudo raspi-config nonint do_spi 0
sudo raspi-config nonint do_serial_hw 0
sudo raspi-config nonint do_ssh 0
sudo raspi-config nonint do_camera 0
sudo raspi-config nonint disable_raspi_config_at_boot 0
```
Note: this fixes the python version to 3.7 which will hopefully fix some of the issues I encountered with compiling ROS 

