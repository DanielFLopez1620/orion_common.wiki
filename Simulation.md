# 🤖 Simulation

This page covers the full simulation stack for ORION using **Gazebo Harmonic** and **ROS 2 Jazzy**. The simulation lives in the [`orion_gz`](https://github.com/DanielFLopez1620/orion_gz) repository and shares the same URDF model, ros2_control interface, and sensor configuration as the real robot.

---

## 📋 Index

- [🗂️ Overview](#️-overview)
- [📦 Prerequisites](#-prerequisites)
- [🚀 Quick Start (Recommended)](#-quick-start-recommended)
- [🗺️ Launch File Reference](#️-launch-file-reference)
  - [rsp_gz.launch.py](#rsp_gzlaunchpy)
  - [spawn_robot.launch.py](#spawn_robotlaunchpy)
  - [gz_ros.launch.py](#gz_roslaunchpy)
  - [gz_ros2_control.launch.py](#gz_ros2_controllaunchpy)
- [🌍 Worlds](#-worlds)
- [🎛️ Control Modes](#️-control-modes)
- [📡 Bridge Configuration](#-bridge-configuration)
- [👁️ RViz2 Visualization](#️-rviz2-visualization)
- [🐳 Docker Setup](#-docker-setup)
- [🗺️ SLAM & Navigation](#️-slam--navigation)
- [⚡ Performance Tips](#-performance-tips)
- [⚠️ Troubleshooting](#️-troubleshooting)

---

## 🗂️ Overview

`orion_gz` provides four launch files arranged in a hierarchy — each one builds on the previous:

```
rsp_gz.launch.py          ← Robot State Publisher (GZ-compatible URDF)
    └──▶ spawn_robot.launch.py   ← Starts GZ + spawns ORION
              └──▶ gz_ros.launch.py        ← Adds sensor/actuator bridges (bridge-only mode)
              └──▶ gz_ros2_control.launch.py ← Adds ros2_control controllers (recommended)
```

Two control modes are available:

| Mode | Launch file | When to use |
|---|---|---|
| 🎛️ **ros2_control** *(recommended)* | `gz_ros2_control.launch.py` | Nav2, SLAM, or any workflow that matches the real robot interface |
| 🌉 **Bridges only** | `gz_ros.launch.py` | Quick manual tests, topic-level experiments |

---

## 📦 Prerequisites

### 🖥️ Using the DevContainer (easiest)

`orion_gz` ships its own devcontainer that inherits from `orion_dev`. Open the `orion_gz` folder in VS Code and select **Reopen in Container**. Gazebo Harmonic and all dependencies are pre-installed.

> ⚠️ The `orion_gz` devcontainer uses **`ROS_DOMAIN_ID=16`** to avoid interference with the real robot stack (which runs on domain 0). Set the same domain on any external tool (e.g., a teleop terminal) that needs to communicate with the simulation:
> ```bash
> export ROS_DOMAIN_ID=16
> ```

### 🔧 Native install

If you are using `orion_dev` directly, Gazebo Harmonic is already present. Build the simulation workspace:

```bash
cd ~/ws
colcon build --symlink-install --packages-select orion_gz
source install/setup.bash
```

> 💡 X11 forwarding must be enabled before starting the container — Gazebo requires a display:
> ```bash
> xhost +local:docker
> ```

---

## 🚀 Quick Start (Recommended)

Launch the full simulation with `ros2_control` active in a single command:

```bash
ros2 launch orion_gz gz_ros2_control.launch.py \
    camera:=os30a \
    rasp:=rpi5 \
    world:=simple_obstacles.sdf \
    servo:=true
```

Wait ~10 seconds for the controllers to load, then verify:

```bash
ros2 control list_controllers
# Expected: mobile_base_controller, joint_state_broadcaster,
#           simple_left_arm_controller, simple_right_arm_controller — all 'active'
```

Send a velocity command:

```bash
ros2 topic pub --once /mobile_base_controller/cmd_vel geometry_msgs/msg/TwistStamped \
    "{header: {frame_id: 'base_link'}, twist: {linear: {x: 0.2}, angular: {z: 0.0}}}"
```

---

## 🗺️ Launch File Reference

All launch files share a common set of arguments. Each level adds new ones on top.

### rsp_gz.launch.py

Publishes the robot description with Gazebo-compatible absolute mesh paths. Used as a building block — not typically launched directly.

| Argument | Options | Default | Description |
|---|---|---|---|
| `camera` | `os30a`, `astra_s`, `a010` | `os30a` | 📷 Camera module |
| `servo` | `true` / `false` | `true` | 💪 Include arm servos |
| `g_mov` | `true` / `false` | `false` | 🤖 G-Mov pan/tilt module (requires `camera:=a010`) |
| `rasp` | `rpi4`, `rpi5` | `rpi5` | 🍓 RPi model (affects URDF mesh variant) |
| `simplified` | `true` / `false` | `false` | ⚡ Remove decorative meshes for better performance |
| `ros2_control` | `true` / `false` | `false` | 🎛️ Include ros2_control hardware interface tags |
| `motor` | `100`, `1000` | `100` | ⚙️ Motor speed parameter (rpm) |

---

### spawn_robot.launch.py

Includes `rsp_gz.launch.py`, starts Gazebo Harmonic, and spawns the ORION model.

Additional arguments:

| Argument | Options | Default | Description |
|---|---|---|---|
| `world` | see [Worlds](#-worlds) | `custom_empty.sdf` | 🌍 Simulation world |
| `x`, `y`, `z` | float | `0.0`, `0.0`, `0.5` | 📍 Initial robot position |
| `R`, `P`, `Y` | float (rad) | `0.0`, `0.0`, `3.1416` | 🔄 Initial orientation |
| `entity` | string | `orion` | 🏷️ Model name inside GZ |
| `ros_bridge` | `true` / `false` | `false` | 🌉 Enable ROS-GZ clock bridge |

---

### gz_ros.launch.py

Extends `spawn_robot.launch.py` with sensor and actuator bridges. Control mode: **bridge-only** (no ros2_control).

```bash
ros2 launch orion_gz gz_ros.launch.py camera:=os30a rasp:=rpi5 servo:=true
```

Bridges loaded at runtime based on arguments:

| Condition | Bridge config | Topics covered |
|---|---|---|
| Always | `base_bridge.yaml` | `/odom`, `/tf`, `/joint_states`, `/cmd_vel`, `/scan` |
| `servo:=true` | `servo_bridge.yaml` | Arm servo commands |
| `camera:=astra_s` | `astra_bridge.yaml` | Color, depth, camera_info |
| `camera:=a010` | `a010_bridge.yaml` | Depth, camera_info |
| `camera:=os30a` | `os30a_bridge.yaml` | Color, depth, camera_info |
| `camera:=a010 g_mov:=true` | `g_mov_bridge.yaml` | Pi Cam image, IMU, G-Mov servo |

The `laser_filter` node from `orion_utils_py` is also launched to publish `/scan_filtered`.

> 💡 Point clouds are disabled by default in all camera bridges for performance. To enable them, uncomment the relevant entries in the YAML files under `orion_gz/config/`.

---

### gz_ros2_control.launch.py

**Recommended for Nav2, SLAM, and robot-equivalent control.** Extends `spawn_robot.launch.py` with `ros2_control:=true` URDF tags, sensor bridges, and automatic controller loading.

```bash
ros2 launch orion_gz gz_ros2_control.launch.py \
    camera:=os30a rasp:=rpi5 servo:=true
```

Controllers loaded after a 10-second delay (to let GZ finish spawning):

| Controller | Condition | Role |
|---|---|---|
| `mobile_base_controller` | Always | DiffDriveController — `/cmd_vel` → wheel commands, `/odom` out |
| `joint_state_broadcaster` | Always | Publishes `/joint_states` |
| `simple_left_arm_controller` | `servo:=true` | Left arm servo position |
| `simple_right_arm_controller` | `servo:=true` | Right arm servo position |
| `g_mov_servo_controller` | `camera:=a010 g_mov:=true` | Pan/tilt servo |

> ⚠️ The 10-second wait is intentional. If `ros2 control list_controllers` shows controllers as `inactive` immediately after launch, wait a few more seconds and re-check.

---

## 🌍 Worlds

Five SDF worlds are included in `orion_gz/world/`:

| World | `world` argument | Best for |
|---|---|---|
| Empty | `custom_empty.sdf` | Initial bring-up, controller checks |
| Simple obstacles | `simple_obstacles.sdf` | Basic navigation tests |
| More obstacles | `more_obstacles.sdf` | Complex navigation and avoidance |
| Mapping maze | `mapping_maze.sdf` | SLAM and map building |
| Turtle world | `turtle_world.sdf` | Benchmark scenarios (TurtleBot3-inspired) |

> ⚠️ The world filename (without `.sdf`) must match the `<world name="...">` tag inside the SDF file. Renaming a world file without updating the internal name will break the bridge config placeholder substitution.

---

## 🎛️ Control Modes

ORION's simulation supports two independent control paths:

```
gz_ros.launch.py                    gz_ros2_control.launch.py
─────────────────                   ─────────────────────────
/cmd_vel (Twist/TwistStamped)       /mobile_base_controller/cmd_vel (TwistStamped)
    └──▶ ros_gz_bridge                   └──▶ mobile_base_controller (ros2_control)
              └──▶ GZ DiffDrive              └──▶ gz_ros2_control plugin
                        └──▶ motors               └──▶ GZ DiffDrive → motors
```

**Use `gz_ros.launch.py` when:**
- Running quick manual tests
- Exploring topics without the full controller overhead
- The 10-second controller startup delay is undesirable

**Use `gz_ros2_control.launch.py` when:**
- Running Nav2 or SLAM (both expect the ros2_control topic interface)
- Validating control behavior before deploying to the real robot
- Using `orion_tools` for teleoperation or navigation

---

## 📡 Bridge Configuration

All bridge YAML files are in `orion_gz/config/`. They use two dynamic placeholders substituted at launch time:

- `<entity>` — robot model name (default: `orion`)
- `<world>` — world name (default: `custom_empty`)

The full set:

| File | Purpose |
|---|---|
| `base_bridge.yaml` | Core: odometry, TF, joint states, cmd_vel, LiDAR scan |
| `servo_bridge.yaml` | Arm servo commands (loaded when `servo:=true`) |
| `astra_bridge.yaml` | Orbbec Astra S color + depth + camera_info |
| `a010_bridge.yaml` | MaixSense A010 depth + camera_info |
| `os30a_bridge.yaml` | OS30A color + depth + camera_info |
| `g_mov_bridge.yaml` | G-Mov Pi Cam image, IMU data, pan/tilt servo |
| `g_mov_short_bridge.yaml` | G-Mov Pi Cam image only (no servo bridge) |
| `ros2_ctl_extra_bridge.yaml` | Minimal bridge for ros2_control mode (scan only) |

---

## 👁️ RViz2 Visualization

Four RViz2 configs are provided, one per camera configuration:

| Config | Camera | Displays |
|---|---|---|
| `visualization.rviz` | Any | Robot model, TF, LaserScan (base_link view) |
| `vis_astra.rviz` | `astra_s` | + color image, depth image, point cloud (odom view) |
| `vis_a010.rviz` | `a010` | + depth image, Pi Cam color image (odom view) |
| `vis_os30a.rviz` | `os30a` | + color image, depth image, point cloud (odom view) |

Launch RViz2 with a config:

```bash
ros2 run rviz2 rviz2 -d ~/ws/src/orion_gz/orion_gz/rviz/vis_os30a.rviz
```

---

## 🐳 Docker Setup

`orion_gz` ships its own devcontainer in `orion_gz_docker/dev/`, which adds a thin simulation layer on top of `orion_dev`:

```
osrf/ros:jazzy-ros-base
    └──▶ orion_base
              └──▶ orion_dev  (ROS 2 Jazzy + Gazebo Harmonic)
                        └──▶ orion_gz_dev  (simulation-specific layer)
```

**Build and open:**

```bash
# Step 1 — ensure orion_base and orion_dev are already built (see Docker Guide)

# Step 2 — open orion_gz in VS Code and select Reopen in Container
```

`post_create.sh` clones `orion_common` (for the URDF) and runs `rosdep install` automatically on first start.

**Key devcontainer settings:**

| Setting | Value | Notes |
|---|---|---|
| `ROS_DOMAIN_ID` | `16` | Isolated from real robot (domain 0) |
| X11 | Forwarded | Required for Gazebo and RViz2 |
| GPU | Disabled by default | Enable with NVIDIA Container Toolkit |

> 💡 If building `orion_gz` from within `orion_dev` (the PC devcontainer) instead of `orion_gz_dev`, Gazebo Harmonic is already available — no separate image needed. `orion_gz_dev` is useful for working on the simulation package in isolation.

---

## 🗺️ SLAM & Navigation

`orion_gz` provides the simulation environment; **`orion_tools`** provides the SLAM and Nav2 configurations. The recommended workflow:

1. Start the simulation (terminal 1):
   ```bash
   ros2 launch orion_gz gz_ros2_control.launch.py camera:=os30a world:=mapping_maze.sdf
   ```

2. Launch SLAM or Nav2 from `orion_tools` (terminal 2, same `ROS_DOMAIN_ID`):
   ```bash
   # SLAM example (see orion_tools for exact command)
   ros2 launch orion_slam slam.launch.py use_sim_time:=true
   ```

3. Teleoperate to build the map (terminal 3):
   ```bash
   ros2 launch orion_teleop joystick_stamped.launch.py
   ```

> 💡 Always pass `use_sim_time:=true` to Nav2 and SLAM nodes when running in simulation. The ROS-GZ clock bridge (`ros_bridge:=true`) is enabled by default in `gz_ros2_control.launch.py`.

---

## ⚡ Performance Tips

- **Slow frame rate or lag:** Enable the simplified model: `simplified:=true` — removes decorative meshes and reduces joint count.
- **High CPU from cameras:** Disable point cloud bridges (comment out `POINT_CLOUD_PACKED` entries in the relevant YAML in `orion_gz/config/`).
- **Clear accumulated GZ logs:**
  ```bash
  sudo rm -rf ~/.gz/sim/log/*
  ```
- **Enable GPU rendering:** Ensure the NVIDIA Container Toolkit is installed and uncomment `--gpus all` in `devcontainer.json`. Without GPU, Gazebo falls back to CPU rendering.
- **Camera not needed:** Omit the camera entirely by only launching with `ros2_ctl_extra_bridge.yaml` (LiDAR scan only).

---

## ⚠️ Troubleshooting

### 🖼️ Gazebo window does not open (`cannot connect to X server`)

X11 forwarding is not enabled. Run on the host before starting the container:

```bash
xhost +local:docker
```

### ⏳ Controllers show `inactive` right after launch

The 10-second controller loading delay in `gz_ros2_control.launch.py` has not elapsed yet. Wait and re-check:

```bash
ros2 control list_controllers
```

### 🌍 Bridge config error: world name not found

The `<world>` placeholder in bridge YAMLs is derived from the `world` argument (filename without `.sdf`). If you renamed a world file, also update the `<world name="...">` tag inside the SDF.

### 🤖 Robot spawns but does not move

1. Confirm the correct launch file: `gz_ros2_control.launch.py` for ros2_control, `gz_ros.launch.py` for bridge-only.
2. For ros2_control: check that `mobile_base_controller` is `active` with `ros2 control list_controllers`.
3. For bridge-only: publish directly to the GZ-bridged topic and confirm `/odom` is being received.

### 👤 `fatal: detected dubious ownership` in git

Bind-mount ownership mismatch. Fix on the host:

```bash
sudo chown -R $USER:$USER /path/to/orion_gz
```

### 🔵 Orbbec Astra S not visible in simulation

Point clouds and camera streams from the Astra S are available in `gz_ros2_control` mode only if the bridge is active. Verify `camera:=astra_s` was passed and the `astra_bridge.yaml` is loaded:

```bash
ros2 topic list | grep camera
```

---
