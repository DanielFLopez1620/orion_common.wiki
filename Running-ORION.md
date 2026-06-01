# 🤖 Running ORION

This page covers the full operational workflow for the real robot: from one-time host preparation to teleoperating ORION for the first time. For the initial software installation, see [Software Setup](Software-Setup).

---

## 📋 Index

- [🛠️ Host Setup (run once)](#️-host-setup-run-once)
- [✅ Pre-flight Checklist](#-pre-flight-checklist)
- [🚀 Starting the Robot](#-starting-the-robot)
  - [🐳 Docker path](#-docker-path)
  - [🔧 Native ROS 2 path](#-native-ros-2-path)
- [🌐 PC ↔ Robot Communication](#-pc--robot-communication)
- [🔍 Verifying Robot Operation](#-verifying-robot-operation)
- [🕹️ Teleoperation](#️-teleoperation)
- [🔴 Safe Shutdown](#-safe-shutdown)

---

## 🛠️ Host Setup (run once)

Before building or running any container on the Raspberry Pi, prepare the host with the provided setup script. Run it **once** from the root of the cloned repository:

```bash
bash orion_docker/robot/setup_host.sh
```

This script takes care of all host-level prerequisites that cannot live inside Docker:

| Task | Details |
|---|---|
| 📋 Udev rules | Copies `orion_bringup/example_udev.rules` → `/etc/udev/rules.d/99-orion.rules` |
| 👤 User groups | Adds current user to `dialout`, `i2c`, `pwm`, `video`, and `docker` |
| 🔌 I2C bus | Enables `dtparam=i2c_arm=on` in `/boot/firmware/config.txt` (MPU6050) |
| 📷 Pi Camera | Adds `camera_auto_detect=0` and `dtoverlay=ov5647` for OV5647 support |
| ⚙️ Hardware PWM | Adds `dtoverlay=pwm,gpiopin=12,func=4` for MG996R servo |
| 🔧 dma_heap rule | Installs `/etc/udev/rules.d/99-dma-heap.rules` for non-root libcamera access |
| 🔄 pwm-setup.service | Exports PWM channel before container start |
| 🚀 orion_robot.service | Installs and enables the Docker autostart systemd service |

> ⚠️ **After running the script**, edit the udev rules to match the actual attributes of **your** specific devices — serial numbers and ID_PATH values differ between units:
>
> ```bash
> sudo nano /etc/udev/rules.d/99-orion.rules
> ```
>
> Refer to the **Udev rules** section in [`orion_bringup/README.md`](https://github.com/DanielFLopez1620/orion_common/tree/main/orion_bringup) for guidance on reading device attributes.

> 📷 **Pi Camera (G-Mov module):** If you plan to use `g_mov:=true`, the script checks for the host-level `libcamera` RPi fork and the `~/picam_ws` workspace. These are **not** installed automatically — follow [`docs/cam/README.md`](https://github.com/DanielFLopez1620/orion_common/tree/main/docs/cam) steps 4–10 to build and install them before using the G-Mov module.

> 🔁 **Reboot or log out/in** after running the script for all group changes and device tree overlays to take effect.

---

## ✅ Pre-flight Checklist

> 🐳 **Docker note:** `/dev` is mounted into the container at start time. Any device plugged in **after** the container starts will not be visible inside it. Always connect all peripherals **before** starting.

🔌 Connect all devices and verify their symlinks are present on the host:

```bash
# 🤖 Always required
ls -la /dev/ttyESP32_1 /dev/ttyESP32_2 /dev/ttyLD19

# 📷 Camera-specific (only the one you use)
ls -la /dev/ttyA010    # MaixSense A010
# ls -la /dev/astra_s  # Orbbec Astra S (USB device)
# OS30A requires no extra device — its serial is configured directly in the launch file

# 🧭 Required when using G-Mov module (g_mov:=true)
ls -la /dev/i2c-1
```

📷 Camera device summary:

| Camera | Device needed | Notes |
|---|---|---|
| 🟢 MaixSense A010 | `/dev/ttyA010` | Udev rule required |
| 🔵 Orbbec Astra S | `/dev/astra_s` (USB) | Udev rule required |
| 🔴 OS30A | None | Serial path is set in the launch file |
| 🍓 RPi Camera (G-Mov) | No extra device | Requires `libcamera` host build and `~/picam_ws` |

---

## 🚀 Starting the Robot

### 🐳 Docker path

The `setup_host.sh` script already installed and enabled `orion_robot.service`. This service runs a `docker run` command that starts the container and launches the ROS 2 bringup automatically on boot.

⚙️ **Manage the service manually:**

```bash
# ▶️ Start
sudo systemctl start orion_robot.service

# ⏹️ Stop
sudo systemctl stop orion_robot.service

# 🔍 Check status
systemctl status orion_robot.service

# 📜 Follow live logs
journalctl -u orion_robot.service -f
```

🖥️ **Manual run** (useful for testing or overriding arguments):

```bash
# 🤖 Basic — no G-Mov
docker run --rm --privileged --network host \
    --ulimit rtprio=99 --ulimit memlock=-1 \
    -v /dev:/dev \
    -e ROS_DOMAIN_ID=0 \
    orion_robot:latest \
    ros2 launch orion_bringup bringup.launch.py camera:=a010 ctl_type:=micro_ros

# 📷 With G-Mov module (exposes host libcamera fork and picam_ws to the container)
docker run --rm --privileged --network host \
    --ulimit rtprio=99 --ulimit memlock=-1 \
    -v /dev:/dev \
    -v /usr/local:/usr/local:ro \
    -v ~/picam_ws:/home/orion_user/picam_ws:ro \
    -e ROS_DOMAIN_ID=0 \
    -e LD_LIBRARY_PATH=/usr/local/lib/aarch64-linux-gnu \
    -e LIBCAMERA_IPA_MODULE_PATH=/usr/local/lib/aarch64-linux-gnu/libcamera \
    -e LIBCAMERA_IPA_PROXY_PATH=/usr/local/libexec/libcamera \
    orion_robot:latest \
    ros2 launch orion_bringup bringup.launch.py camera:=a010 rasp:=rpi4 g_mov:=true ctl_type:=micro_ros
```

---

### 🔧 Native ROS 2 path

For a native setup, create a startup script that validates the environment before launching:

**Step 1 — 📝 Create the startup script:**

```bash
sudo nano /usr/local/bin/startup_robot.sh
```

```bash
#!/bin/bash
set -e

G_MOV="true"        # Options: true, false
CAMERA_TYPE="a010"  # Options: a010, astra_s, os30a

echo "⏳ Waiting for internet connection..."
while ! ping -c 1 8.8.8.8 &>/dev/null; do sleep 1; done

for DEV in /dev/ttyESP32_1 /dev/ttyESP32_2 /dev/ttyLD19; do
    echo "⏳ Waiting for $DEV..."
    while [ ! -e "$DEV" ]; do sleep 1; done
done

if [ "$CAMERA_TYPE" == "a010" ]; then
    while [ ! -e /dev/ttyA010 ]; do sleep 1; done
elif [ "$CAMERA_TYPE" == "astra_s" ]; then
    while ! lsusb | grep -i "2bc5" &>/dev/null; do sleep 1; done
fi

source /opt/ros/jazzy/setup.bash
source ~/ros2_ws/install/setup.bash

echo "🚀 Launching ORION bringup..."
ros2 launch orion_bringup bringup.launch.py camera:=$CAMERA_TYPE g_mov:=$G_MOV
```

**Step 2 — 🔗 Link it to a systemd service:**

```bash
sudo chmod +x /usr/local/bin/startup_robot.sh
sudo nano /etc/systemd/system/startup_robot.service
```

```ini
[Unit]
Description=Startup ROS2 Bringup Service
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/usr/local/bin/startup_robot.sh
User=<your_user>
Environment=HOME=/home/<your_user>
WorkingDirectory=/home/<your_user>
Restart=on-failure
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

**Step 3 — ▶️ Enable and start:**

```bash
sudo systemctl daemon-reload
sudo systemctl enable startup_robot.service
sudo systemctl start startup_robot.service
```

**📜 Monitor logs:**

```bash
journalctl -u startup_robot.service -f
```

---

## 🌐 PC ↔ Robot Communication

ORION uses ROS 2's DDS layer for PC-to-robot communication over the network. Keep these rules in mind:

> ⚠️ **µ-ROS is hardcoded to `ROS_DOMAIN_ID=0`**. The embedded firmware uses domain 0 and cannot be changed without recompiling. Always run the real robot on domain 0. Simulation has no such restriction and can use any domain ID.

🖥️ **On your developer PC**, set the same domain before any ROS 2 command:

```bash
export ROS_DOMAIN_ID=0
# Or add it to ~/.bashrc to persist:
echo "export ROS_DOMAIN_ID=0" >> ~/.bashrc
```

🔀 **DDS middleware options** — ORION has been tested with:

| DDS | Notes |
|---|---|
| ⚡ FastDDS (default) | Works out of the box, no extra config needed |
| 🌀 CycloneDDS | Also functional; may produce type-hash warnings from micro-ROS nodes — these are harmless and can be ignored |

To switch to CycloneDDS:

```bash
sudo apt install ros-jazzy-rmw-cyclonedds-cpp
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
```

👁️ **Visualizing in RViz2 from the PC:**

Once both PC and robot share domain 0 and are on the same network, open RViz2 on the PC and add the relevant displays (LaserScan, RobotModel, TF, camera topics). The robot's topics will be discovered automatically.

```bash
rviz2
```

---

## 🔍 Verifying Robot Operation

Once the bringup is running, confirm each subsystem is active:

**📡 Check all active topics:**

```bash
ros2 topic list
```

**🗂️ Key topics to verify:**

| Topic | Expected source | Notes |
|---|---|---|
| 🚗 `/mobile_base_controller/cmd_vel` | ros2_control | Differential drive controller ready |
| 🦾 `/joint_states` | ros2_control | Wheel and servo joint states |
| 📍 `/odom` | orion_base (µ-ROS) | Odometry from ESP32 #1 |
| 📡 `/scan` | LD19 driver | LiDAR point cloud |
| 🧭 `/imu` | µ-ROS (G-Mov only) | MPU6050 accelerometer |
| 📷 `/camera/...` | Camera driver | Varies by camera selection |

**🎛️ Check ros2_control controllers:**

```bash
ros2 control list_controllers
# Expected: mobile_base_controller and joint_state_broadcaster as 'active'
```

**⚡ Check µ-ROS agent connection:**

Look in the bringup logs for messages like `[micro_ros_agent] Client connected` for both ESP32s. If missing, check udev rules and serial port connections.

---

## 🕹️ Teleoperation

> 💡 Teleoperation requires [`orion_tools`](https://github.com/DanielFLopez1620/orion_tools) to be cloned and built on your developer PC. On the PC, set `ROS_DOMAIN_ID=0` before running any teleop command.

### ⌨️ Keyboard

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard \
    --ros-args \
    -p stamped:=true \
    -p frame_id:="base_link" \
    --remap cmd_vel:=/mobile_base_controller/cmd_vel
```

> 📐 Check [`orion_teleop/config/joystick_config.yaml`](https://github.com/DanielFLopez1620/orion_tools/tree/main/orion_teleop/config) for the recommended velocity limits to avoid mechanical stress.

### 🎮 Joystick (Xbox / PS3)

```bash
ros2 launch orion_teleop joystick_stamped.launch.py
# Optional arguments:
#   joy_config: ps3 or xbox (default: xbox)
#   joy_vel:    cmd_vel topic (default: /mobile_base_controller/cmd_vel)
#   joy_dev:    controller port (default: 0 for /dev/input/js0)
```

---

## 🔴 Safe Shutdown

Always stop the robot software before unplugging power. Cutting power while the RPi or ESP32 are writing state can corrupt the filesystem.

### 🐳 Docker path

```bash
# ✅ Via systemd (preferred)
sudo systemctl stop orion_robot.service

# 🛑 Or directly via Docker
docker stop orion_robot
```

### 🔧 Native path

```bash
sudo systemctl stop startup_robot.service
```

### 🍓 Then power off the RPi

```bash
sudo poweroff
```

> 🔋 After the RPi shuts down, wait for the green activity LED to stop blinking before switching off the battery. The robot's 3-state switch can then be moved to the off position.

---
