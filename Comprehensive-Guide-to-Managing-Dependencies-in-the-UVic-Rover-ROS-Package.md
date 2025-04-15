This comprehensive guide will walk you through the process of properly adding dependencies to the `uvic_rover` package. It covers all necessary updates in the repository.

## What Counts as a Dependency?

A dependency includes any external ROS or system package required by your nodes or scripts to **compile**, **run**, or **generate messages and services**. Examples include ROS packages like `std_msgs`, external libraries like `robot_localization`, and message-generation tools such as `message_runtime`.

## Types of Dependencies and Relevant Steps

| Dependency Type                                            | Step 1 (`package.xml`) | Step 2 (`CMakeLists.txt`) | Step 3 (Custom Messages) |
| ---------------------------------------------------------- | ---------------------- | ------------------------- | ------------------------ |
| **Standard ROS Packages** (e.g., `tf2_ros`, `sensor_msgs`) | ✅                      | ✅                         | If message-related ✅     |
| **Custom Message Types**                                   | ❌                      | ✅                         | ✅                        |
| **Python-only Libraries** (used explicitly in scripts)     | ✅                      | ✅                         | ❌                        |

---

## The Key Difference

- **`package.xml`** declares dependencies for ROS tools and package managers.
- **`CMakeLists.txt`** instructs the ROS build system on compiling and linking these dependencies during the build process.

---

# Step-by-Step Process

## Step 1: Update `package.xml`

**Applies to:** Standard ROS and Python dependencies.

Open `uvic_rover/package.xml`

### Locate the commented section:

```xml
<!-- Core dependencies required for compiling and running the nodes -->
```

### Add your dependencies:

```xml
<build_depend>your_dependency</build_depend>
<exec_depend>your_dependency</exec_depend>
```

### Example:

```xml
<build_depend>tf2_ros</build_depend>
<exec_depend>tf2_ros</exec_depend>
```

---

## Step 2: Update `CMakeLists.txt`

**Applies to:** All dependencies.

Open `uvic_rover/CMakeLists.txt`

### Go to Section 2:

```cmake
# 2. ROS Dependencies and Package Settings
```

### Update `ROVER_PACKAGES`:

```cmake
set(ROVER_PACKAGES
    roscpp
    rospy
    std_msgs
    your_dependency  # Add your dependency here
)
```

### Go to Section 5:

```cmake
# 5. Declare Catkin Package
```

### Update `ROVER_CATKIN_PACKAGES`:

```cmake
set(ROVER_CATKIN_PACKAGES
    roscpp
    rospy
    std_msgs
    your_dependency  # Add your dependency here
)
```

---

## Step 3: Update Message Generation (if applicable)

**Applies to:** Dependencies related to custom `.msg` or `.srv` files and standard ROS message generation.

Open `uvic_rover/CMakeLists.txt`

### Go to Section 4:

```cmake
# 4. Message Generation (Optional)
```

### Add relevant dependencies:

```cmake
generate_messages(
    DEPENDENCIES
    std_msgs
    your_dependency  # Include dependency here if related to messages
)
```

---

## Step 4: Verify and Build

1. Save all changes.
2. Rebuild the workspace:

```bash
cd ~/catkin_ws_2025
catkin_make
```

3. If errors occur, carefully review the error messages. Common issues include missing declarations in either `package.xml` or `CMakeLists.txt`.

---

## Step 5: Test and Commit

1. Source your workspace:

```bash
source devel/setup.bash
```

2. Run nodes or launch files that utilize the new dependency.
3. Commit your changes:

```bash
git add .
git commit -m "Added dependency your_dependency"
git push
```