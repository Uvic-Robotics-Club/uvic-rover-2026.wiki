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