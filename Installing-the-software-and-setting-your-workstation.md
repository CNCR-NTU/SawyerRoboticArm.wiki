# Installing the software and setting your workstation

## Installation

Installing everything is also pretty quick. As told in the main page, we need to use ROS and thus need to configure our ROS workspace :

* Install ROS Kinetic :
	- http://wiki.ros.org/kinetic/Installation

* Follow the following installation tutorial :
	- http://sdk.rethinkrobotics.com/intera/Workstation_Setup

* Clone this repository in the src folder of your workstation

* Go into the root folder of your workstation and build your project :
	- cd ~/ros_ws (by default when following  the installation tutorial)
	- catkin_make

* Source your devel folder :
	- source devel/setup.bash

## Troubleshoot

* When setting the intera.sh file, take care about the ip shown in example. If you are using a computer connected to several networks, use the one with the same format as shown. Type the following in your terminal: 
    - ifconfig

  If you can't see any **inet addr: 192.168.X.XXX**, it means that your computer is probably set for static IP address. Go into the **Settings** of your Ubuntu, and in **Networks**. Double check for the IP addresses given by your wired connections. If your still can't find any valid IP address, change the IP allocation mode to dynamic.