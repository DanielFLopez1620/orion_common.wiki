# 🤖 ORION Project – Low-Cost Robot for Human-Robot Interaction in ROS 2

[![Video de ORION](https://img.youtube.com/vi/loGJsHqacME/maxresdefault.jpg)](https://youtu.be/loGJsHqacME)

<div align="center">
<table>
  <tr>
    <td align="center">
      <img src="https://github.com/DanielFLopez1620/orion_common/blob/felipe/doc_and_for/1/docs/readmes/orion_hi_updated.gif?raw=true" alt="orion_hi" width="400">
    </td>
    <td align="center">
      <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/readmes/orion_hi.gif?raw=true" alt="orion_welcome" width="400">
    </td>
  </tr>
</table>
</div>

Welcome to the **ORION** project wiki: a low-cost, modular, and extensible robot designed for **Human-Robot Interaction (HRI)** applications within the **ROS 2 Jazzy** ecosystem.  
ORION combines multiple technologies like ROS 2, **GZ Sim**, **µ-ROS**, **Computer Vision (CV)**, and **Artificial Intelligence (AI)**, offering a robust and educational platform for universities, research centers, and robotics enthusiasts.

---

## 📋 Index

- [About this Wiki](#about-this-wiki)
- [orion\_common – Core System Functionality](#orion_common--core-system-functionality)
- [Other Project Tools](#other-project-tools)
- [Where to Start?](#where-to-start)

---

<a id="about-this-wiki"></a>

## 🗂️ About this Wiki

This wiki is designed to guide you through the **construction**, **versioning**, **deployment**, and **customization** of ORION.  
Here you'll find technical information, step-by-step guides, simulations, open hardware, and detailed documentation of every robot component.

> Whether you're looking to simulate, build the robot, or expand it with your own modules — this is the place to start.

---

<a id="orion_common--core-system-functionality"></a>

## 🧠 [orion_common](https://github.com/DanielFLopez1620/orion_common/tree/main) – Core System Functionality

This repository includes the essential packages that allow ORION to operate in both simulation and real hardware environments.

| 📦 Package               | Description                                                                                                    |
| ------------------------ | -------------------------------------------------------------------------------------------------------------- |
| [orion](https://github.com/DanielFLopez1620/orion_common/tree/main/orion)             | Meta-package that groups the core packages to simplify compilation and deployment.                              |
| [orion_assets](https://github.com/DanielFLopez1620/orion_common/tree/main/orion_assets)             | Directory that contains the original FreeCAD model files of the robot, and the manufacturing files for 3D print and laser cut                              |
| [orion_base](https://github.com/DanielFLopez1620/orion_common/tree/main/orion_base)       | Main node for the robot base: includes odometry logic, differential control, and `tf` publishing.               |
| [orion_bringup](https://github.com/DanielFLopez1620/orion_common/tree/main/orion_bringup)     | Scripts and launch files to start the robot in simulation or on real hardware with a single command.            |
| [orion_control](https://github.com/DanielFLopez1620/orion_common/tree/main/orion_control)     | Integration with [ros2_control](https://control.ros.org/) and custom drivers for motors and actuators.          |
| [orion_description](https://github.com/DanielFLopez1620/orion_common/tree/main/orion_description) | URDF/XACRO robot models, sensors, frames, meshes, and `robot_state_publisher` definitions.                      |
| [orion_docker](https://github.com/DanielFLopez1620/orion_common/tree/main/orion_docker)      | Dockerfiles and scripts to build ready-to-run Docker containers using DevContainers.                            |
| [orion_utils_py](https://github.com/DanielFLopez1620/orion_common/tree/main/orion_utils_py)    | Auxiliary Python tools: configuration management, visualization, and useful calculations.                       |
| [orion_utils_cpp](https://github.com/DanielFLopez1620/orion_common/tree/main/orion_utils_cpp)   | C++ mirror of `orion_utils_py`: standalone ROS 2 nodes for demos, diagnostics, and testing.                    |

> ⚙️ This repository is the functional heart of ORION. If you're getting started, we recommend cloning it first and exploring each of its packages.

---

<a id="other-project-tools"></a>

## 🧰 Other Project Tools

In addition to the core system, ORION integrates supplementary tools that extend its capabilities in HRI, mapping, navigation, and multimodal communication.

| 📦 Repository             | Description                                                                                                                                                  |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [emotion_detector](https://github.com/Tesis-ORION/emotion_detector)    | Real-time emotion detection module using CV and CNNs. Enables the robot to adapt its behavior based on perceived emotions.              |
| [orion_tools](https://github.com/DanielFLopez1620/orion_tools/tree/main)         | Toolset and configurations for navigation (`nav2`), SLAM (`slam_toolbox`, `cartographer`), and teleoperation via keyboard or joystick.              |
| [orion_web_interface](https://github.com/Tesis-ORION/orion_web_interface) | Web interface for monitoring, visualization, and remote control of the robot via WebSockets.                                                         |
| [audio_messages](https://github.com/Tesis-ORION/audio_messages)     | Custom ROS 2 message types for transmitting text and audio within the system, mainly related with ORION chat applications.                                                                        |
| [depth_ydlidar_os30a](https://github.com/Tesis-ORION/Depth_ydlidar_os30a) | Driver and configuration for the OS30A LIDAR, for depth image and cloud points.                                                      |
| [depth_maixsense](https://github.com/Tesis-ORION/depth_maixsense_a010)     | Node for the MaixSense A010 camera, compatible with ROS 2 to capture depth video.                                                            |
| [depth_orbbec_astra](https://github.com/Tesis-ORION/depth_orbbec_astra)  | Driver for the Orbbec Astra S camera, ROS 2 Jazzy-compatible to get RGBD videos.                                                  |
| [orion_gz](https://github.com/DanielFLopez1620/orion_gz/tree/main)                      | GZ Sim configuration and model for using ORION in simulation when you do not have the real robot.                                |

> 🚀 These modules can be used independently or integrated with [orion_common](https://github.com/DanielFLopez1620/orion_common/tree/main) to equip ORION with advanced perception and communication abilities.

---

<a id="where-to-start"></a>

## 🧭 Where to Start?

1. 👉 Check the [orion_common](https://github.com/DanielFLopez1620/orion_common/tree/main) section to learn the fundamentals.
2. 👉 Review the hardware in the [build wiki](https://github.com/DanielFLopez1620/orion_common/wiki/Building-your-own-ORION-robot) to assemble your ORION.
3. 👉 Use [orion_bringup](https://github.com/DanielFLopez1620/orion_common/tree/main/orion_bringup) to launch the real robot or use [orion_gz](https://github.com/DanielFLopez1620/orion_gz/tree/main) to try the simulation.
4. 👉 Explore the additional packages based on your interests (SLAM, voice, emotions…).

---
