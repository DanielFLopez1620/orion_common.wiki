# 💻 Software Setup

This page covers two independent scenarios: **developing or simulating on a PC**, and **running ORION on a Raspberry Pi** (real robot). Both share the same base requirements but diverge in the deployment path.

> 🤔 **Which route should I use?**
> - 🐳 Use **Docker** for immediate use — it replicates the exact tested environment in a few commands and avoids dependency conflicts.
> - 🔧 Use **native ROS 2** if you plan to develop, modify packages, or need a full IDE-integrated workflow.

---

## 📋 Index

- [Prerequisites](#prerequisites)
- [Route A – PC / Development](#route-a--pc--development)
  - [A1: Docker (Immediate Use)](#a1-docker-immediate-use)
  - [A2: Native ROS 2 (Development / Modification)](#a2-native-ros-2-development--modification)
  - [Verification – Route A](#verification--route-a)
- [Route B – Real Robot (Raspberry Pi)](#route-b--real-robot-raspberry-pi)
  - [B1: Docker (Immediate Use)](#b1-docker-immediate-use)
  - [B2: Native ROS 2 (Development / Modification)](#b2-native-ros-2-development--modification)
  - [ESP32 Setup](#esp32-setup)
  - [Udev Rules](#udev-rules)
  - [First Bringup](#first-bringup)
  - [Autostart (Optional)](#autostart-optional)
- [Camera Selection](#camera-selection)
- [Final Checklist](#final-checklist)

---

## 📦 Prerequisites

### 🖥️ Common requirements

| Requirement | Version | Notes |
|---|---|---|
| Ubuntu | 24.04 LTS | Required on both PC and RPi |
| ROS 2 | Jazzy | [Official installation guide](https://docs.ros.org/en/jazzy/Installation.html) |
| Git | Any | `sudo apt install git` |

### 🐳 Additional requirements for Docker route

| Requirement | Notes |
|---|---|
| Docker Engine | [Install guide](https://docs.docker.com/engine/install/ubuntu/) |
| VS Code + Dev Containers extension | For `orion_dev` on PC only |

### 🍓 Additional requirements for Route B (RPi)

| Requirement | Notes |
|---|---|
| Raspberry Pi 4 or 5 | With Ubuntu 24.04 installed on a Micro SD 64 GB |
| SSH access or monitor | For initial configuration |
| All USB devices connected | Both ESP32s, LD19 LiDAR, and selected camera |

---

## 🖥️ Route A – PC / Development

### A1: 🐳 Docker (Immediate Use)

The `orion_dev` container bundles ROS 2 Jazzy, Gazebo, RViz2, Nav2, SLAM, and all sensor drivers. It is managed as a VS Code DevContainer.

**Step 1 — 📥 Clone the repository:**

```bash
git clone https://github.com/DanielFLopez1620/orion_common.git
cd orion_common
```

**Step 2 — 🏗️ Build the base image** (required before any other container):

```bash
docker build -t orion_base:latest orion_docker/base/
```

> ⏱️ This step takes ~15 minutes on the first build — the micro-ROS agent is compiled from source.

**Step 3 — 🖼️ Enable X11 forwarding** (required for RViz2 and Gazebo):

```bash
xhost +local:docker
# To apply this automatically on every login:
echo "xhost +local:docker" >> ~/.profile
```

**Step 4 — 🚀 Open the DevContainer in VS Code:**

Open the `orion_common` folder in VS Code and select **Reopen in Container** when prompted. The `post_create.sh` script will clone additional dependencies automatically on first start.

For full Docker details, see the [Docker Guide](Docker-Guide) wiki page or [`orion_docker/README.md`](https://github.com/DanielFLopez1620/orion_common/tree/main/orion_docker).

---

### A2: 🔧 Native ROS 2 (Development / Modification)

**Step 0 — 🔧 Install `colcon` (if not already present):**

```bash
sudo apt update
sudo apt install python3-colcon-common-extensions -y
```

**Step 1 — 📁 Create your workspace:**

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws
colcon build
```

**Step 2 — 📥 Clone `orion_common`, camera drivers, and the LD19 LIDAR driver:**

```bash
cd ~/ros2_ws/src
git clone https://github.com/DanielFLopez1620/orion_common.git

# Optional — clone only the driver for the camera you own:
git clone https://github.com/DanielFLopez1620/depth_maixsense_a010.git   # MaixSense A010
git clone https://github.com/Tesis-ORION/Depth_ydlidar_os30a.git         # OS30A
git clone https://github.com/Tesis-ORION/depth_orbbec_astra.git          # Orbbec Astra S

# LD19 LIDAR driver — always use main branch (no per-distro branches exist).
# The SDK is a git submodule: --recurse-submodules is mandatory.
git clone --branch main --recurse-submodules \
    https://github.com/Myzhar/ldrobot-lidar-ros2.git
```

**Step 3 — 📦 Install dependencies:**

```bash
sudo apt update
sudo apt install python3-rosdep -y
cd ~/ros2_ws
sudo rosdep init    # skip if already initialized
rosdep update
rosdep install --from-paths src --ignore-src -r -y
```

**Step 4 — 🔨 Build:**

```bash
cd ~/ros2_ws
colcon build --symlink-install --packages-select orion orion_description orion_control
source install/setup.bash
```

> 🏙️ For simulation, you will also need [`orion_gz`](https://github.com/DanielFLopez1620/orion_gz).

---

### ✅ Verification – Route A

Your setup is ready if:

- [ ] `ros2 launch orion_description model_vis.launch.py` opens RViz2 with the robot model loaded.
- [ ] No missing package errors during `colcon build` (native) or DevContainer startup (Docker).

---

## 🍓 Route B – Real Robot (Raspberry Pi)

### B1: 🐳 Docker (Immediate Use)

The `orion_robot` container is a minimal runtime image — no GUI, no simulation — designed to run directly on the RPi hardware.

> ⚠️ **`-v /dev:/dev` is always required** when running the container — without it the container cannot access any peripheral (ESP32s, LIDAR, cameras), even when `g_mov:=false`. The systemd service installed by `setup_host.sh` includes it automatically. Always include it in manual `docker run` calls too.

> 📷 **Pi Camera / G-Mov prerequisite:** if you plan to use `g_mov:=true`, you must build `camera_ros` on the host **before** building the robot image. This requires:
> - ROS 2 Jazzy installed on the host (not just inside Docker)
> - `colcon`: `sudo apt install python3-colcon-common-extensions -y`
> - The RPi libcamera fork built and installed to `/usr/local`
>
> See `docs/cam/README.md` for the full step-by-step guide.

**Step 1 — 📥 Clone the repository on the RPi:**

```bash
git clone https://github.com/DanielFLopez1620/orion_common.git
cd orion_common
```

**Step 2 — 🏗️ Build `orion_base` first, then `orion_robot`:**

```bash
docker build -t orion_base:latest orion_docker/base/
docker build -t orion_robot:latest orion_docker/robot/
```

> ⏱️ Building natively on the RPi takes significantly longer than on a PC. Use `--parallel-workers 1` to limit parallel compilation and avoid OOM kills on RPi4 with 4 GB or less. For more tips see the [Docker Guide](Docker-Guide#️-build-considerations-on-rpi).

For full Docker details, see the [Docker Guide](Docker-Guide) wiki page or [`orion_docker/README.md`](https://github.com/DanielFLopez1620/orion_common/tree/main/orion_docker).

---

### B2: 🔧 Native ROS 2 (Development / Modification)

Follow the same steps as [Route A – Native](#a2-native-ros-2-development--modification) on the Raspberry Pi.

> 💡 On the RPi, only `orion_description`, `orion_control`, `orion_bringup`, and `orion_base` are needed. Simulation packages (`orion_gz`) are not required.

#### 📦 Additional RPi packages

A minimal ROS 2 Jazzy install (`ros-jazzy-ros-base`) is missing several packages that ORION requires. Install them explicitly:

```bash
sudo apt install -y \
    ros-jazzy-ros2-control \
    ros-jazzy-ros2-controllers \
    ros-jazzy-controller-manager \
    ros-jazzy-joint-state-broadcaster \
    ros-jazzy-diff-drive-controller \
    ros-jazzy-forward-command-controller \
    python3-colcon-common-extensions
```

#### 🤖 micro-ROS agent

The agent bridges the ESP32 µ-ROS nodes to ROS 2. Install via snap:

```bash
sudo snap install micro-ros-agent
```

If the snap is unavailable, build from source:

```bash
mkdir -p ~/microros_ws/src && cd ~/microros_ws
git clone -b jazzy https://github.com/micro-ROS/micro_ros_setup.git src/micro_ros_setup
source /opt/ros/jazzy/setup.bash
colcon build --packages-select micro_ros_setup
source install/setup.bash
ros2 run micro_ros_setup create_agent_ws.sh
ros2 run micro_ros_setup build_agent.sh
```

#### ⚙️ Hardware PWM (arm servos)

The MG996R servo on GPIO12 requires hardware PWM. Add the overlay to the boot config and export the channel:

```bash
# Add once to /boot/firmware/config.txt, then reboot
echo "dtoverlay=pwm,gpiopin=12,func=4" | sudo tee -a /boot/firmware/config.txt
sudo reboot
```

After reboot, export the PWM channel so the servo node can access it without root:

```bash
echo 0 | sudo tee /sys/class/pwm/pwmchip0/export
sudo chmod -R a+rw /sys/class/pwm/pwmchip0/
```

> ⚠️ The `chmod` must be re-applied after every reboot. Install `pwm-setup.service` from the repo to make it persistent — it runs once at boot before the bringup service:
>
> ```bash
> sudo cp ~/ros2_ws/src/orion_common/orion_bringup/pwm-setup.service /etc/systemd/system/
> sudo systemctl daemon-reload
> sudo systemctl enable --now pwm-setup.service
> ```
>
> For Docker, `setup_host.sh` generates and installs this service automatically.

---

### ⚡ ESP32 Setup

ORION uses two ESP32 boards running µ-ROS firmware:

| Board | Port | Location | Role |
|---|---|---|---|
| ESP32 #1 | `/dev/ttyESP32_1` | First floor | DC motor control, odometry, arm servos |
| ESP32 #2 | `/dev/ttyESP32_2` | Fourth floor | ILI9225 screen, touch sensors |

Both boards must be flashed with PlatformIO before the first bringup. You can use either:

- **VS Code + PlatformIO extension** — recommended for first-time users.
- **PlatformIO CLI** — for RPi server installations or headless environments.

For detailed flashing instructions for each board, see [`orion_base/README.md`](https://github.com/DanielFLopez1620/orion_common/tree/main/orion_base).

---

### 🔌 Udev Rules

USB device ports can change between reboots. Udev rules assign consistent symlinks (e.g., `/dev/ttyLD19`, `/dev/ttyESP32_1`) regardless of which physical port is used.

> ⚠️ This step is **required** — the bringup launch files and µ-ROS agents reference these symlinks by name.

For the step-by-step setup guide and an example rules file, see the **Udev rules** section in [`orion_bringup/README.md`](https://github.com/DanielFLopez1620/orion_common/tree/main/orion_bringup).

---

### 🚀 First Bringup

Once the ESP32s are flashed and udev rules are loaded:

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch orion_bringup bringup.launch.py camera:=<your_camera>
```

Replace `<your_camera>` with `a010`, `os30a`, or `astra_s` depending on your camera. See [Camera Selection](#camera-selection) below.

Key launch arguments:

| Argument | Options | Default | Description |
|---|---|---|---|
| `camera` | `a010`, `os30a`, `astra_s` | — | 📷 Camera module in use |
| `g_mov` | `true` / `false` | `false` | 🤖 Enable G-Mov module + RPi Camera + IMU |
| `rasp` | `rpi4`, `rpi5` | — | 🍓 RPi model (affects URDF mesh variant) |
| `servo` | `true` / `false` | `true` | 💪 Enable arm servos |
| `calibrate_imu` | `true` / `false` | `false` | 🧭 Force IMU re-calibration (G-Mov only) |
| `ctl_type` | `micro_ros`, *(others)* | `micro_ros` | ⚙️ Hardware interface type — additional options not yet enabled |

For the full argument reference, see [`orion_bringup/README.md`](https://github.com/DanielFLopez1620/orion_common/tree/main/orion_bringup).

---

### 🔄 Autostart (Optional)

To launch the robot automatically when the RPi boots, ORION uses a `systemd` service. For the full setup walkthrough see the [Running ORION](Running-ORION#-starting-the-robot) wiki page, or the **Setup of bringup on Startup** section of [`orion_bringup/README.md`](https://github.com/DanielFLopez1620/orion_common/tree/main/orion_bringup).

---

## 📷 Camera Selection

Choose your camera before configuring udev rules and running the bringup — your choice affects which drivers to clone, which rules to set up, and which launch argument to use.

| Camera | `camera` arg | Driver repo | Notes |
|---|---|---|---|
| MaixSense A010 | `a010` | [`depth_maixsense_a010`](https://github.com/DanielFLopez1620/depth_maixsense_a010) | Depth only; optionally paired with G-Mov module + RPi Camera |
| OS30A | `os30a` | [`depth_ydlidar_os30a`](https://github.com/Tesis-ORION/Depth_ydlidar_os30a) | RGBD; no udev rule needed (serial configured in launch) |
| Orbbec Astra S | `astra_s` | [`depth_orbbec_astra`](https://github.com/Tesis-ORION/depth_orbbec_astra) | RGBD; requires udev rule |

> 🤖 If you use the **G-Mov module** alongside the A010, set `g_mov:=true` in the bringup launch. This also enables the RPi Camera (`camera_ros`) and the MPU6050 IMU. Host-level setup is required — see [`docs/cam/README.md`](https://github.com/DanielFLopez1620/orion_common/tree/main/docs/cam).

---

## ✅ Final Checklist

### 🖥️ Route A — PC

- [ ] `orion_base` Docker image built without errors **or** `colcon build` completes successfully
- [ ] `ros2 launch orion_description model_vis.launch.py` opens RViz2 with the robot model

### 🍓 Route B — Real Robot

- [ ] Ubuntu 24.04 running on the Raspberry Pi
- [ ] Both ESP32s flashed with µ-ROS firmware via PlatformIO ⚡
- [ ] Udev rules configured and loaded (`sudo udevadm control --reload-rules && sudo udevadm trigger`) 🔌
- [ ] `/dev/ttyESP32_1`, `/dev/ttyESP32_2`, and `/dev/ttyLD19` appear after connecting devices
- [ ] Selected camera driver installed and udev rule set (if applicable) 📷
- [ ] `ros2 launch orion_bringup bringup.launch.py camera:=<your_camera>` launches without errors 🚀
- [ ] Robot responds to velocity commands on `/cmd_vel` 🤖

---
