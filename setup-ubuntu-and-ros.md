# Ubuntu Environment

Our dev environment needs Ubuntu 20.04 because we want to run the version of ROS called 'noetic'. This is the highest version that our base computer (on the rover) can run. We highly recommend running Ubuntu 20.04 LTS natively since it'll be the smoothest experience. If you aren't comfortable with a sole Linux OS, there are tutorials out there for dual booting. You will likely need 40-60 GB of space for your Linux partition.

However there are other options shown below:
- Ubuntu 20.04 LTS in a Virtual Machine
- Ubuntu 20.04 LTS Docker Container
- Ubuntu 20.04 LTS running in WSL
- Ubuntu 20.04 LTS dual booting

It is strongly recommended to run **Ubuntu on a virtual machine** or **Ubuntu with docker container** if you are not comfortable doing a Linux partition (dual booting). Ubuntu in WSL is not recommended due to the inability to interface with USB ports and no available GUIs (that we know of).

## For Virtual Machines

### Windows Virtual Machine
Download VirtualBox to run the Ubuntu ISO.

**Here is the link to the Ubuntu 20.04 ISO:**
- https://releases.ubuntu.com/focal/

![269822874-558e5412-6949-4879-9dc4-4c2fc6b922be](https://github.com/user-attachments/assets/afe4a67d-71e2-46b1-804c-beeb58d756f9)

Here is a tutorial to setup the virtual machine:
- https://ubuntu.com/tutorials/how-to-run-ubuntu-desktop-on-a-virtual-machine-using-virtualbox#1-overview

_**Note:** You may need to turn off a setting in your BIOS if you haven't already to enable virtualization and run these VMs._ [Why my VM is returning an Error](https://www.partitionwizard.com/partitionmanager/amd-v-is-disabled-in-the-bios.html)

![302143220-2874ab7f-0c6a-426a-83e4-63d25d6d5536](https://github.com/user-attachments/assets/0ea71050-1d05-421a-bf94-8c23e33a1377)

### MAC Virtual Machine 
Download [UTM](https://mac.getutm.app/) to run the Ubuntu ISO.

**The following Ubuntu 20.04 ISO must be used:** ubuntu-20.04.5-live-server-arm64.iso
- https://cdimage.ubuntu.com/releases/focal/release/

Follow this tutorial (0:00 - 10:36): https://www.youtube.com/watch?v=JrNS3brSnmA  
This should provide the steps for downloading UTM, setting up the VM, installing the Ubuntu server, and installing GNOME Desktop. 

**Note:** Memory (RAM), CPU cores, storage size can be adjusted depending on your computer. Ask ChatGPT to determine what would work best with your particular MacBook.

## For Ubuntu Docker Container

**Explain Docker Here**

The following wiki page goes into detail about how to setup the Docker Container and Visual Studio Dev Containers for a seamless work environment on Linux, Windows, and Mac.

[Docker Container](docker-container)

## For Windows 10 Dual Boot

Follow the step-by-step tutorial of the following youtube video. It is comprehensive and explains all steps clearly.

https://www.youtube.com/watch?v=-iSAyiicyQY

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