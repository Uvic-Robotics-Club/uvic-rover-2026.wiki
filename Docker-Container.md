# Steps to setup a development container

The following steps build a docker container, sets up graphics (e.g., rviz) and utilizes devcontainers in VSCode for easy development.

**It is important that you clone the repository for this on your computer.**

## 1. Download Docker

Firstly, Docker needs to be downloaded to build any docker containers. This is vital for running the Dockerfile found in this repository. 

For installing Docker, many download Docker Desktop. Basically this installs Docker alongside a GUI application that shows you all docker images and docker containers you have built. It is an organizational and management tool.

The steps to install Docker are different for each OS.

### Linux

The steps are a little more involved for Linux. Follow the official documentation (or any online resources) to get Docker Desktop (or just Docker) installed.

Docker Documentation for Linux: [Docker Desktop Linux](https://docs.docker.com/desktop/setup/install/linux/)

### Windows

To install Docker: [Docker Desktop Windows](https://docs.docker.com/desktop/setup/install/windows-install/)

### MAC

To install Docker: [Docker Desktop MAC](https://docs.docker.com/desktop/setup/install/mac-install/)

**_NOTE: I do not have a MAC, any MAC users that attempt this, please document any significant information._**

## 2. Build the Docker Container

Building the docker image is simple. First, in your terminal, make sure you are in the directory with the Dockerfile. Then run the following command:

```
docker build -t {name_for_the_image} .
```

## 3. Running the Docker Container

Running the docker image creates a docker container. Now many flags and parameters can be set to give more access to your docker container depending on your needs. The simplest way to run a docker image is:

```
docker run -it --user ros {image_name}
```

The `-it` flag stands for _interactive terminal_ which automatically remote connects you to the docker container. And the `--user` flag is how you connect with the _ros_ user (that is created in the Dockerfile).

But for a more robust connection, run the following command:

```
docker run -it --user ros --network=host --ipc=host {image_name}
```

The additional flags just make sure your docker container is connected to the network your host machine is connected to.

## 4. Graphics in Docker

Since Docker relies on the command line (terminal) to run applications. It doesn't natively support GUI applications (e.g., rviz). This means additional steps need to be done to enable GUI forwarding from the docker container to the host machine to utilize it's DISPLAY environment to run GUI applications. The steps are different for each OS.

### Linux

1. Allow Docker to access your X server by running the following line in your terminal.
```
xhost +local:docker
```

2. Run the container with display access
```
docker run -it -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix {image_name}
```

### Windows

Compared to Linux, this requires a bit more work. Since Docker needs an X server, you need to install one on your computer to enable GUI forwarding.

1. Install an X Server
    - [VcXsrv](https://sourceforge.net/projects/vcxsrv/)

2. Start XLaunch and have the settings on the following images
<img width="500" height="450" alt="image" src="https://github.com/user-attachments/assets/d2ee5bdf-43fc-45bd-86b0-21783d05cc8e" />
<img width="500" height="450" alt="image" src="https://github.com/user-attachments/assets/34971a33-67b5-492a-b757-d83834e779f0" />
<img width="500" height="450" alt="image" src="https://github.com/user-attachments/assets/94448ffb-a183-4106-9006-d019f0265c34" />

3. Click finish, which starts the XServer

4. Run the container with display access
```
docker run -it -e DISPLAY=host.docker.internal:0.0 {image_name}
```

**_NOTE: Shut off XServer once you are done with your session. Turn it on before running the docker container._**

### MAC

Similar to Windows, this requires a bit more work. An X server needs to be installed on your computer to enable GUI forwarding. _(I don't have a MAC so this hasn't been tested)_

1. Install an X Server
    - [XQuartz](https://www.xquartz.org/)

2. Start the XServer _(add images if anyone with a MAC attempts this)_

3. Run the container with display access
```
xhost + 127.0.0.1
docker run -it -e DISPLAY=host.docker.internal:0.0 {image_name}
```

## 5. DevContainers in VS Code