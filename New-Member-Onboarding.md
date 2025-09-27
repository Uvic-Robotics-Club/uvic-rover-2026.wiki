# ROS Introduction

## What is ROS?
ROS stands for Robot Operating System. Despite its name, it’s not an operating system like Linux or Windows. Instead, it’s an open-source framework that provides:
- A collection of software libraries and tools for robot development.
- Packages that solve common robotics problems (e.g., SLAM, EKF, navigation, perception).
- A huge ecosystem of community-supported packages (e.g., zed_ros_wrapper for ZED cameras).

There are currently two major versions:
- ROS 1 (Noetic is the latest, supported until 2025)
- ROS 2 (Foxy, Humble, Iron, etc.)

For our robotics club, we use ROS 1 Noetic, since some of our hardware and software dependencies require it.

## How does ROS work? (High-Level Overview)
ROS is built around the idea of modularity. Instead of writing one giant program to control a robot, you break it into smaller processes called nodes, which communicate with each other.

To start development, we create a catkin workspace, which:
- Provides a place to organize and build ROS packages
- Compiles code and manages dependencies
- Structures the development environment

Think of the catkin workspace as your project folder where all your robot’s code lives.

### Key Concepts in ROS
#### Nodes
- A node is an executable (program) in ROS.
- Each node does one specific job (e.g., read sensor data, control motors).
- Nodes communicate with each other using ROS communication tools.

#### Topics & Messages
- Topics are named communication channels.
- One node can publish data to a topic, while another node subscribes to receive it.
- Data sent over topics are messages, which are structured pieces of data (e.g., integers, strings, sensor data, images).
- Example: A camera node publishes image data to /camera/image_raw, and another node subscribes to /camera/image_raw for processing.

<img width="697" height="557" alt="image" src="https://github.com/user-attachments/assets/f645aa3b-a64f-425b-9b38-abf1529553ba" />

#### Services
- While topics are continuous streams of data, services are request/response interactions.
- Example: A node asks another to perform an action (e.g., “Take a snapshot”) and waits for a reply.

<img width="814" height="414" alt="image" src="https://github.com/user-attachments/assets/1fc3d3cb-e0fb-4418-be9c-5b725e04c6cc" />

#### Master and roscore
- The ROS Master manages communication between nodes.
- Roscore starts the Master and other essential services (must be running before launching nodes).
- Rosout is used for logging and debugging messages (like printf or console.log for ROS)

#### Launch Files
- A launch file is a script that starts multiple nodes at once.
- Instead of running each node manually, you can configure them in one .launch file for convenience.
- Example: Starting the robot’s camera, motor controller, and navigation system together.

### Visualization Tools
ROS comes with tools to help understand what’s happening in your system:
- **RViz:** Visualizes sensor data (maps, points clouds, images, robot state).
- **Rqt_graph:** Shows how nodes and topics are connected.
- **MapViz:** Useful for mapping and geospatial visualization.

These tools are essential for debugging. And are also useful tools as a GUI for visualizing Robot data when it is operating.

## ROS Tutorials
A great beginner resource can be found on the ROS website itself. Follow the link below to a Tutorials page that goes over the concepts explained above in more detail while also coding along. It is enough to only do the beginner level tutorials to understand ROS basics.

- https://wiki.ros.org/ROS/Tutorials

# Software System Diagram

<img width="700" height="650" alt="Rover_Diagram" src="https://github.com/user-attachments/assets/1b970b44-22ed-4b96-886b-cdf60fe7654a" />

_Figure 1:_ Diagram from https://github.com/danielsnider/ros-rover

Due to our relatively limited experience in building rovers, our team will use this architecture as a baseline for our own system diagram. The diagram comes from a rover developed for the University Rover Challenge (URC), and it outlines how different hardware components, ORS packages, and software nodes interact.

At a high level, the rover’s software system can be divided into several subsystems:
- **Autonomous System:** Handles navigation and mapping. This includes packages like rtabmap for SLAM, waypoint following, and obstacle detection using 3D point clouds.
- **Drive System:** Converts joystick or autonomous navigation commands into motor signals. It uses nodes like drive_telelop for manual control and cmd_vel_mux to merge commands from different sources (teleop and autonomous).
- **Odometry System:** Provides the rover’s position and movement estimates. This comes from sensors such as the IMU (inertial measurement unit), GPS, and visual odometry from the depth camera. These inputs are fused together using extended Kalman filters (ekf_localization_node).
- **Navigation Stack:** A core ROS package (move_base) that ties everything together. It uses planners and costmaps to determine safe paths to goals while avoiding obstacles.
- **Visualization & Feedback:** Tools like RViz, MapViz, and camera feeds give real-time feedback, helping us debug and understand how the rover perceives the world.

This architecture provides us with a proven, modular framework. Each block in the diagram represents a node, package, or tool that can be adopted for our rover. Team members are encouraged to research each subsystem in more detail, since topics like localization, mapping, and navigation can get complex but are essential to rover development.
