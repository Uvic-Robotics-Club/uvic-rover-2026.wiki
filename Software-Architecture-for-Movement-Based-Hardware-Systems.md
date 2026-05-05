> This document outlines the recommended layered architecture for any ROS-based system that controls physical actuators — drive bases, robotic arms, linear stages, etc. The pattern separates concerns cleanly so each layer can be developed, tested, and swapped independently.

# Layered Separation of Concerns
Every movement system should be organized into five distinct layers, each with a single responsibility.

<img width="600" height="70" alt="image" src="https://github.com/user-attachments/assets/96e9db4f-aa8c-4398-8bbc-a226ec82f49b" />

### 1. Input Source

**What it does:** Reads raw signals from a controller, sensor, or planning algorithm and publishes them to a ROS topic — no logic applied.

**Examples:**
- Joystick/gamepad → `ros-joy` node publishes to `/joy`
- Autonomous planner → publishes to `/cmd_vel` or a system-specific topic
- GUI slider → publishes a raw value topic

**Key rule:** This layer does nothing but read and re-publish. No dead-zones, no scaling, no safety checks.

### 2. Abstraction / Input Processing Layer

**What it does:** Translates raw input into semantically meaningful, system-ready commands. This is where user-facing tuning lives.

**Responsibilities:**
- Apply dead-zones (ignore noise near zero)
- Apply response curves (linear, exponential, etc.)
- Map raw axes/buttons to named actions (`left_speed`, `right_speed`, `joint_angle`, etc.)
- Handle input-source disconnects gracefully (publish zero/safe commands)
- Publish to a well-defined topic (e.g., `/drive/cmd_vel`, `/arm/cmd`)

**Key rule:** Output should be in real, physical units or normalized values that downstream layers can consume without knowing the input source.

### 3. Command / Motor Node

**What it does:** Acts as the safety gatekeeper between software commands and hardware execution.

**Responsibilities:**
- Subscribe to the processed command topic
- Enforce an E-Stop: immediately zero all outputs on trigger
- Run a watchdog timer: if no command is received within a timeout window, halt motion
- Clamp values to safe operating ranges
- Forward validated commands to the HAL

**Key rule:** Hardware never moves unless this node explicitly approves and forwards a command. All safety enforcement lives here.

### 4. HAL - Hardware Abstraction Layer

**What it does:** Routes validated commands to the correct backend — real hardware or simulation — through a unified interface.

```
set_motor_speed(left: float, right: float)  # drive
set_joint_position(joint_id: int, angle: float)  # arm
stop_all()
```

**Responsibilities:**
- Expose a consistent API regardless of backend
- Load either the real hardware driver or the simulation driver at startup
- Enforce physical limits (max speed, max torque, joint range of motion)
- Abstract away hardware-specific protocols (PWM, CAN bus, serial, etc.)

**Key rule:** The Command Node should never know — or care — whether it is talking to real motors or a simulator.

### 5. Physical Hardware / Simulation Backend

**What it does:** The concrete implementation behind the HAL interface.
Real hardware: Drives PWM signals, CAN bus messages, or serial commands to motor controllers.

**Simulation:** Sends velocity/position commands to Gazebo, updates a RViz visualization, or prints to a mock console for unit testing.

**Key rule:** Swapping backends requires changing only this layer and the HAL's startup configuration — nothing above it changes.

# System-Level Concerns
**State Machine**
Every movement system should maintain an explicit state to prevent undefined behaviour:

**Control Logic**
The _rules_ of motion (how fast to turn, how to blend axes, joint trajectories) are a design concern, not an architecture concern. Define them as a specification that the Abstraction Layer and HAL implement. Keep this document separate and version-controlled.
