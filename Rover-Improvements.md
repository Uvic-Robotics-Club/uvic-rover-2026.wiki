**Arm Control**   
One of the key issues identified was the lack of testing on the arm operator side. Controlling the arm was difficult due to the camera latency, which caused delays in the video feed. Movements were delayed and not intuitive. In addition, the arm was controlled by inputting commands through the terminal, making the operation and usability inefficient and inconvenient.    
To address this, we will conduct more testing throughout development and improve the arm’s inverse kinematics. Instead of relying on terminal commands for control, we will integrate a Logitech Joystick Extreme 3D Pro to control the arm instead. 

**Camera Setup**  
Last year, the rover had three cameras: a front-facing camera at the base, another positioned to view the arm and front of the rover, and a third to monitor the front motors. The camera setup did not optimize visibility, which led to operational difficulties.  
To improve this, camera angles must be adjusted to optimize visibility. Integrating a camera mount motor would be beneficial to the design, as it would allow cameras to be adjusted remotely. 

**Front Rotational Motors**  
There was a misalignment issue with the worm gear motor, a front rotational motor used to turn the wheels. If both front wheels turned simultaneously, the misalignment issue would occur. During the competition, this was mitigated by turning each front wheel individually.    
To fix this issue, the code for the drivetrain and steering should be improved to allow both front wheels to turn at the same time without misalignment. Testing will be conducted during development to minimize errors. 

**Sensors**  
In the previous design, the rover did not have enough sensors to accurately track movement. The worm gear had a relative motor built-in, which provided information on position changes. However, there was no absolute encoder to provide the exact position of a rotating component at any time.  
To address this issue, more sensors and an absolute encoder must be integrated into the rover’s design. These changes will improve the movement precision. 

**3D-Depth Camera and Network**  
There were problems with sending 3D images and point cloud data over the network. This prevented the 3D-depth camera from functioning as intended. As a result, it could only be used as a typical camera positioned at the front base of the rover.  
Testing still needs to be completed to determine the direct cause of this issue. Team members must learn how to properly use the 3D-depth camera. Through the competition setup or between two computers using the ROS network, testing can be conducted.

**Different Configurations on Antenna**  
To reduce latency, different configurations on the antenna can be implemented to improve network performance. Adjusting parameters could provide better signal reach. 

**Launch Process of the Rover**  
During previous competitions, the procedures to launch the rover were manually completed. This can become time-consuming.  
To improve the launch process of the rover, the procedure should be automated to increase efficiency and simplicity. 
