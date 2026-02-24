# Docker Container Setup (Windows 11 + WSL2 Ubuntu 20.04)

This page documents the **fully working** setup for running our **ROS Noetic** dev environment inside a Docker devcontainer on **Windows 11**, with:

- ✅ Docker engine hosted in **Ubuntu WSL** (NOT Docker Desktop)
- ✅ USB serial devices (e.g. sensors, microcontrollers, etc.) visible inside the container as `/dev/ttyACM*` / `/dev/ttyUSB*`
- ✅ ROS GUI tools (e.g. RViz, rqt_graph, etc.) working via **VcXsrv** on Windows

> **Why we do it this way (Windows):** Docker Desktop runs containers inside the `docker-desktop` WSL VM, which commonly fails to expose USB serial devices as Linux TTYs. Running **Docker Engine inside Ubuntu WSL** keeps Docker hosted in a “real” Linux environment where USB serial is exposed reliably.