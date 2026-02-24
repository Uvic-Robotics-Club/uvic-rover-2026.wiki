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
