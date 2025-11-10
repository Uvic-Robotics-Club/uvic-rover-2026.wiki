# ROS Environment
To work with ROS, first ROS needs to installed on your computer. Secondly, a catkin workspace needs to be created which is required when working with ROS. A catkin workspace is a directory where you organize and build your ROS packages. For more information on catkin_workspaces: https://wiki.ros.org/catkin/workspaces

It is important to note that this GitHub repo is essentially a ROS package. This means that every person will have their own personal catkin workspace setup where they will clone this repo into their workspace.

## Install ROS
This is the recommended way to install ROS. Copy the code snippet below into your terminal for full installation. Refer to the webpage below for details on installation:
- https://wiki.ros.org/ROS/Installation
```
sudo apt install curl git git-lfs python3-pip -y
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
sudo apt update -y
sudo apt install build-essential
sudo apt install ros-noetic-desktop python3-catkin-tools python3-rosdep -y
```
## Setup Catkin Workspace and Clone Repo
First in your home directory, create a directory called "catkin_ws" The directory doesn't necessarily have to be called "catkin_ws".
```
mkdir -p ~/catkin_ws/src
```
Then clone the repo into /catkin_ws/src:
```
cd ~/catkin_ws/src
git clone https://github.com/Uvic-Robotics-Club/uvic-rover-2025.git uvic_rover
```
Next, initialize your catkin workspace:
```
cd ~/catkin_ws/src
source /opt/ros/noetic/setup.bash
catkin_init_workspace
```
Next use rosdep to install all necessary dependencies:
```
sudo rosdep init
rosdep update
rosdep install --from-paths ~/catkin_ws/src/ --ignore-src -y --rosdistro=noetic
```
Now build the catkin workspace:
```
cd ~/catkin_ws
catkin_make
```
The catkin workspace is ready. Now you need to source the ROS setup files:
```
source ~/catkin_ws/devel/setup.bash
```
Sourcing the ROS setup files needs to be done every time you open a new terminal session. This can be automated, though will change environment variables that could cause issues when working on other things outside of the rover. This only causes issues is some special cases. To automate the sourcing process, do the following:
```
echo "alias source_uvicrover='source ~/catkin_ws/devel/setup.bash'" >> ~/.bashrc
```
Then for every time you open a new terminal session, you just need to type the following instead:
```
source_uvicrover
```