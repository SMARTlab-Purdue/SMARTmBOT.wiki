### Introduction

This page will guide you on how to set up and run a mobile robot based on Raspberry Pi and ROS2. 


### Contents
1. [Software Setup](https://github.com/SMARTlab-Purdue/SMARTmBOT/wiki/3.-Build-SMARTmBOT-(Software)#1-software-setup)
2. [ROS2 Packages](https://github.com/SMARTlab-Purdue/SMARTmBOT/wiki/3.-Build-SMARTmBOT-(Software)#2-ros2-packages)


## 1. Software Setup


This section is introduced the initial setting for running ROS2 packages based on tutorials posted on the official ubuntu website:  [https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi#1-overview](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi#1-overview)

***

### a. Install Ubuntu 20.04 LTS Server on Raspberry Pi 4 4GB
* Step 1. Install preinstalled Ubuntu 20.04Server on SD card (> 16GB)

> - Ubuntu Server 20.04 image (for Raspberry Pi 4 [64-bit ARM]- [Download](http://cdimage.ubuntu.com/ubuntu/releases/20.04/release/ubuntu-20.04.2-preinstalled-server-arm64+raspi.img.xz))

> - Run the image on the SD card ([balenaEtcher-1.5.71-x64](https://www.balena.io/etcher/))

> - Insert the SD card and log in with the default username and password (id: ubuntu, P/W: ubuntu)


* Step 2. Activate Wi-Fi

> `$ sudo touch /etc/netplan/01-netcfg.yaml`

> `$ sudo nano /etc/netplan/01-netcfg.yaml`

> - Add below commands to the _/etc/netplan/01-netcfg.yaml_

```
network:
  version: 2
  renderer: networkd
  wifis:
    wlan0:
      dhcp4: yes
      dhcp6: yes
      access-points:
        "your-wifi-name":
          password: "your-wifi-password"
```
`$ sudo netplan apply`

`$ sudo reboot`

* Step 3. Run SSH on your PC (or other devices).

`$ ssh ubuntu@your-wifi-ip-address`

***

### b. Install Robot Operating System (ROS) 2

You need to follow an instruction to install ROS2-Base (bare Bones) via this link; ([ROS2 Installation](https://index.ros.org/doc/ros2/Installation/Dashing/Linux-Install-Debians/)). THe ROS2-Base installs necessary libs; Communication libraries, message packages, command-line tools. No GUI tools.

`sudo apt install -y ros-foxy-ros-base`


### c. (Optional) Enable sound of Raspberry Pi

`cd /boot/firmware`

`sudo nano config.txt`

Add `dtparam=audio=on` to to the `config.txt`

***
### d. Install SMARTmBOT Package

To control SMARTmBOT, you need to download a SMARTmBOT's workspace from [https://github.itap.purdue.edu/ByungcheolMinGroup/smart_mbot_ws](https://github.itap.purdue.edu/ByungcheolMinGroup/smart_mbot_ws).

`cd [your_working_space]/src`

`git clone https://github.itap.purdue.edu/ByungcheolMinGroup/smart_mbot_ws` 

`colcon build && source install/setup.bash'


***

### e. Pinout of the SMARTmBOT PCB (3rd PCB)

Please use Pin 12 for controlling wx2812b RGB color.
Move GPIO_8 -> GPIO_0 for controlling GPIO RGB color.

<img width="200" alt="pin_out" src="https://github.com/SMARTlab-Purdue/SMARTmBOT/blob/main/media/wiki/SMARTmBOT_pinout.jpg">






***
## 2. ROS2 Packages

### a. Control GPIO Node
<img width="500" alt="LED" src="https://github.com/SMARTlab-Purdue/SMARTmBOT/blob/main/media/wiki//led.PNG">

_This is a partial schematic for LED GPIO. Please refer to the .sch file for the full schematic._

* Objective: it is to switch RGB LEDs to change RGB colors via GPIO functions of the RPi.

* Step1: Install Dependencies
> `pip3 install RPi.GPIO`

* Step2: Create Workspace
> `mkdir -p ~/led_pkg && cd ~/led_pkg`

> `echo 'source /opt/ros/dashing/setup.bash' >> ~/.bashrc`

> `colcon build --symlink-install`

> `source install/setup.bash`

* Step 3: Build the Package 
`ros2 pkg create --build-type ament_python led_pkg`

> - Go to `cd ~/led_pkg/src/led_pkg/led_pkg` and add file by `git clone https://github.com/SMARTlab-Purdue/smart_mbot_ws`



> - Go to `cd ~/led_pkg/src/i2c_pkg` and open `setup.py`. Add `'LED_ros = led_pkg.LED_ros:main'` to console scripts.


* Step 4: Run the Package
> `colcon build --symlink-install`

> `source install/setup.bash`

> `ros2 run led_pkg LED_ros`


***

### b. Reading ADC via SPI Node 
<img width="500" alt="SPI-ADC" src="https://github.com/SMARTlab-Purdue/SMARTmBOT/blob/main/media/wiki/SPI-ADC.PNG">

_This is a partial schematic for SPI. Please refer to the .sch file for the full schematic._
 
* Step 1. Install Dependencies
CircuitPython MCP3xxx Library from [Adafruit](https://github.com/adafruit/Adafruit_CircuitPython_MCP3xxx)
`sudo pip3 install adafruit-circuitpython-mcp3xxx`

* Step 2.  Create Workspace

> `mkdir -p ~/spi_pkg && cd ~/spi_pkg`

> `echo 'source /opt/ros/dashing/setup.bash' >> ~/.bashrc`

> `colcon build --symlink-install`

> `source install/setup.bash`

* Step 3. Enable SPI

Please see [https://askubuntu.com/questions/1130052/enable-i2c-on-raspberry-pi-ubuntu](https://askubuntu.com/questions/1130052/enable-i2c-on-raspberry-pi-ubuntu)

> `wget https://archive.raspberrypi.org/debian/pool/main/r/raspi-config/raspi-config_20160527_all.deb -P /tmp`

> `apt-get install libnewt0.52 whiptail parted triggerhappy lua5.1 alsa-utils -y`

> `apt-get install -fy`

> `dpkg -i /tmp/raspi-config_20160527_all.deb`

> `sudo mount /dev/mmcblk0p1 /boot`

> `sudo raspi-config`

* Step 4. Build the Package 

> `ros2 pkg create --build-type ament_python spi_pkg`

> Go to `cd ~/spi_pkg/src/spi_pkg/spi_pkg` and add file by `https://github.com/SMARTlab-Purdue/smart_mbot_ws`

> Go to `cd ~/spi_pkg/src/spi_pkg` and open setup.py. Add `'spi_ros = spi_pkg.spi_ros2:main'` to console scripts.

* Step 5. Run the Package

> `colcon build --symlink-install`

> `source install/setup.bash`

> `ros2 run spi_pkg spi_ros`

* Test ADC_SPI node using two line sensors;

<img src="https://github.com/SMARTlab-Purdue/SMARTmBOT/blob/main/media/wiki/SMARTmBOT_LINE_SENSOR_TEST.gif" width="600">



***
### c. Control DC Motors Node

* Step 1:  Create workspace

> `mkdir -p ~/dc_pkg && cd ~/dc_pkg`

> `echo 'source /opt/ros/dashing/setup.bash' >> ~/.bashrc`

> `colcon build --symlink-install`

> `source install/setup.bash`

* Step 2: Build the Package

> `ros2 pkg create --build-type ament_python dc_pkg`

> Go to `cd ~/dc_pkg/src/dc_pkg/dc_pkg` and add file by `https://github.com/SMARTlab-Purdue/smart_mbot_ws`

> Go to `cd ~/dc_pkg/src/dc_pkg` and open setup.py. Add `'dc_ros = dc_pkg.dc_ros:main'` to console scripts.

* Step 3: Run the Package

> `colcon build --symlink-install`

> `source install/setup.bash`

> `ros2 run dc_pkg dcc_ros`


* Test dc motor node using two DC gear motors

<img src="https://github.com/SMARTlab-Purdue/SMARTmBOT/blob/main/media/wiki/SMARTmBOT_MOTOR_TEST.gif" width="600">



***
### d. Reading ToF sensors
<img width="500" alt="I2C" src="https://github.com/SMARTlab-Purdue/SMARTmBOT/blob/main/media/wiki/i2c.PNG">

_This is a partial schematic for I2C. Please refer to the .sch file for the full schematic._

* Step 1. Install Dependencies 
> CircuitPython VL53L0X Library from [Adafruit](https://learn.adafruit.com/adafruit-vl53l0x-micro-lidar-distance-sensor-breakout/python-circuitpython)

> `sudo pip3 install adafruit-circuitpython-vl53l0x`

* Step 2. Create Workspace

> `mkdir -p ~/i2c_pkg && cd ~/i2c_pkg`

> `echo 'source /opt/ros/dashing/setup.bash' >> ~/.bashrc`

> `colcon build --symlink-install`

> `source install/setup.bash`

* Step 3. Enable I2C
> Please see [https://askubuntu.com/questions/1130052/enable-i2c-on-raspberry-pi-ubuntu](https://askubuntu.com/questions/1130052/enable-i2c-on-raspberry-pi-ubuntu)

> `wget https://archive.raspberrypi.org/debian/pool/main/r/raspi-config/raspi-config_20160527_all.deb -P /tmp`

> `apt-get install libnewt0.52 whiptail parted triggerhappy lua5.1 alsa-utils -y`

> `apt-get install -fy`

> `dpkg -i /tmp/raspi-config_20160527_all.deb`

> `sudo mount /dev/mmcblk0p1 /boot`

> `sudo raspi-config`


You can confirm that you have enabled I2C successfully if `ls /dev/i2c*` shows `/dev/i2c-1`.

* Step 4. Build the Package

> `ros2 pkg create --build-type ament_python i2c_pkg`

> Go to `cd ~/i2c_pkg/src/i2c_pkg/i2c_pkg` and add file by `git clone https://github.com/SMARTlab-Purdue/smart_mbot_ws`

> Go to `cd ~/i2c_pkg/src/i2c_pkg` and open setup.py. Add `'i2c_ros = i2c_pkg.i2c_ros2:main'` to console scripts.

* Step 5. Run the Package

> `colcon build --symlink-install`

> `source install/setup.bash`

> `ros2 run i2c_pkg i2c_ros`

* Step 6. Check I2C Addresses - Optional

> `sudo apt install i2c-tools`

> `sudo i2cdetect -y 1`


* Test I2C node using eight ToF sensors

<img src="https://github.com/SMARTlab-Purdue/SMARTmBOT/blob/main/media/wiki/SMARTmBOT_TOF_TEST.gif" width="600">


***
### e. Streaming a Pi Cam Node
In order to stream pi cam, we used `v4l2_camera `package by following this site: [https://medium.com/swlh/raspberry-pi-ros-2-camera-eef8f8b94304](https://medium.com/swlh/raspberry-pi-ros-2-camera-eef8f8b94304)


* Step 1. you need to add `start_x=1` to the `/boot/firmware/config.txt` file to enable reading pi cam as `/dev/video0`
Go to the `/boot/firmware/config.txt`

> `nano /boot/firmware/config.txt`
 
> add `start_x=1` to the `config.txt`


* Step 2. you need to download the v4l2_camera package from [https://gitlab.com/boldhearts/ros2_v4l2_camera.git](https://gitlab.com/boldhearts/ros2_v4l2_camera.git), then saved it on the _src_ folder of the ros2 workspace. 

> `sudo apt install ros-foxy-image-transport-plugins`

> `cd ~/[your_ros2_worksapce]/src`

> `$ git clone --branch foxy https://gitlab.com/boldhearts/ros2_v4l2_camera.git`

> `$ git clone --branch ros2 https://github.com/ros-perception/vision_opencv.git`

> `$ git clone --branch ros2 https://github.com/ros-perception/image_common.git`

> `$ git clone --branch ros2 https://github.com/ros-perception/image_transport_plugins.git`

> `$ cd ..`

> `$ sudo rosdep init`

> `$ rosdep update`

> `$ rosdep install --from-paths src -r -y`


* Step 3. build new packages on the workspace.

> `source /opt/ros/foxy/setup.bash`

> `$ colcon build --packages-up-to v4l2_camera image_transport_plugins`

> `$ source install/setup.bash`

> Then, run the v4l2_camera node.

> `$ ros2 run v4l2_camera v4l2_camera_node`


> In order to test the camera topic, run the RQT image viewer on your host machine.

> `ros2 run rqt_image_view rqt_image_view`



* Test Pi Caemra node using a Pi camera (CMOS type)

<img src="https://github.com/SMARTlab-Purdue/SMARTmBOT/blob/main/media/wiki/SMARTmBOT_CAMERA_TEST.gif" width="600">



***
### f. Control RGB strip Node (WS2812B)


`sudo su`

`pip3 install rpi_ws281x adafruit-circuitpython-neopixel`

`nano ws2812b_rgb_strip.py`

Test a RGB LED strip node using WS1823b RGB led strips (CMOS type)

<img src="https://github.com/SMARTlab-Purdue/SMARTmBOT/blob/main/media/wiki/SMARTmBOT_RGB_LED_TEST.gif" width="600">


***
### g. Launch File

* Step 1. Create a new folder for a launch file in the package folder.

> `mkdir /smart_mbot_ws/src/smartm_bot_pkg/launch`

* Step 2. Create a new python code as the launch file.

```python
import os
from ament_index_python.packages import get_package_share_directory , get_search_paths
from launch.actions import DeclareLaunchArgument
from launch.substitutions import LaunchConfiguration
from launch_ros.actions import Node
from launch import LaunchDescription


namespace_name = 'smartmbot_1'

def generate_launch_description():
    config = os.path.join(
        get_package_share_directory('smart_mbot_pkg'),
         'config',
          namespace_name+'__Writing_DC_Motor.yaml'
        )

    return LaunchDescription([
        Node(
            package='smart_mbot_pkg',
            namespace= namespace_name,
            executable='Reading_SPI_ADC',
            name='Reading_SPI_ADC'
        ),

        Node(
            package='smart_mbot_pkg',
            namespace= namespace_name,
            executable='Writing_DC_Motor',
            name='Writing_DC_Motor',
            output='screen',
            parameters = [config]
        ),

        Node(
            package='smart_mbot_pkg',
            namespace= namespace_name,
            executable='Reading_I2C_ToF',
            name='Reading_I2C_ToF'
        ),

        Node(
            package='smart_mbot_pkg',
            namespace=namespace_name,
            executable='Writing_WB2813b_RGB_STRIP',
            name='Writing_WB2813b_RGB_STRIP'
        ),

        Node(
            package='smart_mbot_pkg',
            namespace=namespace_name,
            executable='Writing_GPIO_SMD5050_LED',
            name='Writing_GPIO_SMD5050_LED'
        ),

        Node(
            package='v4l2_camera',
            namespace=namespace_name,
            executable='v4l2_camera_node',
            name='v4l2_camera_node'
        )
    ])
```

* Step 3.  modify the `setup.py` in the working space to detect the launch file in the launch folder.

```
import os
from glob import glob
from setuptools import setup

package_name = 'smart_mbot_pkg'

setup(
    name=package_name,
    version='0.0.1',
    packages=[package_name],
    data_files=[
        ('share/ament_index/resource_index/packages',
            ['resource/' + package_name]),
        ('share/' + package_name, ['package.xml']),
        (os.path.join('share', package_name, 'launch'), glob('launch/*.launch.py')),
        (os.path.join('share', package_name, 'config'), glob('config/*.yaml'))
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='Wonse Jo and Jaeeun Kim',
    maintainer_email='jow@purdue.edu',
    description='This package is a fundamental pakage for SMARTmBOT. If you need more information, please visit our site; https://github.itap.purdue.edu/ByungcheolMinGroup/smart_mbot_ws',
    license='GNU General Public License v3.0: gpl-3.0',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
            'Reading_SPI_ADC = smart_mbot_pkg.ros2_spi_adc_reading:main',
            'Writing_DC_Motor = smart_mbot_pkg.ros2_dc_motor_control:main',
            'Reading_I2C_ToF = smart_mbot_pkg.ros2_i2c_tof_reading:main',
            'Writing_WB2813b_RGB_STRIP = smart_mbot_pkg.ros2_rgb_strip_ws2812b:main',
            'Writing_GPIO_SMD5050_LED = smart_mbot_pkg.ros2_gpio_rgb_led:main',
        ],
    },
)
```


***
### h. Start Raspberry Pi without logging in
Refer to this document: [Link](https://askubuntu.com/questions/1204290/server-18-04-auto-log-on)

`sudo systemctl edit getty@tty1`

Copy the following codes:
```
[Service]
ExecStart=
ExecStart=-/sbin/agetty -a ubuntu --noclear %I $TERM
```


***
### i. Set an auto-running script
Refer to this document: [Link](https://linuxconfig.org/how-to-automatically-execute-shell-script-at-startup-boot-on-systemd-linux)

`cd /etc/systemd/system/`

`sudo touch startup.service`

`sudo nano startup.service`

Copy the following lines to startup.service

```
[Unit]
Description=start sequence

[Service]
Type=simple
User=root
Workingdirectory=/home/ubuntu/smart_mbot_ws
ExecStart=/home/ubuntu/smart_mbot_ws/startup.sh

[Install]
WantedBy=multi-user.target
```

`cd /home/ubuntu/smart_mbot_ws`

`sudo touch startup.sh`

`sudo nano startup.sh`

Copy the following lines to startup.sh

```
#!/bin/bash
cd /home/ubuntu/smart_mbot_ws;sudo su;source /opt/ros/foxy/setup.bash;colcon build --symlink-install;source ./install/setup.bash;ros2 launch smart_mbot_pkg smart_mbot_pkg.launch.py
```


`sudo chmod 644 /etc/systemd/system/startup.service`

`sudo chmod 744 /home/ubuntu/smart_mbot_ws/startup.sh`

`sudo systemctl enable startup.service`

`sudo systemctl start startup.service`


Check the status with the following line:

`systemctl status startup`


Stopping the startup.service to modify the codes,

`sudo systemctl stop startup.service`