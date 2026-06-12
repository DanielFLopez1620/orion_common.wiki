# 🛠️ Troubleshooting

This page is the central reference for diagnosing problems across the full ORION stack. Issues are grouped by subsystem in priority order. For sensor-specific problems, see [Sensors & Modules](Sensors-and-Modules); for a deeper Docker reference, see [Docker Guide](Docker-Guide).

Also, you can explore each package README, to explore configs and specific troubleshooting items.

---

## 📋 Index

- [🐳 Docker & Container Issues](#-docker--container-issues)
- [🌐 Network & DDS Issues](#-network--dds-issues)
- [⚡ µ-ROS & ESP32 Issues](#-µ-ros--esp32-issues)
- [🎛️ ros2_control & Controllers](#️-ros2_control--controllers)
- [📡 Sensor Issues](#-sensor-issues)

---

## 🐳 Docker & Container Issues

### 🆘 Build killed by the OOM killer on RPi4

`colcon build` or `docker build` is killed mid-way with no error message, or the RPi reboots unexpectedly.

**Cause:** the RPi ran out of physical RAM during compilation.

**Fix:** add swap before building and reduce parallelism:

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

Then build with a single worker:

```bash
docker build --build-arg PARALLEL_WORKERS=1 -t orion_robot:latest orion_docker/robot/
# or for native colcon:
colcon build --parallel-workers 1
```

Monitor memory while building:

```bash
watch -n5 free -h
```

---

### 🖼️ RViz2 / Gazebo fails with `Authorization required` or `cannot connect to X server`

X11 forwarding is not enabled on the host.

```bash
xhost +local:docker
# Persist across logins:
echo "xhost +local:docker" >> ~/.profile
```

---

### 👤 `fatal: detected dubious ownership` in git inside the container

The container changed file ownership on the bind-mounted workspace.

**Fix on the host:**

```bash
sudo chown -R $USER:$USER /path/to/orion_common
```

---

### 🎮 `failed to discover GPU vendor from CDI`

The `--gpus all` flag in `devcontainer.json` requires the NVIDIA Container Toolkit with CDI enabled. If you don't have an NVIDIA GPU or the toolkit is not configured, comment out the flag:

```jsonc
// orion_docker/dev/devcontainer.json
// "--gpus", "all",   ← comment or remove this line
```

---

### 📦 `libdc1394.so.22: not found` when building depth_ydlidar_os30a

The OS30A driver is linked against `libdc1394.so.22`, but Ubuntu 24.04 ships `libdc1394.so.25`. Inside `orion_dev` this symlink is already present. For native builds:

```bash
sudo ln -s /usr/lib/x86_64-linux-gnu/libdc1394.so.25 \
           /usr/lib/x86_64-linux-gnu/libdc1394.so.22
```

---

### 🔧 `orion_robot.service` fails to start or exits immediately

Check the service logs first:

```bash
journalctl -u orion_robot.service -n 50
```

Common causes:

| Symptom in logs | Cause | Fix |
|---|---|---|
| `Cannot open /dev/ttyESP32_1` | Device not connected before container start | Plug all devices, then `sudo systemctl restart orion_robot.service` |
| `docker: image not found` | `orion_robot` image not built | Build the image on the RPi: `docker build -t orion_robot:latest orion_docker/robot/` |
| `Error response from daemon: path /dev/...` | udev symlink missing | Check udev rules and re-trigger: `sudo udevadm control --reload-rules && sudo udevadm trigger` |

> ⚠️ `/dev` is mounted into the container at start time. Any device plugged in **after** the container starts will not be visible inside it — always connect peripherals before starting the service.

---

### 🔍 A package is missing or not found at runtime inside the container

`entrypoint.sh` sources three workspaces in order:

```
1. /opt/ros/jazzy/setup.bash          ← base ROS 2
2. /opt/microros_ws/install/setup.bash ← micro-ROS agent
3. /home/orion_user/ws/install/setup.bash ← ORION workspace
```

If a node or tool is missing, verify the relevant workspace is sourced. For an interactive `docker exec` shell:

```bash
source /opt/ros/jazzy/setup.bash
source /opt/microros_ws/install/setup.bash
source /home/orion_user/ws/install/setup.bash
```

---

## 🌐 Network & DDS Issues

### 🚫 PC does not see any robot topics (`ros2 topic list` returns nothing)

The most common cause is a **domain ID mismatch**.

**µ-ROS is hardcoded to `ROS_DOMAIN_ID=0`**. All nodes — on the RPi, inside the container, and on the developer PC — must use the same domain:

```bash
# On the developer PC, before any ros2 command:
export ROS_DOMAIN_ID=0
# Persist:
echo "export ROS_DOMAIN_ID=0" >> ~/.bashrc && source ~/.bashrc
```

If the domain is already correct, verify both machines are on the **same network** and that no firewall is blocking UDP multicast (DDS uses ports 7400–7500 by default).

---

### 🌀 CycloneDDS shows type-hash warnings from µ-ROS nodes

```
[WARN] [...] Type hash mismatch for type ...
```

**This is harmless.** micro-ROS generates type hashes that may not match the desktop ROS 2 type registry exactly. Topics still publish and subscribe correctly. The warnings appear only when using CycloneDDS; FastDDS (the default) does not produce them.

To suppress them, switch back to FastDDS:

```bash
unset RMW_IMPLEMENTATION   # FastDDS is the default
```

---

### 📡 RViz2 sees some topics but not others

- Confirm `ROS_DOMAIN_ID=0` on the PC.
- Run `ros2 topic list` and `ros2 topic hz <topic>` to confirm the topic is being published before adding it to RViz2.
- For the robot model, `robot_state_publisher` must be running — check with `ros2 node list | grep robot_state`.
- For the laser scan, the LD19 lifecycle node must be **active** — check with `ros2 lifecycle get /ldrobot_lidar_ros2_node`.

---

### 🔁 Topics visible but data is delayed or drops out

- Check the network link quality: `ping <robot-ip>` — anything above 10 ms average is suspicious for real-time data.
- Try switching to CycloneDDS, which sometimes handles lossy WiFi better than FastDDS:

```bash
sudo apt install ros-jazzy-rmw-cyclonedds-cpp
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
```

- For critical testing, use a wired Ethernet connection.

---

## ⚡ µ-ROS & ESP32 Issues

### 🔴 `[micro_ros_agent] Client connected` never appears in bringup logs

The µ-ROS agent started but no ESP32 board connected.

**Checklist:**

1. Verify the serial device exists: `ls -la /dev/ttyESP32_1 /dev/ttyESP32_2`
2. If either symlink is missing, the udev rule is not matching your device — check with:
   ```bash
   udevadm info --name=/dev/ttyUSB0 --attribute-walk | grep -E "idVendor|idProduct|serial|ID_PATH"
   ```
3. Check the USB cable — the ESP32 requires a data cable, not a charge-only cable.
4. Confirm the ESP32 is powered and running: the onboard LED should be solid or blinking at startup.
5. If the symlink exists but the agent still does not connect, confirm the ESP32 firmware was compiled with the correct `ROS_DOMAIN_ID` (must be `0`) and baud rate matching the agent launch arguments.

---

### ⚠️ Motors stop unexpectedly after launch

**Cause:** the watchdog timeout. ESP32 #1 stops the motors automatically if no `diff_ctl_motor_cmd` is received within **1000 ms**.

This triggers when:
- `mobile_base_controller` is not active (see [ros2_control section](#️-ros2_control--controllers))
- The hardware interface lost connection to the µ-ROS topics
- The PC teleop node was stopped or crashed

**Fix:** restart the bringup, confirm all controllers are `active`, then resume teleop.

---

### 📉 Encoder values stuck at zero or `/odom` not updating

1. Confirm ESP32 #1 is connected: `ros2 topic hz diff_ctl_left_enc` — should be publishing at ~50 Hz.
2. If the topic is not present, the µ-ROS agent is not connected (see above).
3. If the topic is present but odometry is not updating, the hardware interface may not be reading from it — check `ros2 control list_controllers` for the `joint_state_broadcaster` state.

---

### 💬 Touch sensors not publishing / emotions not displaying

Touch sensors and the ILI9225 screen are handled by **ESP32 #2** on `/dev/ttyESP32_2`. Verify that agent instance is connected:

```bash
ros2 topic hz interaction/touch_ur   # Should publish on touch
ros2 topic echo /emotion/int         # Should reflect published emotions
```

If the topics are absent, repeat the µ-ROS connection checklist for `/dev/ttyESP32_2`.

---

## 🎛️ ros2_control & Controllers

### ❌ Controllers show `inactive` or `error` after bringup

```bash
ros2 control list_controllers
```

Expected output: `mobile_base_controller`, `joint_state_broadcaster`, and (if G-Mov) `forward_command_controller` all showing `active`.

**If a controller is in `error`:**

1. Check the bringup terminal for `[ros2_control_node]` error lines.
2. The most common cause is the **hardware interface failing to initialize** because the µ-ROS agent was not ready when the controller manager started. Restart the full bringup — `orion_bringup` waits for the agent, but there is a race on slow RPi4 units.
3. Try reactivating a specific controller manually:
   ```bash
   ros2 control set_controller_state mobile_base_controller active
   ```

---

### 🚗 Robot does not move when sending `/cmd_vel`

1. Verify `mobile_base_controller` is `active`.
2. The `mobile_base_controller` expects a **`TwistStamped`** message on `/mobile_base_controller/cmd_vel`, not a plain `Twist`. Teleop must use `stamped:=true` and the correct remap:
   ```bash
   ros2 run teleop_twist_keyboard teleop_twist_keyboard \
       --ros-args \
       -p stamped:=true \
       -p frame_id:="base_link" \
       --remap cmd_vel:=/mobile_base_controller/cmd_vel
   ```
3. Confirm the ESP32 watchdog is not immediately stopping the motors — check for `diff_ctl_motor_cmd` being received: `ros2 topic hz diff_ctl_motor_cmd`.

---

### 🧭 Odometry drifts significantly or jumps

- Encoder ticks-per-revolution and wheel diameter values in `orion_control` must match the physical robot. Check `orion_control/config/` for these parameters.
- Large jumps usually indicate that one encoder lost signal briefly (loose connector or cable too close to a motor). Inspect the wiring to ESP32 #1.

---

### 🦾 Servo does not respond to `forward_command_controller`

1. Confirm `forward_command_controller` is `active`: `ros2 control list_controllers`.
2. Verify the PWM channel is exported: `ls /sys/class/pwm/pwmchip0/pwm0` — this must exist before the container starts. If missing, manually run:
   ```bash
   sudo systemctl start pwm-setup.service
   ```
3. Check that the servo power rail is live — the MG996R draws up to 2.5 A stall current and will not move if powered from the RPi GPIO 5V pin alone.

---

## 📡 Sensor Issues

For detailed sensor-specific troubleshooting (udev rules, lifecycle, USB power, libdc1394, libcamera), see [Sensors & Modules](Sensors-and-Modules). Quick-reference table:

| Sensor | First check |
|---|---|
| 📡 LD19 LiDAR not publishing | `ros2 lifecycle get /ldrobot_lidar_ros2_node` — must be `active`; check `/dev/ttyLD19` |
| 📡 `/scan` has blind zones | Use `/scan_filtered` — raw `/scan` includes robot body reflections |
| 🟢 MaixSense A010 stops after 30–60 s | Use a powered USB hub (insufficient current on RPi4 USB port) |
| 🔴 OS30A `libdc1394.so.22: not found` | Create the ABI symlink (see [Sensors & Modules](Sensors-and-Modules#-os30a)) |
| 🔵 Astra S not detected | Run `install_udev_rules.sh` and trigger udev; confirm `/dev/astra_s` exists |
| 🍓 OV5647 no `/dev/video0` | Check `/boot/firmware/config.txt` for `camera_auto_detect=0` and `dtoverlay=ov5647`, then reboot |
| 🧭 MPU6050 not found | `i2cdetect -y 1` — `0x68` must appear; check `dtparam=i2c_arm=on` in `config.txt` |

---
