# 🧠 Software Architecture

This page describes how ORION's software layers connect — from the embedded firmware on the ESP32s up to the ROS 2 tools running on the developer PC. For installation and deployment, see [Software Setup](Software-Setup) and [Running ORION](Running-ORION).

---

## 📋 Index

- [🗺️ System Overview](#️-system-overview)
- [⚡ Embedded Layer – ESP32 via µ-ROS](#-embedded-layer--esp32-via-µ-ros)
  - [ESP32 #1 – Motor & Servo Control](#esp32-1--motor--servo-control)
  - [ESP32 #2 – Interaction](#esp32-2--interaction)
- [🎛️ Control Layer – ros2_control](#️-control-layer--ros2_control)
- [📐 Description Layer – URDF & TF](#-description-layer--urdf--tf)
- [📡 Sensor Layer](#-sensor-layer)
- [🚀 Application Layer – Bringup & Utils](#-application-layer--bringup--utils)
- [🖥️ External Layer – PC Tools](#️-external-layer--pc-tools)
- [📚 Topic Reference](#-topic-reference)

---

## 🗺️ System Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                        🖥️  Developer PC                             │
│                                                                     │
│   ┌──────────────┐   ┌──────────────┐   ┌────────────────────────┐ │
│   │  🕹️ teleop   │   │  👁️  RViz2   │   │  🗺️ Nav2 / SLAM       │ │
│   │  orion_tools │   │              │   │  orion_tools           │ │
│   └──────┬───────┘   └──────────────┘   └────────────────────────┘ │
│          │        ROS 2 DDS  (ROS_DOMAIN_ID = 0)                    │
└──────────┼──────────────────────────────────────────────────────────┘
           │  🌐  Network
┌──────────┼──────────────────────────────────────────────────────────┐
│          │             🍓  Raspberry Pi                             │
│          ▼                                                          │
│   ┌──────────────────────────────────────────────────────────────┐ │
│   │                   🚀  orion_bringup                          │ │
│   │        (launches all nodes below as a single command)        │ │
│   └───────┬──────────────────────────┬───────────────────────────┘ │
│           │                          │                             │
│   ┌───────▼────────┐     ┌───────────▼──────────────────────────┐ │
│   │ 📐 orion_      │     │         🎛️  ros2_control             │ │
│   │  description   │     │  ┌────────────────────────────────┐  │ │
│   │                │     │  │  mobile_base_controller        │  │ │
│   │ robot_state_   │     │  │  (DiffDriveController)         │  │ │
│   │ publisher      │     │  ├────────────────────────────────┤  │ │
│   │                │     │  │  joint_state_broadcaster       │  │ │
│   │ /tf            │     │  ├────────────────────────────────┤  │ │
│   │ /robot_        │     │  │  forward_command_controller    │  │ │
│   │  description   │     │  │  (servos)                      │  │ │
│   └───────┬────────┘     │  └───────────────┬────────────────┘  │ │
│           │              │   orion_control   │  hardware iface   │ │
│           │              └───────────────────┼──────────────────┘ │
│           │                                  │ µ-ROS topics        │
│   ┌───────▼──────────────────────────────────▼──────────────────┐ │
│   │                   ⚡  µ-ROS Agent                            │ │
│   │        (bridges ESP32 µ-ROS nodes ↔ ROS 2 DDS)             │ │
│   └──────────────────────┬───────────────────────────────────────┘ │
│                          │ Serial (udev symlinks)                   │
│   ┌──────────────────────┼───────────────────────────────────────┐ │
│   │   📡  Sensor Layer   │                                       │ │
│   │  LD19 LiDAR → /scan  │                                       │ │
│   │  Camera → /camera/.. │                                       │ │
│   │  IMU → /imu  (G-Mov) │                                       │ │
│   └──────────────────────┘                                       │ │
└─────────────────────────────────────────────────────────────────────┘
           │ Serial (/dev/ttyESP32_1)       │ Serial (/dev/ttyESP32_2)
┌──────────▼──────────────┐     ┌───────────▼──────────────────────┐
│  ⚡ ESP32 #1            │     │  ⚡ ESP32 #2                      │
│  orion_ctl_micro_ros    │     │  orion_interaction_micro_ros      │
│  (First floor)          │     │  (Fourth floor)                  │
│                         │     │                                  │
│  DC motors (L298N)      │     │  Screen (ILI9225)                │
│  Encoders               │     │  Touch sensors (×4)              │
│  Servos (MG996R)        │     │  Emotion display                 │
└─────────────────────────┘     └──────────────────────────────────┘
```

---

## ⚡ Embedded Layer – ESP32 via µ-ROS

ORION runs two independent ESP32 boards, each with its own µ-ROS firmware flashed via PlatformIO. Both communicate with ROS 2 through the **µ-ROS agent** running on the RPi, using dedicated serial ports.

### ESP32 #1 – Motor & Servo Control

**Port:** `/dev/ttyESP32_1` · **Location:** First floor · **Package:** `orion_ctl_micro_ros`

This board closes the low-level control loop for the mobile base. It reads encoders and drives the DC motors via an L298N driver, and also positions the two MG996R servo arms.

| Direction | Topic | Type | Description |
|---|---|---|---|
| 📤 Publishes | `diff_ctl_left_enc` | `Int64` | Left encoder tick count |
| 📤 Publishes | `diff_ctl_right_enc` | `Int64` | Right encoder tick count |
| 📤 Publishes | `fwd_servo_left_feedback` | `Float32` | Left servo position feedback |
| 📤 Publishes | `fwd_servo_right_feedback` | `Float32` | Right servo position feedback |
| 📥 Subscribes | `diff_ctl_motor_cmd` | `Int64MultiArray` | Motor speed command `[left, right]` |
| 📥 Subscribes | `fwd_servo_left_cmd` | `Float32` | Left servo position command (rad) |
| 📥 Subscribes | `fwd_servo_right_cmd` | `Float32` | Right servo position command (rad) |

> ⚠️ A watchdog timeout of **1000 ms** is implemented: if no motor command is received within that window, the motors stop automatically. This is a safety feature — do not rely on the last command persisting.

---

### ESP32 #2 – Interaction

**Port:** `/dev/ttyESP32_2` · **Location:** Fourth floor · **Package:** `orion_interaction_micro_ros`

This board manages the human-facing components: the ILI9225 TFT screen (for displaying emotions) and four capacitive touch sensors.

| Direction | Topic | Type | Description |
|---|---|---|---|
| 📤 Publishes | `interaction/touch_ur` | `Bool` | Upper-right touch sensor state |
| 📤 Publishes | `interaction/touch_ul` | `Bool` | Upper-left touch sensor state |
| 📤 Publishes | `interaction/touch_lr` | `Bool` | Lower-right touch sensor state |
| 📤 Publishes | `interaction/touch_ll` | `Bool` | Lower-left touch sensor state |
| 📤 Publishes | `heartbeat` | — | Liveness signal from ESP32 #2 |
| 📥 Subscribes | `/emotion/int` | `Int32` | Emotion index [0–6] to display on screen |

---

## 🎛️ Control Layer – ros2_control

`orion_control` provides the **hardware interface** that bridges `ros2_control` with the µ-ROS topics from ESP32 #1. Three controllers run on top of it:

| 🎛️ Controller | Role | Key topics |
|---|---|---|
| `mobile_base_controller` | DiffDriveController — converts `/cmd_vel` to wheel commands and computes `/odom` | `/mobile_base_controller/cmd_vel` (in), `/odom` (out) |
| `joint_state_broadcaster` | Reads joint states from the hardware interface and publishes them | `/joint_states` (out) |
| `forward_command_controller` | Passes servo position commands directly to the hardware interface | `/forward_command_controller/commands` (in) |

**Data flow through the control layer:**

```
/cmd_vel (TwistStamped)
    └──▶ mobile_base_controller
             └──▶ hardware interface (orion_control)
                      └──▶ diff_ctl_motor_cmd  ──▶  ESP32 #1  ──▶  DC motors

ESP32 #1  ──▶  diff_ctl_left_enc / diff_ctl_right_enc
                    └──▶ hardware interface
                              ├──▶ /joint_states  ──▶  robot_state_publisher  ──▶  /tf
                              └──▶ /odom
```

> 💡 The hardware interface also forwards servo commands:
> `/forward_command_controller/commands` → hardware interface → `fwd_servo_left_cmd` / `fwd_servo_right_cmd` → ESP32 #1

---

## 📐 Description Layer – URDF & TF

`orion_description` contains the URDF/XACRO model of the robot. `robot_state_publisher` loads it and continuously broadcasts the TF tree.

**Key outputs:**

| Topic | Description |
|---|---|
| `/robot_description` | Full URDF string (latched) |
| `/tf` | Dynamic transforms (joints updated from `/joint_states`) |
| `/tf_static` | Static transforms (fixed frames: sensors, base footprint) |

**XACRO parameters** allow enabling/disabling hardware at description level:
- 🦾 `servo` — include or exclude arm joints
- 📷 `g_mov` — include G-Mov camera mount and IMU frame
- 🎮 `simplified` — use a reduced collision model (lighter simulation)
- 🍓 `rasp` — select RPi4 or RPi5 mesh variant

---

## 📡 Sensor Layer

Sensors run as independent nodes launched by `orion_bringup`. Each publishes to standard ROS 2 topics.

| 🔧 Hardware | 📦 Package | 📤 Key topics |
|---|---|---|
| 📡 LD19 LiDAR | `ldrobot_lidar_ros2` | `/scan` (`LaserScan`) |
| 🟢 MaixSense A010 | `depth_maixsense_a010` | `/camera/depth/...` |
| 🔴 OS30A | `depth_ydlidar_os30a` | `/camera/...` |
| 🔵 Orbbec Astra S | `depth_orbbec_astra` | `/camera/color/...`, `/camera/depth/...` |
| 🍓 RPi Camera OV5647 | `camera_ros` | `/camera/image_raw` |
| 🧭 MPU6050 IMU | `orion_utils_py` (G-Mov) | `/imu` (`Imu`) |

> 💡 The LD19 driver runs as a **lifecycle node**. `orion_bringup` handles its activation automatically. If `/scan` is not publishing, check the lifecycle state: `ros2 lifecycle get /ldrobot_lidar_ros2_node`.

---

## 🚀 Application Layer – Bringup & Utils

### orion_bringup

The single entry point for the real robot. One launch command starts every component: `robot_state_publisher`, `ros2_control`, `µ-ROS agent` (×2), LiDAR driver, camera driver, and optionally the IMU and Pi Camera nodes.

```bash
ros2 launch orion_bringup bringup.launch.py camera:=a010 g_mov:=true rasp:=rpi4
```

### orion_utils_py / orion_utils_cpp

Standalone utility nodes for diagnostics, calibration, and demo tasks. Notable nodes:

| 🛠️ Node | Description |
|---|---|
| `laser_filter` | Filters `/scan` to remove blind zones caused by the robot body |
| `mpu_calibration` | Calibrates MPU6050 offsets and saves them to file |
| `servo_demo` | Simple servo sweep for arm validation |
| `accelerometer_node` | Publishes calibrated `/imu` data from MPU6050 |

---

## 🖥️ External Layer – PC Tools

These run on the developer PC and connect to the robot via ROS 2 DDS over the local network.

| 📦 Package | Description |
|---|---|
| 🕹️ `orion_teleop` | Keyboard and joystick teleoperation — see [Running ORION](Running-ORION#️-teleoperation) |
| 🗺️ `orion_navigation` | Nav2 configuration for autonomous navigation |
| 🧭 `orion_slam` | SLAM Toolbox and Cartographer configurations for mapping |
| 👁️ RViz2 | Visualization of TF, LaserScan, RobotModel, camera images, and odometry |

> ⚠️ **Domain ID reminder:** µ-ROS firmware is hardcoded to `ROS_DOMAIN_ID=0`. All PC tools must also use domain 0 when working with the real robot. Simulation can use any domain ID.

---

## 📚 Topic Reference

Quick-reference table of all key topics in the system:

| 📤 Topic | 📦 Source | 📥 Consumer | Type |
|---|---|---|---|
| `diff_ctl_left_enc` | ESP32 #1 (µ-ROS) | orion_control HW iface | `Int64` |
| `diff_ctl_right_enc` | ESP32 #1 (µ-ROS) | orion_control HW iface | `Int64` |
| `fwd_servo_left_feedback` | ESP32 #1 (µ-ROS) | orion_control HW iface | `Float32` |
| `fwd_servo_right_feedback` | ESP32 #1 (µ-ROS) | orion_control HW iface | `Float32` |
| `diff_ctl_motor_cmd` | orion_control HW iface | ESP32 #1 (µ-ROS) | `Int64MultiArray` |
| `fwd_servo_left_cmd` | orion_control HW iface | ESP32 #1 (µ-ROS) | `Float32` |
| `fwd_servo_right_cmd` | orion_control HW iface | ESP32 #1 (µ-ROS) | `Float32` |
| `interaction/touch_ur/ul/lr/ll` | ESP32 #2 (µ-ROS) | Application nodes | `Bool` |
| `/emotion/int` | Application nodes | ESP32 #2 (µ-ROS) | `Int32` |
| `/cmd_vel` | teleop / Nav2 | mobile_base_controller | `TwistStamped` |
| `/odom` | mobile_base_controller | Nav2 / RViz2 | `Odometry` |
| `/joint_states` | joint_state_broadcaster | robot_state_publisher | `JointState` |
| `/robot_description` | robot_state_publisher | RViz2 / Nav2 | `String` |
| `/tf` · `/tf_static` | robot_state_publisher | All nodes | `TFMessage` |
| `/scan` | LD19 driver | Nav2 / SLAM / RViz2 | `LaserScan` |
| `/imu` | orion_utils_py (G-Mov) | Nav2 / RViz2 | `Imu` |
| `/camera/...` | Camera driver | Nav2 / RViz2 | varies |

---
