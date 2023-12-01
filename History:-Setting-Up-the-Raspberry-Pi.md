Initially creating the raspberry pi image was a lot of trial and error due to learning ROS and catkin. Below are the expected sequence of commands to setup up the development environment, though need testing from scratch.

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