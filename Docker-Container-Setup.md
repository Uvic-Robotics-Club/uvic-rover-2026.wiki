# Steps to Setup a Development Container

The following steps explain how to build a Docker container, enable graphics support (e.g., rviz) and set up DevContainers in VSCode for an easier development workflow.

**Note: Make sure you have cloned this repository onto your computer before proceeding.**

For additional information, I found this youtube playlist VERY helpful: https://www.youtube.com/watch?v=XcJzOYe3E6M&list=PLunhqkrRNRhaqt0UfFxxC_oj7jscss2qe

## 1. Install Docker

Docker is required to build and run the devcontainer image defined by the repository’s Dockerfile. On Windows, Docker Desktop is the most common installation and works well for general container development. However, if you need USB serial devices (e.g., microcontrollers, sensors, and other devices showing up as /dev/ttyACM* or /dev/ttyUSB*) inside the container, we recommend running Docker Engine inside Ubuntu WSL instead of Docker Desktop. This keeps Docker hosted in a full Linux environment where serial devices are exposed reliably, avoiding common passthrough issues with the docker-desktop VM.

### Linux

Installing Docker on Linux requires a few extra steps. Follow the official documentation (or any online resources) for your distribution.

Docker Documentation for Linux: [Docker Desktop Linux](https://docs.docker.com/desktop/setup/install/linux/)

### Windows

* Option A: To install Docker Desktop: [Docker Desktop Windows](https://docs.docker.com/desktop/setup/install/windows-install/)
>Make sure **WSL2** is installed and enabled when prompted during setup.

* Option B: To setup WSL Docker Engine **(recommended)**: [WSL Docker Engine](wsl-docker-engine-setup)
> If you choose option B, do not continue following the instructions on this page, refer only to the linked page on setting up WSL Docker Engine from this point forward.


### MAC

To install Docker: [Docker Desktop MAC](https://docs.docker.com/desktop/setup/install/mac-install/)

**_NOTE: I do not have a MAC, any MAC users that attempt this, please document any significant information._**

## 2. Build the Docker Container

Once Docker is installed, open a terminal and navigate to the directory containing the Dockerfile. It is important to note that the Dockerfile has multi-staging which means that different images can be created depending on which 'section' you want to excute to build. For development, build the image using:

```
docker build -t <image_name>:dev --target dev .
```

For example, `<image_name>` can be `uvic_rover`.

This creates a Docker image with all the dependencies defined in the Dockerfile that you can see in Docker Desktop. The build time may take ~20 minutes.

<img width="1000" height="560" alt="image" src="https://github.com/user-attachments/assets/64cdfff0-4923-4298-ae51-7853341c7886" />

## 3. Running the Docker Container

Running the image starts a container which is a live environment based on your image. Since we are creating an image based on a specific 'stage' in the Dockerfile, make sure `:dev` is included at the end of the `<image_name>`.

**Basic Run Command:**
```
docker run -it --user ros <image_name>:dev
```
- `-it` -- Interactive terminal (lets you access the container's shell)
- `--user ros` -- Connects as the user `ros` created in the Dockerfile.

**Recommended Run Command (with network access):**
```
docker run -it --user ros --network=host --ipc=host <image_name>:dev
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
docker run -it -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix <image_name>:dev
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
docker run -it -e DISPLAY=host.docker.internal:0.0 <image_name>:dev
```

**_NOTE: Close XServer when you’re done with your session. Remember to reopen it before running GUI apps again._**

### MAC

MAC also requires an external X server.

1. Install an X Server
    - [XQuartz](https://www.xquartz.org/)

2. Start the XServer and Open the XQuartz Terminal
<img width="495" height="470" alt="xquartz_openup" src="https://github.com/user-attachments/assets/29d76ae3-adbe-4dd3-a35f-327093e9dbea" />

3. Run the container with display access in the XQuartz terminal opened up in step 2
```
xhost + 127.0.0.1
```
*run the `xhost +localhost` command if you encounter the Authorization issue in docker container*

4. Run the command in the MacOS terminal (not the XQuartz terminal)
```
docker run -it -e DISPLAY=host.docker.internal:0.0 <image_name>:dev
```

5. To verify if the XQuartz works, do the following
```
sudo apt-get update
sudo apt-get install -y x11-apps
xeyes
```

If you can see the GUI window, then it means the XQuartz is correctly set up.

<img width="229" height="205" alt="xeyes" src="https://github.com/user-attachments/assets/2687c9c1-d665-4465-a0da-5072da1b767d" />

## 5. DevContainers in VS Code

Dev Containers provide a seamless development workflow by allowing VS Code to automatically build, open, and connect to a Docker container as your development environment.

_NOTE: This repository is configured for ROS Noetic on Ubuntu 20.04. Since most host systems (Windows, MAC, etc.) don't natively support that environment, DevContainers are the easiest way to ensure everything works as expected._

### Without DevContainers
Normally, without Dev Containers, you would:
1. Work on your code locally on your computer (outside Docker).
2. When ready to test, manually run your Docker image and mount your repository into the container like so:
```
docker run -it -v /path/to/your/repo:/home/ros/your_repo <image_name>:dev
```
This mounts your local repository folder into the Docker container so that changes you make are visible inside the container.

However, this workflow is clunky — it requires you to manually mount volumes, re-run the container whenever you rebuild, and switch between environments to edit and test your code. You could create a shared folder for easier access, but even that approach is not ideal for active development.

### With DevContainers
Dev Containers streamline all of this by integrating directly with Docker and VS Code. Here’s what happens behind the scenes:
1. VS Code uses the `.devcontainer/devcontainer.json` file to build your Docker image using the provided `Dockerfile`.
2. It then launches a container from that image and automatically mounts your repository inside it.
3. You are seamlessly connected to the container through VS Code which allows:
    - Edit code in your repository
    - Access the terminal directly inside the container
    - Run and test ROS commands (roscore, rosrun, etc.) without leaving VS Code

This creates a consistent, reproducible development environment that matches the rover’s setup without needing to manually manage container mounts or dependency issues.

### Steps to run DevContainers

1. First get the Remote Development Extension
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/14c688cb-b0d1-4a90-93bf-c982dd9d6b37" />

2. Make sure you have this folder path from the root of the directory
    - `.devcontainer/devcontainer.json`

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/9942b129-743e-45bd-9fd7-b73b509c97ad" />

3. Make sure the devcontainer.json file is the following:

```
// For format details, see https://aka.ms/devcontainer.json. For config options, see the
// README at: https://github.com/devcontainers/templates/tree/main/src/docker-existing-dockerfile
{
	"name": "ROS Noetic Dev Container",
	"build": {
		"context": "..",
		"dockerfile": "../Dockerfile",
		"target": "dev"
	},
	"workspaceFolder": "/catkin_ws",
	"remoteUser": "ros",
	"mounts": [
		"source=${localWorkspaceFolder},target=/catkin_ws/src/${localWorkspaceFolderBasename},type=bind,consistency=cached"
	],
	"runArgs": [
		"--network=host",
		"--env", "DISPLAY=host.docker.internal:0.0",
		"--env", "QT_X11_NO_MITSHM=1",
		"--volume", "/tmp/.X11-unix:/tmp/.X11-unix:rw"
	],
	"postCreateCommand": "rosdep update",
	"customizations": {
		"vscode": {
			"extensions": [
				"ms-iot.vscode-ros",
				"ms-vscode.cpptools",
				"ms-python.python",
				"ms-python.vscode-pylance"
			]
		}
	}
}
```

**_NOTE: The following lines may be different for each OS (this snippet is for Windows)_**

```
"--network=host",
"--env", "DISPLAY=host.docker.internal:0.0",
"--env", "QT_X11_NO_MITSHM=1",
"--volume", "/tmp/.X11-unix:/tmp/.X11-unix:rw"
```

4. Then select from the bottom bar in VSCode,
<img width="915" height="82" alt="image" src="https://github.com/user-attachments/assets/298adbbe-c16a-419c-91bb-556fa14cd16b" />

5. Select 'Reopen in container', then 'From Dockerfile' and click 'ok'

This should open the repository in the Docker container, a working Ubuntu + ROS environment for you to develop in.
