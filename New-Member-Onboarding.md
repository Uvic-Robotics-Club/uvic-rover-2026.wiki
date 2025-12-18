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
