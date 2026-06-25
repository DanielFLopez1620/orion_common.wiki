# 🐳 Docker Guide

This page is a deep-dive into ORION's Docker setup: container architecture, development workflow inside `orion_dev`, robot image build considerations, and troubleshooting. For the quick-start steps, see [Software Setup](Software-Setup) and [Running ORION](Running-ORION).

---

## 📋 Index

- [🏗️ Container Architecture](#️-container-architecture)
- [📁 Directory Structure](#-directory-structure)
- [🖥️ orion\_dev – Development Container](#️-orion_dev--development-container)
  - [🔧 Host prerequisites](#-host-prerequisites)
  - [🏗️ Building orion\_dev](#️-building-orion_dev)
  - [🚀 Opening in VS Code](#-opening-in-vs-code)
  - [📦 What post\_create.sh does](#-what-post_createsh-does)
  - [🔨 Building the ROS 2 workspace](#-building-the-ros-2-workspace)
  - [🎮 GPU support (NVIDIA)](#-gpu-support-nvidia)
- [🍓 orion\_robot – Robot Deployment Image](#-orion_robot--robot-deployment-image)
  - [📦 Packages included](#-packages-included)
  - [🏗️ Build considerations on RPi](#️-build-considerations-on-rpi)
  - [🔁 entrypoint.sh](#-entrypointsh)
- [🔄 Rebuilding After Changes](#-rebuilding-after-changes)
- [📝 Dependency Notes](#-dependency-notes)
- [⚠️ Troubleshooting](#️-troubleshooting)

---

## 🏗️ Container Architecture

ORION uses a three-image hierarchy to avoid duplicating large dependencies across environments:

```plaintext
osrf/ros:jazzy-ros-base
        │
        ▼
  orion_base          ← shared foundation: ros2_control, micro-ROS agent,
     /      \            CycloneDDS, camera stack, peripheral libs, build tools
    ▼         ▼
orion_dev   orion_robot
(PC)        (Raspberry Pi — built natively on the RPi)
```

| 🐳 Image | 🎯 Purpose | 🏠 Built on |
|---|---|---|
| `orion_base` | Shared foundation — ROS 2 tools, ros2_control, micro-ROS agent, sensor driver deps | Developer PC |
| `orion_dev` | Full development environment — Gazebo, RViz2, Nav2, SLAM, ORBBEC deps, OpenCV. Managed as a VS Code DevContainer | Developer PC |
| `orion_robot` | Minimal runtime for robot hardware — no GUI, no simulation. Workspace compiled inside the image at build time | Raspberry Pi |

> ⚠️ **Always build `orion_base` first** — both `orion_dev` and `orion_robot` inherit from it. If `orion_base` is missing or outdated, the child builds will fail or produce unexpected results.

---

## 📁 Directory Structure

```plaintext
orion_docker/
├── base/
│   ├── Dockerfile          ← shared base image
│   └── .dockerignore
├── dev/
│   ├── Dockerfile          ← development image (inherits orion_base)
│   ├── devcontainer.json   ← VS Code DevContainer configuration
│   ├── repos.yaml          ← external repos cloned by post_create.sh
│   └── post_create.sh      ← workspace setup script (runs on first container start)
└── robot/
    ├── Dockerfile          ← robot deployment image (inherits orion_base)
    ├── repos.yaml          ← packages compiled into the image at build time
    ├── entrypoint.sh       ← sources ROS + micro-ROS + workspace, then exec CMD
    └── setup_host.sh       ← one-time RPi host setup (udev, groups, systemd)
```

---

## 🖥️ orion_dev – Development Container

### 🔧 Host prerequisites

Before building `orion_dev`, ensure you have:

- 🐳 Docker Engine installed
- 💻 VS Code with the **Dev Containers** and **Docker** extensions
- 🖼️ X11 forwarding enabled (required for RViz2 and Gazebo):

```bash
xhost +local:docker
# Persist across logins:
echo "xhost +local:docker" >> ~/.profile
```

---

### 🏗️ Building orion_dev

From the root of the `orion_common` repository:

```bash
# Step 1 — Build the shared base (required first, ~15 min)
docker build -t orion_base:latest orion_docker/base/

# Step 2 — Build the dev image (~10 min)
docker build -t orion_dev:latest orion_docker/dev/
```

---

### 🚀 Opening in VS Code

The repository includes a `.devcontainer/` configuration at its root (symlink to `orion_docker/dev/`).

1. Open the **`orion_common` root directory** in VS Code — not a subdirectory.
2. VS Code will detect the devcontainer and show a prompt. Select **Reopen in Container**, or use:

```
Ctrl + Shift + P → Dev Containers: Reopen in Container
```

3. The container starts and `post_create.sh` runs automatically on first launch.

> ⚠️ Always open the `orion_common` root — opening a subdirectory will not detect the `.devcontainer/` configuration.

---

### 📦 What post_create.sh does

`post_create.sh` runs **once** when the DevContainer starts for the first time. It prepares the full development workspace:

| Step | Action |
|---|---|
| 📁 Fix ownership | Creates and chowns `build/`, `install/`, `log/` inside the container workspace |
| 📥 Clone repos | Runs `vcs import` using `dev/repos.yaml` — clones `orion_gz`, `orion_tools`, sensor drivers, and other external packages into `~/ws/src/` |
| 📦 Install deps | Runs `rosdep update` and `rosdep install` for all cloned packages |

After `post_create.sh` finishes, the workspace source tree is ready to build — no manual cloning needed.

> 💡 If you need to re-run `post_create.sh` (e.g., after the `repos.yaml` changes), run it manually inside the container:
>
> ```bash
> bash ~/ws/src/orion_common/orion_docker/dev/post_create.sh
> ```

---

### 🔨 Building the ROS 2 workspace

Once inside the container and `post_create.sh` has finished:

```bash
cd ~/ws
colcon build --symlink-install --cmake-args -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
source install/setup.bash
```

> 💡 `-DCMAKE_EXPORT_COMPILE_COMMANDS=ON` generates `compile_commands.json`, which enables full C++ IntelliSense in VS Code.

To **skip specific packages** (e.g., if you don't have a particular camera):

```bash
colcon build --symlink-install --packages-ignore depth_ydlidar_os30a orbbec_camera
```

To build only ORION core packages (faster iteration):

```bash
colcon build --symlink-install --packages-select orion orion_description orion_control orion_bringup orion_base orion_utils_py orion_utils_cpp
```

---

### 🎮 GPU support (NVIDIA)

`--gpus all` is **disabled by default** in `devcontainer.json`. To enable it:

1. Install the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html) on the host.
2. Uncomment the `--gpus all` flag in `orion_docker/dev/devcontainer.json`.

> ⚠️ If you see `failed to discover GPU vendor from CDI`, you have enabled the GPU flag without the toolkit. Remove or comment out `"--gpus", "all"` in `devcontainer.json`.

---

## 🍓 orion_robot – Robot Deployment Image

Unlike `orion_dev`, the robot image **compiles the full ROS 2 workspace at build time** — the result is a self-contained image with no bind mounts at runtime.

> 🏠 Build this image **directly on the Raspberry Pi** — it targets `linux/arm64`.

### 📦 Packages included

| 📦 Package | 🌿 Branch |
|---|---|
| `orion_common` (description, control, bringup, utils) | `main` |
| `depth_maixsense_a010` | `main` |
| `depth_ydlidar_os30a` | `main` |
| `ldrobot_lidar_ros2` (LD19 driver) | `main` |

> ❌ `depth_orbbec_astra` is **intentionally excluded** — its compilation exhausts memory on RPi4. To use the Astra S on the robot, use the native ROS 2 path instead.

---

### 🏗️ Build considerations on RPi

Building on the RPi is slow and memory-intensive. Follow these guidelines:

**Standard build:**

```bash
# Build base first (if not already done)
docker build -t orion_base:latest orion_docker/base/

# Build robot image (~30–60 min on RPi4)
docker build -t orion_robot:latest orion_docker/robot/
```

The Dockerfile defaults to `--parallel-workers 1` and `MAKEFLAGS="-j1"` (one package at a time, one compiler thread per package). This is the safe default for RPi4 with 2–4 GB RAM.

**🚀 Speed up on RPi4 with 4 GB RAM:**

Raise `--parallel-workers` to `2` in `orion_docker/robot/Dockerfile`. Monitor memory with:

```bash
watch -n5 free -h
```

**🆘 Build killed by the OOM killer?** Add swap before retrying:

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

**Validate udev rules before building** (confirms peripherals are correctly set up):

```bash
ls -la /dev/ttyESP32_1 /dev/ttyESP32_2 /dev/ttyLD19 /dev/ttyA010
ls -la /dev/i2c-1
```

---

### 🔁 entrypoint.sh

When the container starts, `entrypoint.sh` runs before the launch command. It sources the full environment in order:

1. `/opt/ros/jazzy/setup.bash` — base ROS 2
2. `/opt/microros_ws/install/setup.bash` — micro-ROS agent
3. `/home/orion_user/ws/install/setup.bash` — ORION workspace
4. `/home/orion_user/picam_ws/install/local_setup.bash` — `camera_ros` overlay (only if the mount exists; used when `g_mov:=true`)

This is important for troubleshooting: if a node is not found at runtime, the issue is likely in one of these four sources, not in the launch file itself.

> ⚠️ **`-v /dev:/dev` is always required** in every `docker run` call — without it the container cannot access any peripheral (ESP32s, LIDAR, cameras), even when `g_mov:=false`. The systemd service installed by `setup_host.sh` already includes it.

> 💡 For **interactive shells** inside the container, the environment is sourced from `.bashrc`. If you open a `docker exec` shell and micro-ROS tools are missing, source manually:
>
> ```bash
> source /opt/microros_ws/install/setup.bash
> ```

---

## 🔄 Rebuilding After Changes

| Change made | What to rebuild |
|---|---|
| Modified a ROS 2 package (`orion_bringup`, `orion_description`, etc.) | `orion_robot` only (re-runs `colcon build` inside) |
| Added/removed a system dependency in a Dockerfile | `orion_base` → then `orion_dev` and/or `orion_robot` |
| Changed `dev/repos.yaml` | Re-run `post_create.sh` inside `orion_dev` |
| Changed `robot/repos.yaml` | Rebuild `orion_robot` |
| Updated `orion_base` | Rebuild both `orion_dev` and `orion_robot` |

---

## 📝 Dependency Notes

### 📐 depth_ydlidar_os30a – libdc1394 compatibility

The OS30A package ships a prebuilt library linked against `libdc1394.so.22` (Ubuntu 20/22.04 soname). Ubuntu 24.04 ships `libdc1394.so.25` — same API, renamed soname. The `orion_dev` Dockerfile creates a compatibility symlink automatically:

```plaintext
/usr/lib/x86_64-linux-gnu/libdc1394.so.22 → libdc1394.so.25
```

No manual action needed inside the container. If building **outside** `orion_dev`:

```bash
sudo ln -s /usr/lib/x86_64-linux-gnu/libdc1394.so.25 \
           /usr/lib/x86_64-linux-gnu/libdc1394.so.22
```

### 🔵 depth_orbbec_astra – udev rules on the host

The Orbbec camera requires udev rules on the **host machine**, not inside the container. Run this **after** `post_create.sh` has cloned the repos:

```bash
# On the host (not inside the container)
bash ~/ws/src/depth_orbbec_astra/orbbec_camera/scripts/install_udev_rules.sh
sudo udevadm control --reload-rules && sudo udevadm trigger
```

---

## ⚠️ Troubleshooting

### 🖼️ `Authorization required` when launching RViz2 or Gazebo

X11 forwarding is not enabled. Run on the host:

```bash
xhost +local:docker
```

### 👤 `fatal: detected dubious ownership` in git

The container changed file ownership on the bind-mounted directory. Fix on the host:

```bash
sudo chown -R $USER:$USER /path/to/orion_common
```

### 🎮 `failed to discover GPU vendor from CDI`

The `--gpus all` flag in `devcontainer.json` requires NVIDIA Container Toolkit with CDI configured. Comment out `"--gpus", "all"` in `orion_docker/dev/devcontainer.json` to run without GPU passthrough.

### 📐 `libdc1394.so.22: not found` when building depth_ydlidar_os30a

The ABI symlink is missing — normally baked into `orion_dev`. If building outside the devcontainer:

```bash
sudo ln -s /usr/lib/x86_64-linux-gnu/libdc1394.so.25 \
           /usr/lib/x86_64-linux-gnu/libdc1394.so.22
```

### ⚡ micro-ROS agent not found at runtime

The agent is installed at `/opt/microros_ws/install/`. For interactive shells, source it manually:

```bash
source /opt/microros_ws/install/setup.bash
```

For the robot container, verify `entrypoint.sh` includes the micro-ROS source:

```bash
grep microros orion_docker/robot/entrypoint.sh
# Expected output: source /opt/microros_ws/install/setup.bash
```

### 🤖 Robot-specific issues

For problems related to ESP32 firmware, controllers, or sensors — see the relevant package README or the [Running ORION](Running-ORION) troubleshooting section.

---
