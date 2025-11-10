# Steps to setup a development container

The following steps explain how to build a Docker container, enable graphics support (e.g., rviz) and set up DevContainers in VSCode for an easier development workflow.

**Note: Make sure you have cloned this repository onto your computer before proceeding.**

## 1. Install Docker

Docker must be installed to build and run containers. This is vital for running the Dockerfile found in this repository. 

Most users install Docker Desktop, which comes with a graphical interface to manage images and containers which is helpful for visualization and troubleshooting.

### Linux

Installing Docker on Linux requires a few extra steps. Follow the official documentation (or any online resources) for your distribution.

Docker Documentation for Linux: [Docker Desktop Linux](https://docs.docker.com/desktop/setup/install/linux/)

### Windows

To install Docker: [Docker Desktop Windows](https://docs.docker.com/desktop/setup/install/windows-install/)

Make sure **WSL2** is installed and enabled when prompted during setup.

### MAC

To install Docker: [Docker Desktop MAC](https://docs.docker.com/desktop/setup/install/mac-install/)

**_NOTE: I do not have a MAC, any MAC users that attempt this, please document any significant information._**

## 2. Build the Docker Container

Once Docker is installed, open a terminal and navigate to the directory containing the Dockerfile. Then build the image using:

```
docker build -t <name_for_the_image> .
```

For example, `<image_name>` can be `uvic_rover`.

This creates a Docker image with all the dependencies defined in the Dockerfile that you can see in Docker Desktop.

<img width="1000" height="560" alt="image" src="https://github.com/user-attachments/assets/64cdfff0-4923-4298-ae51-7853341c7886" />

## 3. Running the Docker Container

Running the image starts a container which is a live environment based on your image.

**Basic Run Command:**
```
docker run -it --user ros <image_name>
```
- `-it` -- Interactive terminal (lets you access the container's shell)
- `--user ros` -- Connects as the user `ros` created in the Dockerfile.

**Recommended Run Command (with network access):**
```
docker run -it --user ros --network=host --ipc=host <image_name>
```
The `--network=host` and `--ipc=host` flags allow your container to communicate with the host system.

## 4. Graphics in Docker

By default, Docker containers don’t support GUI applications. To enable graphical programs like RViz, we need to forward the host’s X server (the system responsible for display rendering) to the container.

The setup differs slightly by operating system.

### Linux

1. Allow Docker to access your X server by running the following line in your terminal.
```
xhost +local:docker
```

2. Run the container with display access
```
docker run -it -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix <image_name>
```

### Windows

On Windows, you’ll need an external X server since Docker containers can’t directly access the Windows display.

1. Install an X Server
    - [VcXsrv](https://sourceforge.net/projects/vcxsrv/)

2. Start XLaunch and have the settings on the following images
<img width="500" height="450" alt="image" src="https://github.com/user-attachments/assets/d2ee5bdf-43fc-45bd-86b0-21783d05cc8e" />
<img width="500" height="450" alt="image" src="https://github.com/user-attachments/assets/34971a33-67b5-492a-b757-d83834e779f0" />
<img width="500" height="450" alt="image" src="https://github.com/user-attachments/assets/94448ffb-a183-4106-9006-d019f0265c34" />

3. Click finish, which starts the XServer

4. Run the container with display access
```
docker run -it -e DISPLAY=host.docker.internal:0.0 <image_name>
```

**_NOTE: Close XServer when you’re done with your session. Remember to reopen it before running GUI apps again._**

### MAC

MAC also requires an external X server. _(I don't have a MAC so this hasn't been tested)_

1. Install an X Server
    - [XQuartz](https://www.xquartz.org/)

2. Start the XServer _(add images if anyone with a MAC attempts this)_

3. Run the container with display access
```
xhost + 127.0.0.1
docker run -it -e DISPLAY=host.docker.internal:0.0 <image_name>
```

## 5. DevContainers in VS Code