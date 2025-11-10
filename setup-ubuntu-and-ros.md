# Ubuntu Environment

**Our dev environment needs Ubuntu 20.04 because we want to run the version of ROS called 'noetic'**. This is the highest version that our base computer (on the rover) can run. We highly recommend running Ubuntu 20.04 LTS natively since it'll be the smoothest experience. If you aren't comfortable with a sole Linux OS, there are tutorials out there for dual booting. You will likely need 40-60 GB of space for your Linux partition.

However there are other options shown below:
- Ubuntu 20.04 LTS in a Virtual Machine
- Ubuntu 20.04 LTS Docker Container
- Ubuntu 20.04 LTS running in WSL
- Ubuntu 20.04 LTS dual booting

It is strongly recommended to run **Ubuntu on a virtual machine** or **Ubuntu with docker container** if you are not comfortable doing a Linux partition. Ubuntu in WSL is not recommended due to the inability to interface with USB ports and no available GUIs (that we know of).

The following page goes over the different ways of setting up an Ubuntu environment (virtual machine, docker, dual booting):
[Ubuntu Setup](ubuntu-setup)
