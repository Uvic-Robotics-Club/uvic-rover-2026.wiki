_Note: Ubuntu needs to be installed prior to installing ROS._
# Ubuntu Environment

**Our dev environment needs Ubuntu 20.04 because we want to run the version of ROS called 'noetic'**. This is the highest version that our base computer (on the rover) can run. We highly recommend running Ubuntu 20.04 LTS natively since it'll be the smoothest experience. If you aren't comfortable with a sole Linux OS, there are tutorials out there for dual booting. You will likely need 40-60 GB of space for your Linux partition.

However there are other options shown below:
- **Ubuntu 20.04 LTS in a Virtual Machine:** [Virtual Machine Setup](vm-setup)
- **Ubuntu 20.04 LTS Docker Container:** [Docker Container Setup](docker-container-setup)
- **Ubuntu 20.04 LTS running in WSL:**
- **Ubuntu 20.04 LTS dual booting:** Follow the step-by-step tutorial -> https://www.youtube.com/watch?v=-iSAyiicyQY

It is strongly recommended to run **Ubuntu on a virtual machine** or **Ubuntu with docker container** if you are not comfortable doing a Linux partition. Ubuntu in WSL is not recommended due to the inability to interface with USB ports and no available GUIs (that we know of).

# ROS Environment
_Note: If you run a **docker container**, then you don't need to setup ROS. The docker container comes with the ROS environment setup so the following information is not relevant._

To work with ROS, first ROS needs to installed on your computer (within the Ubuntu Environment). Secondly, a catkin workspace needs to be created which is required when working with ROS. A catkin workspace is a directory where you organize and build your ROS packages. For more information on catkin_workspaces, refer to: https://wiki.ros.org/catkin/workspaces

It is important to note that this GitHub repo is essentially a ROS package. This means that every person will have their own personal catkin workspace setup where they will clone this repo into their workspace.

## ROS Setup
The following page goes over installing ROS and cloning the repo:
[ROS Setup](ros-setup)
