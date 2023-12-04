Initially creating the raspberry pi image was a lot of trial and error due to learning ROS and catkin. Below are the expected sequence of commands to setup up the development environment, though need testing from scratch.

# Installing dependencies:
```
sudo apt-get -y upgrade 
sudo apt-get -y update
sudo apt-get -y install python3
sudo apt-get -y install catkin
sudo apt-get -y install setuptools
sudo apt-get -y install pip
sudo apt-get -y install pip3
sudo apt-get -y install vcs
python3 -m pip install setuptools
sudo apt-get -y install python3-setuptools
sudo apt-get -y install python3-dev
sudo apt-get -y install pythonlibs
sudo pip3 install rospkg catkin_pkg rosdistro
sudo apt-get -y install python3-catkin-pkg
sudo apt-get -y install python3-catkin-pkg-modules
sudo apt-get -y install python3-rospkg-modules
sudo apt install python3-yaml
sudo apt-get -y install pigpio python3-pigpio python-pigpio
```

# Optional tools:
```
sudo apt-get install vim dos2unix
```


# Installing BNO08x library:

```
sudo apt install wiringpi
sudo apt install --upgrade python3-setuptools
pip3 install --upgrade adafruit-python-shell
wget https://raw.githubusercontent.com/adafruit/Raspberry-Pi-Installer-Scripts/master/raspi-blinka.py
sudo -E env PATH=$PATH python3 raspi-blinka.py
sudo raspi-config nonint do_i2c 0
sudo raspi-config nonint do_spi 0
sudo raspi-config nonint do_serial_hw 0
sudo raspi-config nonint do_ssh 0
sudo raspi-config nonint do_camera 0
sudo raspi-config nonint disable_raspi_config_at_boot 0
sudo pip3 install adafruit-circuitpython-bno08x
```
Note: this fixes the python version to 3.7 which will hopefully fix some of the issues I encountered with compiling ROS 

To ensure the i2c device is kept on reboot, Add the following line to /etc/modules
```
i2c-dev
```

# ROS Dependencies:

The ros steps are primarily from the ROS wiki page below. Some changes had to be made to ensure that python3 is used. Refer firs to this page to debug any issues with the installation. For example how to update source list if the first install line doesn't work.
http://wiki.ros.org/noetic/Installation/Source

```
sudo apt-get install python3-rosdep python3-rosinstall-generator python3-vcstools python3-vcstool build-essential
sudo rosdep init
rosdep update
```


# Compiling ROS:
```
mkdir ros_catkin_ws
cd ros_catkin_ws/
rosinstall_generator ros_core --rosdistro noetic --deps --tar > noetic-desktop.rosinstall
mkdir ./src
vcs import --input noetic-desktop.rosinstall ./src
rosdep install --from-paths ./src --ignore-packages-from-source --rosdistro noetic -y
sudo ./src/catkin/bin/catkin_make_isolated --install -DCMAKE_BUILD_TYPE=Release --install-space /opt/ros/noetic -DPYTHON_VERSION=3.7 -DPYTHON_EXECUTABLE=/usr/bin/python3
```


Lastly, setting up a directory for this project
```
mkdir airship_catkin_ws
cd airship_catkin_ws
catkin_make -DPYTHON_EXECUTABLE=/usr/bin/python3
cd src
git clone https://github.com/CarlSAZ/bu_ec601_Sonic_Airship.git airship_repo
cd ..
catkin_make
source devel/setup.bash
```

Now, add the lines to your .bashrc or appropriate shell profile to automatically source the setup scripts
```
source ~/airship_catkin_ws/devel/setup.bash
source /opt/ros/noetic/setup.bash
```