# 📡 Sensors & Modules

This page covers the hardware connection, udev setup, software activation, and verification for every sensor and optional module supported by ORION. For full udev guidance, see [`orion_bringup/README.md`](https://github.com/DanielFLopez1620/orion_common/tree/main/orion_bringup).

---

## 📋 Index

- [🗂️ Sensor Overview](#️-sensor-overview)
- [📡 LD19 LiDAR](#-ld19-lidar)
- [🟢 MaixSense A010](#-maixsense-a010)
- [🔴 OS30A](#-os30a)
- [🔵 Orbbec Astra S](#-orbbec-astra-s)
- [🤖 G-Mov Module](#-g-mov-module)
  - [📷 RPi Camera OV5647](#-rpi-camera-ov5647)
  - [🧭 MPU6050 IMU](#-mpu6050-imu)
  - [💪 Pan/Tilt Servo](#-pantilt-servo)

---

## 🗂️ Sensor Overview

| Sensor | Role | `camera` arg | Device | Udev rule |
|---|---|---|---|---|
| 📡 LD19 LiDAR | 2D scan, always required | — | `/dev/ttyLD19` | ✅ Required |
| 🟢 MaixSense A010 | Depth camera | `a010` | `/dev/ttyA010` | ✅ Required |
| 🔴 OS30A | RGBD camera | `os30a` | None (serial in launch) | ❌ Not needed |
| 🔵 Orbbec Astra S | RGBD camera | `astra_s` | `/dev/astra_s` (USB) | ✅ Required |
| 🍓 RPi Camera OV5647 | RGB camera | `g_mov:=true` | CSI port | ✅ dma_heap rule |
| 🧭 MPU6050 IMU | Accelerometer / IMU | `g_mov:=true` | `/dev/i2c-1` | ✅ i2c group |

---

## 📡 LD19 LiDAR

The LD19 is the only **mandatory** sensor — it is always launched by `orion_bringup` regardless of camera selection.

**Upstream driver:** [`Myzhar/ldrobot-lidar-ros2`](https://github.com/Myzhar/ldrobot-lidar-ros2) · ORION uses the `main` branch.

### 🔌 Hardware connection

Connect the LD19 serial device to a USB port on the RPi via its dedicated serial adapter cable. The motor and data lines are separate — make sure to use the LD19 cable included with the unit.

### 📋 Udev rule

The LD19 uses a CH340/CH341 USB-to-serial chip. A working rule example:

```bash
SUBSYSTEM=="tty", ATTRS{idVendor}=="10c4", ATTRS{idProduct}=="ea60", ATTRS{serial}=="0001", SYMLINK+="ttyLD19"
```

> ⚠️ The `serial` attribute differs between units. Read your actual device attributes before applying:
> ```bash
> udevadm info --name=/dev/ttyUSB0 --attribute-walk | grep -E "idVendor|idProduct|serial"
> ```
> Reference: [ldlidar.rules](https://github.com/Myzhar/ldrobot-lidar-ros2/blob/main/rules/ldlidar.rules)

The upstream repo also ships a helper script that installs the rule automatically:

```bash
cd ~/ros2_ws/src/ldrobot_lidar_ros2/scripts
./create_udev_rules.sh
```

### ♻️ Lifecycle node

The LD19 driver is built on the **Nav2 lifecycle node** architecture. Its state machine has four stages:

```
UNCONFIGURED  ──(configure)──▶  INACTIVE  ──(activate)──▶  ACTIVE
                                    │                           │
                               (deactivate)               (deactivate)
                                    ▼                           ▼
                               INACTIVE  ◀──────────────  INACTIVE
```

`orion_bringup` uses a `lifecycle_manager` node to drive the driver through `configure` and `activate` automatically on startup. You do not need to manage the lifecycle manually during normal operation.

### 🚀 Software activation

The LD19 driver is started automatically by `orion_bringup`. No extra argument is needed.

**Published topic:** `/scan` (`sensor_msgs/LaserScan`)

`orion_bringup` also launches the **`laser_filter` node** from `orion_utils_py`. This node removes scan points that fall within the robot body's blind zones (obstructed by the chassis structure) and republishes the clean scan to `/scan_filtered`. Nav2 and SLAM should consume `/scan_filtered`, not `/scan` raw.

### ✅ Verification & troubleshooting

```bash
ros2 topic hz /scan                          # Should output ~10 Hz
ros2 topic hz /scan_filtered                 # Filtered output from laser_filter
ros2 lifecycle get /ldrobot_lidar_ros2_node  # Should be 'active'
```

**`libldlidar.so: cannot open shared object file`** — the upstream package moved its SDK (`ldlidar_stl_sdk`) to a **git submodule** in 2025. The Docker image already contains the fix. For native setups or fresh clones, always use `--recurse-submodules`:

```bash
# Fresh clone
git clone --recurse-submodules https://github.com/Myzhar/ldrobot-lidar-ros2.git

# Already cloned without submodules
cd ~/ros2_ws/src/ldrobot_lidar_ros2
git submodule update --init --recursive
cd ~/ros2_ws && colcon build --packages-select ldrobot_lidar_ros2
```

**Device not found:**

```bash
sudo chmod 777 /dev/ttyLD19   # temporary fix to confirm the rule is the issue
```

---

## 🟢 MaixSense A010

Depth-only TOF camera connected via USB serial. Works standalone or combined with the G-Mov module.

**Driver:** [`DanielFLopez1620/depth_maixsense_a010`](https://github.com/DanielFLopez1620/depth_maixsense_a010) — fork of Sipeed's MaixSense_ROS, updated for ROS 2 Jazzy and with RPi4 ARM64 stability improvements.

### 🔌 Hardware connection

Connect via USB-C cable to any USB port on the RPi. The A010 exposes **two tty devices** when connected:

| Interface | Role |
|---|---|
| First device (`ttyUSB?`) | Camera data — this is the one to map |
| Second device (`ttyUSB?`) | Debugger — ignore |

> ⚠️ On RPi4, the A010 may require more current than a standard USB 2.0 port can supply reliably. If the node stops publishing after 30–60 seconds, use a **powered USB hub** between the RPi and the camera.

### 📋 Udev rule

Target only the first interface (`00`):

```bash
SUBSYSTEM=="tty", ATTRS{idVendor}=="<vendor>", ATTRS{idProduct}=="<product>", ATTRS{interface}=="...", SYMLINK+="ttyA010"
```

> For the exact attributes of your unit, run `udevadm info` on the data device. The A010 produces two entries — confirm you are mapping the data interface, not the debugger.

### 🚀 Software activation

```bash
ros2 launch orion_bringup bringup.launch.py camera:=a010
```

**Key published topics:**

| Topic | Type |
|---|---|
| `/camera/depth/image_raw` | `sensor_msgs/Image` |
| `/camera/depth/camera_info` | `sensor_msgs/CameraInfo` |

### ✅ Verification & troubleshooting

```bash
ros2 topic hz /camera/depth/image_raw   # Should output frames at the configured rate
ls -la /dev/ttyA010                     # Must exist before launching
```

**No `/dev/ttyA010`:** check that only the data interface is targeted in the udev rule (not the debugger interface).

---

## 🔴 OS30A

RGBD depth camera from YDLIDAR. Does not require a udev rule — the serial port path is configured directly inside the launch file.

**Driver:** [`Tesis-ORION/Depth_ydlidar_os30a`](https://github.com/Tesis-ORION/Depth_ydlidar_os30a) — fork of kartiksoni01/ydlidar_os30a, updated for ROS 2 Jazzy compatibility.

### 🔌 Hardware connection

Connect via USB to the RPi. The OS30A is recognized as a standard USB video device. No special wiring required beyond the USB cable included with the unit.

### 📋 Udev rule

❌ **Not required.** The serial device path is set in the OS30A launch file. Verify the device is visible:

```bash
ls /dev/video*
```

### 🚀 Software activation

```bash
ros2 launch orion_bringup bringup.launch.py camera:=os30a
```

> ⚠️ The OS30A driver depends on `libdc1394.so.22`. On Ubuntu 24.04 the library ships as `libdc1394.so.25`. The `orion_dev` Docker image handles this automatically via a compatibility symlink. For native builds:
> ```bash
> sudo ln -sf /usr/lib/x86_64-linux-gnu/libdc1394.so.25 \
>             /usr/lib/x86_64-linux-gnu/libdc1394.so.22
> ```

### ✅ Verification & troubleshooting

```bash
ros2 topic list | grep camera     # Should show depth and color topics
```

**`libdc1394.so.22: not found`:** create the symlink above.

---

## 🔵 Orbbec Astra S

RGBD camera. Requires udev rules and compiles separately due to high memory usage on RPi4.

**Driver:** [`Tesis-ORION/depth_orbbec_astra`](https://github.com/Tesis-ORION/depth_orbbec_astra) — fork of orbbec/OrbbecSDK_ROS2, updated for ROS 2 Jazzy.

### 🔌 Hardware connection

Connect via USB. The Astra S is a USB device — no serial adapter needed.

### 📋 Udev rule

✅ Required. Install it from the driver repository:

```bash
# Run on the host after cloning depth_orbbec_astra
bash ~/ws/src/depth_orbbec_astra/orbbec_camera/scripts/install_udev_rules.sh
sudo udevadm control --reload-rules && sudo udevadm trigger
```

Verify:

```bash
ls -la /dev/astra_s
```

### 📦 Dependencies

Install these apt packages before building the driver:

```bash
sudo apt install -y \
    libgflags-dev \
    nlohmann-json3-dev \
    libdw-dev \
    ros-jazzy-image-transport \
    ros-jazzy-image-transport-plugins \
    ros-jazzy-compressed-image-transport \
    ros-jazzy-image-publisher \
    ros-jazzy-camera-info-manager \
    ros-jazzy-diagnostic-updater \
    ros-jazzy-diagnostic-msgs \
    ros-jazzy-statistics-msgs \
    ros-jazzy-backward-ros
```

> 💡 Inside `orion_dev`, these are already installed by the Dockerfile.

### 🚀 Software activation

> ⚠️ The Astra S is **disabled by default** in `orion_bringup` because compilation exhausts memory on RPi4 with 4 GB or less. To enable it, uncomment the relevant sections in `orion_bringup/CMakeLists.txt`, `package.xml`, and `bringup.launch.py`.

```bash
ros2 launch orion_bringup bringup.launch.py camera:=astra_s
```

### ✅ Verification & troubleshooting

```bash
ros2 topic list | grep camera
```

**Compilation OOM on RPi4:** build with `--parallel-workers 1` and consider adding 2 GB of swap before building (see [Docker Guide](Docker-Guide#️-build-considerations-on-rpi)).

---

## 🤖 G-Mov Module

The G-Mov module is an optional pan/tilt camera mount that integrates three components: an **RPi Camera OV5647**, an **MPU6050 IMU**, and a **servo-driven pan/tilt mechanism**. All three are activated together with a single bringup argument:

```bash
ros2 launch orion_bringup bringup.launch.py camera:=a010 g_mov:=true rasp:=rpi4
```

> 💡 `g_mov:=true` requires `camera:=a010` — it adds the RPi Camera and IMU on top of the A010 depth feed.

> ✅ **No extra repository needed.** The G-Mov module is **natively integrated** into `orion_common`: the URDF/XACRO meshes and frames live in `orion_description`, and the `accelerometer_node` that reads the MPU6050 is part of `orion_utils_py`. The original [G-Mov_Project](https://github.com/DanielFLopez1620/G-Mov_Project) repository is kept as a hardware reference but is **not required** as a ROS 2 dependency.

---

### 📷 RPi Camera OV5647

The RPi Camera v1.3 uses the OV5647 sensor connected to the CSI port. Getting it to work on Ubuntu 24.04 with ROS 2 Jazzy requires a non-obvious setup because the standard `libcamera` package ships without RPi hardware support.

#### 🔌 Hardware connection

Connect to the **CSI port** on the RPi 4. Insert the ribbon cable with the **metal contacts facing the HDMI ports**. Press the clip firmly until it clicks.

> ⚠️ Maximum recommended ribbon length: **50 cm** for reliable CSI signaling. Longer cables may cause frame timeouts even if the sensor responds on I2C.

#### 📋 Host-level setup

The camera requires **host-level configuration** that cannot live inside Docker:

1. Edit `/boot/firmware/config.txt`:

```ini
camera_auto_detect=0
dtoverlay=ov5647
```

2. Add the `dma_heap` udev rule (already done by `setup_host.sh`):

```bash
SUBSYSTEM=="dma_heap", GROUP="video", MODE="0660"
```

3. Add user to `video` group (already done by `setup_host.sh`):

```bash
sudo usermod -aG video $USER
```

4. Build the **RPi libcamera fork** and the **`camera_ros` workspace** on the host. This is the most involved step — full instructions in [`docs/cam/README.md`](https://github.com/DanielFLopez1620/orion_common/tree/main/docs/cam) steps 4–10.

> Reboot after editing `config.txt`.

#### 🚀 Software activation

Activated automatically when `g_mov:=true`. Uses `camera_ros` node bridged to the host's `libcamera` RPi fork.

**Published topic:** `/camera/image_raw` (`sensor_msgs/Image`)

#### ✅ Verification

```bash
ros2 topic hz /camera/image_raw     # Should show frames publishing
ls /dev/video*                      # /dev/video0 must exist
v4l2-ctl --list-devices             # OV5647 should appear
```

**`i2c read error, reg: 300a = -5`:** sensor not detected over I2C — recheck the physical ribbon cable connection.

**No `/dev/video0`:** ensure `camera_auto_detect=0` and `dtoverlay=ov5647` are in `/boot/firmware/config.txt` (not `/boot/config.txt`) and reboot.

---

### 🧭 MPU6050 IMU

The MPU6050 is an I2C accelerometer/gyroscope attached to the G-Mov module. It provides orientation data for the camera mount.

#### 🔌 Hardware connection

Connect to the RPi via I2C:

| MPU6050 pin | RPi pin |
|---|---|
| VCC | 5V (pin 2 or 4) |
| GND | GND (pin 6) |
| SDA | GPIO 2 / SDA (pin 3) |
| SCL | GPIO 3 / SCL (pin 5) |

#### 📋 Host-level setup

I2C must be enabled in `/boot/firmware/config.txt` (already done by `setup_host.sh`):

```ini
dtparam=i2c_arm=on
```

Verify the bus exists:

```bash
ls -la /dev/i2c-1
i2cdetect -y 1     # MPU6050 should appear at address 0x68
```

#### 🚀 Software activation

Activated automatically when `g_mov:=true`. The `accelerometer_node` from `orion_utils_py` reads the sensor and publishes calibrated IMU data.

**Published topic:** `/imu` (`sensor_msgs/Imu`)

To force IMU re-calibration on the next launch:

```bash
ros2 launch orion_bringup bringup.launch.py camera:=a010 g_mov:=true calibrate_imu:=true
```

#### ✅ Verification

```bash
ros2 topic hz /imu               # Should output at the configured rate
i2cdetect -y 1                   # 0x68 must be present
```

**`/dev/i2c-1` not found:** I2C not enabled — check `config.txt` and reboot.

---

### 💪 Pan/Tilt Servo

The G-Mov module includes a servo-driven pan/tilt mechanism. The servo is controlled via hardware PWM on GPIO 12 and is managed through the `forward_command_controller` in `ros2_control`.

#### 🔌 Hardware connection

The servo signal wire connects to **GPIO 12** on the RPi. Power comes from the robot's 5V rail (not from the RPi GPIO pins — they cannot supply enough current for MG996R servos).

#### 📋 Host-level setup

Hardware PWM must be enabled in `/boot/firmware/config.txt` (already done by `setup_host.sh`):

```ini
dtoverlay=pwm,gpiopin=12,func=4
```

The `pwm-setup.service` (installed by `setup_host.sh`) exports the PWM channel before the container starts. Verify:

```bash
ls /sys/class/pwm/pwmchip0/pwm0   # Must exist after boot
```

#### 🚀 Software activation

Activated automatically when `servo:=true` (default) in the bringup. Commands are sent via:

```bash
# Publish a position command (in radians)
ros2 topic pub /forward_command_controller/commands \
    std_msgs/msg/Float64MultiArray "{data: [0.0, 0.0]}"
```

#### ✅ Verification

```bash
ros2 control list_controllers     # forward_command_controller should be 'active'
```

**Servo not moving:** confirm `pwm-setup.service` is active and `/sys/class/pwm/pwmchip0/pwm0` exists before starting the container.

---
