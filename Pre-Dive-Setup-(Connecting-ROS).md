The following instructions assume that the standard Pre-Dive Setup steps have been completed. 

The ROS package used for connecting to the ROV is [kdkalvik's bluerov-ros-pkg](https://github.com/kdkalvik/bluerov-ros-pkg) package, which is under the GNU General Public License v3.0 license. The instructions for connecting to ROS are slightly adapted from the repository's [README.md](https://github.com/kdkalvik/bluerov-ros-pkg/blob/master/README.md). 

# Setting up the bluerov-ros-pkg to connect with ROS

## Setup
* Run the script in the Installation section below on an Ubuntu machine to setup ROS Kinetic and the bluerov-ros-pkg.
* Follow the same instructions as the standard Pre-Dive setup to connect to the ROV, but use Linux specific instructions instead of Windows specific instructions.
* Run the following to connect to the PixHawk on the surface machine
```
roslaunch rover apm.launch
```
* Run the following to control the rover with a xbox controller on the surface machine with the controller connected
```
roslaunch rover teleop_joy.launch
```
## Installation

```bash
#Install ROS Kinetic

sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
sudo apt-get update
sudo apt-get install -y build-essential git
sudo apt-get install -y ros-kinetic-desktop-full ros-kinetic-mavros* ros-kinetic-joy

sudo rosdep init
rosdep update

echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
source ~/.bashrc

mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/
catkin_make

echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
source ~/.bashrc

cd catkin_ws/src
git clone https://github.com/kdkalvik/bluerov-ros-pkg.git
cd ..
catkin_make
```

## Joystick Map
Below is a mapping of the joystick controls when using ROS.

![Joystick mapping when using ROS](https://github.com/kdkalvik/bluerov-ros-pkg/blob/master/Controller%20button%20mappings.JPEG)