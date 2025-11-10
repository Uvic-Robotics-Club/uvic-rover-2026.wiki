# What is Docker?
Docker is a platform designed to make it easier to develop, deploy and run applications using containers. Containers package up an application with all the parts required (such as libraries and dependencies) and then ship it as one package. This ensures that the application runs reliably across various computing environments (different OS’s, microcontrollers, and the cloud).

The key difference between VMs and dockers is that dockers share the Host's kernel (a software component that controls everything in the OS) while VMs use the kernel of the OS image. So basically VMs are more computationally heavy as opposed to dockers.

# How does Docker work? (In our context)
To create a docker container, which is a running package containing all our dependencies needed for our use case, we need a Dockerfile. A Dockerfile essentially uses an existing docker image (for example, a docker image for Ubuntu 20.04) and then adds additional dependencies and libraries for the final docker image that we need to for our application.

So in other words, the Dockerfile in this repo uses the Ubuntu 20.04 docker image, goes step-by-step through the key installations we want on our Ubuntu image, then installs ROS noetic (and other ROS dependencies) and finally runs a command for sourcing our ROS workspace. This ensures that when we build our docker image, everything is installed in the package. And then when we run the docker image, it has sourced our ROS workspace so that we can go into the docker image (terminal), run `roscore` and it won't through any issues.

Key terminology: A docker container is a running docker image. We create a docker image (by building a Dockerfile). And then we can treat the docker container as a VM, by remote connecting to the container's terminal. 

# Why use Docker?
As mentioned above, a docker container is less computation heavy as opposed to a VM. This means that once a docker container is setup, it is easier to manage in terms of performance, memory, and backing up work. Additionally, it allows for:
- Running incompatible software/OS that isn't possible on your current computer setup
- Standardizing build/test environment to avoid any minor issues related to dependencies
- Standardizing dev environment to again, avoid any minor issues related to dependencies
- Simplifying deployment for when we want to push our system onto the Rover computer