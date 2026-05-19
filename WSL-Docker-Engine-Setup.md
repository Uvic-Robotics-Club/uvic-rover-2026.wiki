# Docker Container Setup (Windows 11 + WSL2 Ubuntu 20.04)
This page documents the complete, validated setup for running our ROS Noetic devcontainer on
**Windows 11** using **Ubuntu 20.04 on WSL2**, with working **USB serial passthrough** and **GUI
applications** (e.g. RViz, rqt_graph, etc.).
> **Key idea:** run **Docker Engine inside Ubuntu WSL** (not Docker Desktop). This keeps Docker
> hosted in a full Linux environment so serial devices appear as `/dev/ttyACM*` or `/dev/ttyUSB*`
> reliably, and it avoids common issues with the `docker-desktop` virtual machine.
---
## Prerequisites
### Windows requirements
- Windows 11 (admin access recommended)
- Internet connection
- Ubuntu 20.04 installed as a WSL2 distro
### Install these tools on Windows
- Visual Studio Code (VS Code)
- VS Code extensions:
 - Remote - WSL
 - Dev Containers
- usbipd-win (USB passthrough to WSL)
- VcXsrv (X server for GUI apps)
---
## 1) Install WSL Ubuntu 20.04
Open **PowerShell (Admin)** and install WSL:
```powershell
wsl --install
```
Install Ubuntu 20.04 (Microsoft Store preferred). If supported on your system:
```powershell
wsl --install -d Ubuntu-20.04
```
Verify WSL2 and distro presence:
```powershell
wsl -l -v
```
### What these commands do
- `wsl --install`: installs Windows Subsystem for Linux (WSL) and required components.
- `wsl --install -d Ubuntu-20.04`: installs a specific Linux distribution (Ubuntu 20.04).
- `wsl -l -v`: lists installed WSL distros and shows their WSL version (1 or 2).
---
## 2) Install Docker Engine inside Ubuntu (WSL)
Enter Ubuntu WSL:
```powershell
wsl -d Ubuntu-20.04
```
Inside Ubuntu, install Docker Engine and add your user to the `docker` group:
```bash
sudo apt-get update
sudo apt-get install -y docker.io
sudo usermod -aG docker $USER
```
Restart WSL so group membership applies:
```powershell
wsl --shutdown
wsl -d Ubuntu-20.04
```
Start Docker:
- If `systemd` is enabled in your WSL:
```bash
sudo systemctl enable --now docker
```
- If `systemd` is **not** enabled (common): run `dockerd` in one Ubuntu terminal and leave it
 running:
```bash
sudo dockerd
```
Verify Docker is Ubuntu-hosted (**NOT** Docker Desktop):
```bash
docker info | grep -E "Operating System|Name|Server Version"
```
Expected: `Operating System` shows Ubuntu 20.04.x LTS and `Name` is your machine/WSL hostname. If it
says Docker Desktop, see **Troubleshooting**.
### What these commands do
- `apt-get update`: refreshes Ubuntu's package index.
- `apt-get install -y docker.io`: installs Docker Engine packages from Ubuntu repositories.
- `usermod -aG docker $USER`: allows running `docker` without `sudo` (after restart).
- `wsl --shutdown`: fully stops WSL so changes (like group membership) take effect.
- `dockerd`: starts the Docker daemon (the background service Docker needs).
- `docker info`: prints Docker daemon info so you can confirm where it is running.
---
## 3) Install VS Code + Dev Containers
Install VS Code on Windows, then install these extensions:
- Remote - WSL (Microsoft)
- Dev Containers (Microsoft)
Open VS Code once to ensure extensions activate properly.
---
## 4) Clone the repo (IMPORTANT path note)
Avoid cloning under Windows paths with spaces or apostrophes (example: `C:\Users\Name's PC\...`).
Dev Containers can fail with shell quoting errors.
Recommended: clone inside the WSL filesystem:
```bash
mkdir -p ~/repos
cd ~/repos
git clone <REPO_URL>
cd uvic-rover-2026
```
### What these commands do
- `mkdir -p ~/repos`: creates a folder for repositories (no error if it already exists).
- `git clone <REPO_URL>`: downloads the repository.
- `cd ...`: changes into the repo directory.
---
## 5) Open the repo in WSL and start the devcontainer
From Ubuntu WSL inside the repo folder, open VS Code:
```bash
code .
```
Confirm VS Code shows `WSL: Ubuntu-20.04` (bottom-left). Then open the Command Palette and run:
- `Dev Containers: Rebuild and Reopen in Container`
Success indicator: bottom-left shows `Dev Container: ...`.
### What this does
- `code .`: opens the current folder in VS Code (connected to WSL).
- Rebuild/Reopen: builds the container image and connects VS Code into it.
---
## 6) USB serial passthrough using usbipd-win
Plug in the USB device.
In PowerShell, list devices and find the `BUSID`:
```powershell
usbipd list
```
Share (bind) the device if needed:
```powershell
usbipd bind --busid <BUSID>
```
Attach the device into WSL:
```powershell
usbipd attach --wsl --busid <BUSID>
```
Verify Ubuntu sees the serial device:
```powershell
wsl -d Ubuntu-20.04 -- ls -l /dev/ttyACM* /dev/ttyUSB*
```
Expected: `/dev/ttyACM0` or `/dev/ttyUSB0` appears.
### What these commands do
- `usbipd list`: shows USB devices and their bus IDs.
- `usbipd bind`: makes the device shareable via usbip.
- `usbipd attach --wsl`: attaches the device to the WSL VM so Linux can see it.
- `ls -l /dev/ttyACM* /dev/ttyUSB*`: checks for serial devices created by the kernel.
---
## 7) Configure the devcontainer for USB
In `.devcontainer/devcontainer.json`, include a device mapping in `runArgs` (example):
```json
"--device=/dev/ttyACM0:/dev/ttyACM0"
```
If your device appears as `/dev/ttyUSB0`, map that instead.
### Serial permissions
If you see `Permission denied` opening `/dev/ttyACM0`, add `ros` to the `dialout` group in the
Dockerfile (dev stage):
```dockerfile
RUN usermod -aG dialout ros
```
Then rebuild the devcontainer.
### What these do
- `--device=...`: passes a host device node into the container.
- `dialout` group: standard Linux group that grants access to serial devices.
---
## 8) Build and source the catkin workspace
Inside the container terminal:
```bash
cd /catkin_ws
catkin_make
```
Source ROS and your workspace in any terminal where you run ROS commands:
```bash
source /opt/ros/noetic/setup.bash
source /catkin_ws/devel/setup.bash
```
Verify package visibility:
```bash
rospack find uvic_rover
```
### What these commands do
- `catkin_make`: builds the ROS 1 (catkin) workspace.
- `source /opt/ros/noetic/setup.bash`: loads ROS Noetic environment variables.
- `source /catkin_ws/devel/setup.bash`: overlays your workspace so ROS can find your packages.
- `rospack find uvic_rover`: confirms ROS can locate the package.
---
## 9) Run ROS and the IMU node (test)
Open **two** container terminals.
### Terminal A (roscore)
```bash
source /opt/ros/noetic/setup.bash
source /catkin_ws/devel/setup.bash
export ROS_MASTER_URI=http://localhost:11311
export ROS_HOSTNAME=localhost
roscore
```
### Terminal B (node)
```bash
source /opt/ros/noetic/setup.bash
source /catkin_ws/devel/setup.bash
export ROS_MASTER_URI=http://localhost:11311
export ROS_HOSTNAME=localhost
rosrun uvic_rover imu.py
```
Verify data publishing:
```bash
rostopic echo -n 1 /imu/data
```
### What these commands do
- `roscore`: starts the ROS master and core services.
- `ROS_MASTER_URI` / `ROS_HOSTNAME`: tells ROS how to find the master and advertise this machine.
- `rosrun uvic_rover imu.py`: runs the IMU publisher node.
- `rostopic echo`: prints one message from a topic to confirm publishing.
---
## 10) GUI tools (RViz / rqt_graph) on Windows via VcXsrv
Install and run **VcXsrv (XLaunch)** with:
- Multiple windows
- Start no client
- Disable access control (checked)
- In “Additional parameters for VcXsrv”, add:
```bash
-ac
```

Allow firewall prompts for **Private networks**.
**IMPORTANT:** remove `DISPLAY=host.docker.internal:0.0` from `devcontainer.json` when using WSL
Docker Engine.
In a container terminal, set `DISPLAY` dynamically:
```bash
WIN_IP=$(awk '/nameserver/ {print $2; exit}' /etc/resolv.conf)
export DISPLAY=${WIN_IP}:0.0
export QT_X11_NO_MITSHM=1
```
Test:
```bash
xeyes
```
If `xeyes` appears on Windows, GUI forwarding is working. Then you can run:
```bash
rviz
rqt_graph
```
Make it persistent (optional): append those exports to `~/.bashrc` inside the container.
### What these do
- `WIN_IP=...`: extracts the Windows host IP from WSL's resolver file.
- `DISPLAY=...`: tells Linux GUI apps where the X server is (your Windows machine).
- `QT_X11_NO_MITSHM=1`: avoids a common Qt shared-memory issue with X forwarding.
- `xeyes`: simple X11 test program to confirm GUI forwarding.
---
## Workflow (Windows users) - every session
1. Plug in USB device (if needed).
2. Start Ubuntu WSL:
```powershell
wsl -d Ubuntu-20.04
```
3. Attach USB into WSL (PowerShell):
```powershell
usbipd list
usbipd attach --wsl --busid <BUSID>
```
4. Start VcXsrv (if using GUI).
5. Start `dockerd` in Ubuntu (leave running):
```bash
sudo dockerd
```
 **Quick check:** If `sudo dockerd` says something like `/var/run/docker.pid: process with PID ___ is still running`, Docker is probably already running in this WSL session. Check with:
>
> ```bash
> docker ps
> ```
>
> If that works, you do **not** need to start `dockerd` again. If it says it cannot connect to the Docker daemon, then start Docker with the aforementioned command, and if that doesn't work, refer to the troubleshooting guide for further steps:
6. Open repo in VS Code from Ubuntu and reopen in container:
```bash
cd ~/repos/uvic-rover-2026
code .
```
7. Build and source workspace, then run `roscore` and nodes.
---
## Troubleshooting
### A) Dev Containers fails with `Unterminated quoted string`
- Cause: repo path has spaces/apostrophes under `/mnt/c/...`
- Fix: clone into `~/repos` in WSL and open via `code .`
### B) `docker info` shows Docker Desktop
- Fix: fully quit Docker Desktop, run `wsl --shutdown`, restart Ubuntu, then run `sudo dockerd`.
### C) `dockerd`: `docker.pid` says PID still running
Fix loop:
1. `ps -p <PID> -o pid,cmd`
2. If it's `dockerd`, do not start another.
3. If PID is stale:
```bash
sudo rm -f /var/run/docker.pid
sudo dockerd
```
### D) Clean stale sockets / processes (WSL Docker Engine)
```bash
sudo pkill dockerd || true
sudo pkill containerd || true
sudo rm -f /var/run/docker.sock /var/run/docker.pid
sudo dockerd
```
### E) GUI: `Can't open display` / Qt plugin errors
- Fix: ensure VcXsrv is running with Disable access control; set `DISPLAY` via `WIN_IP` from
 `/etc/resolv.conf`; test `xeyes` first.

### F) `dockerd` still fails with `metadata.db` timeout

Use this only if the normal Docker cleanup steps do not fix the issue.

This is the “reset Docker storage” step. It deletes local Docker images, containers, volumes, and build cache inside Ubuntu WSL. It does **not** delete the rover repo or your source code.

In Ubuntu WSL:

```bash
sudo pkill dockerd || true
sudo pkill containerd || true

sudo rm -rf /var/lib/docker
sudo rm -rf /var/lib/containerd

sudo rm -f /var/run/docker.sock /var/run/docker.pid
sudo rm -f /run/containerd/containerd.sock
```

Then start Docker again.

Terminal #1:

```bash
sudo dockerd
```

Leave this terminal open. It is running the Docker daemon.

Terminal #2:

```bash
docker ps
```

If Docker is working correctly, `docker ps` should print the container table instead of a Docker connection error.

After this, reopen VS Code from WSL and rebuild/reopen the dev container if needed:

```bash
code .
```
# Dev Container Files (Copy/Paste)
This section includes the exact `devcontainer.json` and `Dockerfile` used in our working setup so readers can copy/paste them directly.
## `.devcontainer/devcontainer.json`
```jsonc
// For format details, see https://aka.ms/devcontainer.json.
// For config options, see:
// https://github.com/devcontainers/templates/tree/main/src/docker-existing-dockerfile
{
  // Human-readable name shown by VS Code for this development container.
  "name": "ROS Noetic Dev Container",

  // Build the development image from the repo's Dockerfile.
  // "target": "dev" means we use the Development Image stage, not the CI/CD stage.
  "build": {
    "context": "..",
    "dockerfile": "../Dockerfile",
    "target": "dev"
  },

  // The folder VS Code opens inside the container.
  // This matches the standard ROS Catkin workspace layout.
  "workspaceFolder": "/catkin_ws",

  // Use the non-root user created in the Dockerfile.
  // This avoids doing normal development as root.
  "remoteUser": "ros",

  // Mount the local repo into the container's Catkin src directory.
  // This means edits made in VS Code affect the real files on the host.
  "mounts": [
    "source=${localWorkspaceFolder},target=/catkin_ws/src/${localWorkspaceFolderBasename},type=bind,consistency=cached"
  ],

  // Environment variables available inside the container.
  "containerEnv": {
    // Match the VcXsrv/XLaunch display number.
    // Our Windows X server is started on display 0, so ROS GUI tools use :0.0.
    "DISPLAY": ":0.0",

    // Prevent Qt-based ROS tools like rqt_graph and rviz from using X11 shared memory,
    // which can cause issues across Windows + WSL2 + Docker.
    "QT_X11_NO_MITSHM": "1"
  },

  // Extra Docker runtime arguments.
  "runArgs": [
    // Use the WSL host network directly.
    // This simplifies ROS networking because roscore and ROS nodes can use localhost normally.
    "--network=host",

    // Expose the local X11 socket to the container.
    // This allows GUI tools like xeyes, rqt_graph, rqt, and rviz to display through VcXsrv.
    "--volume", "/tmp/.X11-unix:/tmp/.X11-unix:rw",

    // Make these WSL serial devices visible inside the container.
    "--device=/dev/ttyUSB0:/dev/ttyUSB0",
    "--device=/dev/ttyACM0:/dev/ttyACM0"
  ],

  // Placeholder command that runs after the container is first created.
  // Keep this if you do not currently need extra setup, or replace it later with setup scripts.
  "postCreateCommand": "true",

  // Recommended VS Code extensions for ROS, C++, and Python development.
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
---
## `Dockerfile`
```dockerfile
#########################################################
# Development Image
#########################################################

# Full ROS Noetic desktop image on Ubuntu 20.04.
# Used for local development, including GUI tools like RViz/rqt.
FROM osrf/ros:noetic-desktop-full AS dev

LABEL maintainer="UVic Robotics <uvic.robotics@gmail.com>"

# Avoid interactive prompts during apt installs.
ARG DEBIAN_FRONTEND=noninteractive

# Basic dev tools + ROS development dependencies
#
# nano: simple terminal text editor.
# vim: more powerful terminal text editor.
# curl: downloads files/data from URLs.
# git: version control for the repo.
# git-lfs: handles large files tracked through Git LFS.
# python3-pip: installs Python packages from requirements.txt.
# build-essential: provides compilers and build tools like gcc, g++, and make.
# lsb-release: lets scripts check Ubuntu/Linux distribution info.
# gnupg2: manages package signing keys for apt repositories.
# sudo: allows the non-root dev user to run admin commands.
# iproute2: provides `ip`, useful for debugging WSL/Docker networking and display routing.
# x11-apps: provides GUI test tools like `xeyes`.
# mesa-utils: provides OpenGL test/debug tools like `glxinfo` and `glxgears`.
# libgl1-mesa-glx: provides OpenGL libraries needed by GUI tools such as RViz.
# ros-noetic-gps-common: provides GPS-related ROS message types/utilities.
# ros-noetic-robot-localization: provides EKF/UKF localization and navsat_transform_node.
RUN apt-get update && apt-get install -y \
    nano \
    vim \
    curl \
    git \
    git-lfs \
    python3-pip \
    build-essential \
    lsb-release \
    gnupg2 \
    sudo \
    iproute2 \
    x11-apps \
    mesa-utils \
    libgl1-mesa-glx \
    ros-noetic-gps-common \
    ros-noetic-robot-localization \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies used by ROS Python nodes.
COPY requirements.txt /tmp/requirements.txt
RUN python3 -m pip install --no-cache-dir -r /tmp/requirements.txt

# Create a non-root user for normal development.
# This avoids editing/building everything as root inside the container.
ARG USERNAME=ros
ARG USER_UID=1000
ARG USER_GID=$USER_UID

RUN groupadd --gid $USER_GID $USERNAME \
    && useradd -s /bin/bash --uid $USER_UID --gid $USER_GID -m $USERNAME \
    && mkdir /home/$USERNAME/.config \
    && chown $USER_UID:$USER_GID /home/$USERNAME/.config \
    && echo $USERNAME ALL=\(root\) NOPASSWD:ALL >> /etc/sudoers.d/$USERNAME \
    && chmod 0440 /etc/sudoers.d/$USERNAME

# Add the dev user to hardware-access groups.
# dialout: allows access to serial devices like /dev/ttyUSB0 and /dev/ttyACM0.
# plugdev: commonly used for removable/plugged-in device permissions.
RUN usermod -aG dialout,plugdev $USERNAME

# Configure every new terminal for ROS development.
# This sources ROS Noetic, sources the Catkin workspace when it exists,
# sets safe localhost defaults for ROS networking, and wraps catkin_make
# so a successful build is immediately sourced in the current terminal.
RUN echo "source /opt/ros/noetic/setup.bash" >> /root/.bashrc \
    && { \
        echo ""; \
        echo "# ROS auto-setup"; \
        echo "if [ -f /opt/ros/noetic/setup.bash ]; then"; \
        echo "  source /opt/ros/noetic/setup.bash"; \
        echo "fi"; \
        echo ""; \
        echo "if [ -f /catkin_ws/devel/setup.bash ]; then"; \
        echo "  source /catkin_ws/devel/setup.bash"; \
        echo "fi"; \
        echo ""; \
        echo "export ROS_MASTER_URI=\"\${ROS_MASTER_URI:-http://localhost:11311}\""; \
        echo "export ROS_HOSTNAME=\"\${ROS_HOSTNAME:-localhost}\""; \
        echo ""; \
        echo "# Wrapper: after catkin_make succeeds, source the workspace in this terminal"; \
        echo "catkin_make() {"; \
        echo "  command catkin_make \"\$@\""; \
        echo "  local status=\$?"; \
        echo "  if [ \$status -eq 0 ] && [ -f /catkin_ws/devel/setup.bash ]; then"; \
        echo "    source /catkin_ws/devel/setup.bash"; \
        echo "  fi"; \
        echo "  return \$status"; \
        echo "}"; \
    } >> /home/$USERNAME/.bashrc

# Switch to the non-root development user and create the Catkin workspace.
USER $USERNAME
WORKDIR /catkin_ws
RUN mkdir -p src

# Start an interactive shell by default.
CMD ["/bin/bash"]

#########################################################
# CI/CD Image
#########################################################

# Smaller ROS base image used for automated builds.
# This stage intentionally excludes GUI/editor/debug tools from the dev image.
FROM ros:noetic-ros-base AS ci

LABEL maintainer="UVic Robotics <uvic.robotics@gmail.com>"

# Avoid interactive prompts during apt installs.
ENV DEBIAN_FRONTEND=noninteractive

# Install only the tools and ROS dependencies needed to build/test in CI.
# --no-install-recommends keeps the CI image smaller by avoiding optional packages.
RUN apt-get update && apt-get install -y --no-install-recommends \
    git \
    python3-pip \
    ros-noetic-gps-common \
    ros-noetic-robot-localization \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies used by ROS Python nodes.
COPY requirements.txt /tmp/requirements.txt
RUN python3 -m pip install --no-cache-dir -r /tmp/requirements.txt

# Create the Catkin workspace directory.
RUN mkdir -p /catkin_ws/src
WORKDIR /catkin_ws

# Copy the repository into the CI workspace.
COPY . src/uvic_rover/

# Install ROS package dependencies declared in package.xml files.
RUN rosdep update && \
    rosdep install --from-paths src --ignore-src -r -y

# Build the Catkin workspace.
RUN /bin/bash -c "source /opt/ros/noetic/setup.bash && catkin_make"

# Start a shell with the built workspace sourced.
CMD ["/bin/bash", "-c", "source /catkin_ws/devel/setup.bash && bash"]
```
