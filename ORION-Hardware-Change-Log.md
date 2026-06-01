![orion_versions](https://github.com/DanielFLopez1620/orion_common/blob/main/docs/readmes/robots.jpg)

The ORION hardware follows a different versioning scheme from the software packages. It is based on the nomenclature **x**.**y**.**z**, where **x** is the major version, **y** represents notable changes, and **z** covers minor changes or fixes.

Based on this, the ORION Hardware Change Log is presented below.

## Index

- [Thesis Phase Development](#thesis-phase-development)
  - [Version 0.x.x](#version-0xx)
  - [Version 1.x.x](#version-1xx)
- [Forked Reborn Version](#forked-reborn-version)
- [Additional Resources](#additional-resources)
  - [The original thesis team](#the-original-thesis-team)
  - [More about the project](#more-about-the-project)
  - [Notes](#notes)

---

## Thesis Phase Development

This corresponds to the work carried out during the thesis development, consolidated in this fork as the [Mintaka Release](https://github.com/DanielFLopez1620/orion_common/releases/tag/v1.0), which covers all developments prior to the fork.

### Version 0.x.x

Oriented to the early development of the concept/idea of the robot. Shown as follows:

- **0.0.x:** Represents the first sketches and drawings of the robot.
  - **0.0.1:** Represents the brainstorming process designs.

![brainstorming](https://github.com/DanielFLopez1620/orion_common/blob/main/docs/memory/10.png)

  - **0.0.2:** Covers the 3 detailed prototype drawings produced after the team's debate.
  - **0.0.3:** Documents the selected winner after validation with members of RAS Javeriana.

![winner](https://github.com/DanielFLopez1620/orion_common/blob/main/docs/memory/15.png)

  - **0.0.4:** Re-draw of the winner, considering the changes suggested.

![winner_mod](https://github.com/DanielFLopez1620/orion_common/blob/main/docs/memory/21.jpg)

- **0.1.x:** Represents the first non-functional prototype of the robot, made with paper to illustrate the decided structure.
  - **0.1.1:** Has only one iteration, as it could not be modified afterward.
- **0.2.x:** Cardboard non-functional prototypes built to illustrate the concept to the thesis director and co-director for validation.
  - **0.2.1:** The early design of the pieces and attempts to replicate the final sketch.
  - **0.2.2:** First full design in cardboard, to validate with the teammates, members of RAS Javeriana and the director of the thesis.
  - **0.2.6:** Final cardboard version to present at the final submission of the project.

![cardboard_first](https://github.com/DanielFLopez1620/orion_common/blob/main/docs/memory/19.png)

  - **0.2.3:** Final cardboard prototype with the suggestions implemented.

![cardboard_final](https://github.com/DanielFLopez1620/orion_common/blob/main/docs/memory/22.jpg)

### Version 1.x.x

The real development of a functional robot with ROS 2 Jazzy, covering modeling, simulation, control, and firmware development.

- **1.0.x:** Oriented to the CAD development of the robot in FreeCAD.
  - **1.0.0:** The first design of the robot components, including adaptations for the electronic and mechanical components alongside the first iterations of the custom parts.

![electronic_components](https://github.com/DanielFLopez1620/orion_common/blob/main/docs/memory/23.png)
![mechanic_components](https://github.com/DanielFLopez1620/orion_common/blob/main/docs/memory/25.png)

  - **1.0.1:** Re-design of the elements of the robot to make them more modular, mostly focused on the spacers and platforms.

![custom_components](https://github.com/DanielFLopez1620/orion_common/blob/main/docs/memory/26.png)

  - **1.0.2:** Partial assemblies of ORION on Assembly2 Add-On of FreeCAD to experiment with the robot tolerances and placements.

![partial_assem](https://github.com/DanielFLopez1620/orion_common/blob/main/docs/memory/29.png)

  - **1.0.3:** Failed full assembly made on Assembly2 Add-On after several crashes due to the complexity of the model.

![failed_assem](https://github.com/DanielFLopez1620/orion_common/blob/main/docs/memory/27.png)

  - **1.0.4:** Failed full assembly on the Assembly3 Add-On after experiencing the same issues, even with fewer components.
  - **1.0.5:** Failed full assembly on the Assembly4 Add-On after encountering even more crashes than before.
  - **1.0.6:** Final experiments with FreeCAD partial assemblies to test all the robot components placements.
- **1.1.x:** After many problems with FreeCAD, the next step was to take advantage of URDF and the description models, to move toward the development of the robot.
  - **1.1.0:** Export of the meshes of the robot, and first plain URDF assembly.

![rviz_first](https://github.com/DanielFLopez1620/orion_common/blob/main/docs/memory/33.png)

  - **1.1.1:** Modification and full refactor of the URDF to make it modular by using macros, mainly focused on level and component structures.

![model_desc](https://github.com/DanielFLopez1620/orion_common/blob/main/docs/memory/37.png)

  - **1.1.2:** Adding joints with full definitions, expanding inertial and mass of the models, and fixing minor displacements.
  - **1.1.3:** Modifications of the base platform (in FreeCAD and then mesh update) to change position of the first floor components.

![walls](https://github.com/DanielFLopez1620/orion_common/blob/main/docs/memory/38.png)

  - **1.1.4:** Modifications of last floor, mainly focused on screen and screen support.
  - **1.1.5:** Adding modularity with params/args for cameras, raspberry pi, arms and colors.
- **1.2.x:** Once the model was ready, the simulation was near. This versioning represents the steps made on GZ Harmonic to make a fully functional robot.
  - **1.2.0:** First exports of the URDF model to GZ, to check collisions and material display.

![first_gz](https://github.com/DanielFLopez1620/orion_common/blob/main/docs/memory/45.png)

  - **1.2.1:** First integration of GZ plugin for actuators, worked for passive controllers for caster wheel and failed for both differential controller and joint position controller for arms.

![second_gz](https://github.com/DanielFLopez1620/orion_common/blob/main/docs/memory/46.png)

  - **1.2.2:** Changed the actuator plugins, modified the URDF to prevent certain collisions, and updated the params to make the actuators work. Also included the joint position broadcaster.

![actuators_gz](https://github.com/DanielFLopez1620/orion_common/blob/main/docs/memory/58.png)

  - **1.2.3:** Inclusion of sensors to the robot, mainly focused on cameras, LIDAR and IMU.

![sensors_gz](https://github.com/DanielFLopez1620/orion_common/blob/main/docs/memory/51.png)

  - **1.2.4:** Added modularity of the sensors and actuators based on the params previously described for cameras and arms.
  - **1.2.5:** Inclusion of noise models and update params of the different cameras, based on the camera's datasheets.
  - **1.2.6:** Modification of first floor with the help of FreeCAD and description model, after some balance improvements were required.
  - **1.2.7:** Failed to integrate custom plugins on touch sensor and screen.
  - **1.2.8:** Added a param to URDF and simulation to simplify the model and ignore inner components if it is desired to reduce simulation charge.
  - **1.2.9:** Added gz_ros2_control to the simulation to use the actuators with an interface valid for both simulation and the real robot.
  - **1.2.10:** Added option to select between native GZ plugins or ros2_control for actuators.
  - **1.2.11:** Included custom worlds for test and added a param to select a world.
  - **1.2.12:** Implemented ros_gz_bridges to communicate the simulation with the ROS ecosystem.

![gz_bridge_rviz](https://github.com/DanielFLopez1620/orion_common/blob/main/docs/memory/65.png)

  - **1.2.13:** Fixed tfs for sensors after visualizing info on RViz2.
  - **1.2.14:** Adding different configs of visualization for the various configurations of the robot.
  - **1.2.15:** Fixes on odometry after checking that some changes displaced the base_link, bad inertia and collisions mismatch.
- **1.3.x**: First functional and physical robot prototype, also covered the design of the electronic distribution of the robot.
  - **1.3.0:** First assembly of the robot, where some notes were taken to talk about the mechanical changes required and the first iterations on how to really build the robot.
  - **1.3.1:** Updated the description and models to address the errors found on the real robot, and proceeded to generate partial assemblies to check structural integrity, mainly using laser-cut MDF.
  - **1.3.2:** The first documented robot for building process and the first to integrate movement tests.

![brainstorming](https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P243.jpg)

- **1.4.x:** The second prototype of the robot, mainly managed as partial modifications of the 1.3.2.
  - **1.4.0:** Focused on a refactor of the power supply system, resulting in a stack of 12 rechargeable 18650 batteries.
  - **1.4.1:** Replaced the cable and wire connections to make sure enough power is reaching the components.
  - **1.4.2:** Made modifications on the first floor to reposition the charger and open a space to easily interact with the ESP32 reset button.
  - **1.4.3:** Experiments with the RPi4 and the robot to check the battery usage when everything is connected, implied some changes on cable management.
  - **1.4.4:** Phase focused on the development of the control for the DC motors, to implement a hardware interface by using µ-ROS and topics changes to later implement a Diff Drive Controller for ros2_control.
  - **1.4.5:** Added the forward command controller to the servos.
  - **1.4.6:** Modifications to the ros2_control parameters to make them more suitable for both simulation and the real robot.
  - **1.4.7:** Added second ESP32 program to use screen and touch sensors, with preliminary faces.
  - **1.4.8:** Adding washers to MDF wall joints to prevent damages when tightening screws, reorganized cable management for RPi and USB devices.
- **1.5.x:** A version that aimed to build a robot with fully 3D print structure.
  - **1.5.0:** Failed version after problems with the base platforms integrity.
- **1.6.x:** A real achievement on the robot for a 3D printed version.
  - **1.6.0:** A first construction on a 3D printed ORION and a RPi5. However, the robot didn't start up.
  - **1.6.1:** Replaced the USB-C charger and the connections to improve the current flow, it wasn't enough.
  - **1.6.2:** Re-connection of all the robot electronic components, wire changes and battery replacement of the stack to allow the robot to work.
  - **1.6.3:** Added microphone and CORAL for HRI applications, and tested energy consumption.
  - **1.6.4:** Changed the battery stack after discovering abnormal behavior with the existing cells.
  - **1.6.5:** Exploring additions to the stack in case of bad batteries.
- **1.7.x:** Demo versions oriented to some events mentioned below.
  - **1.7.1:** Stability fixes for the controller and updates following changes in the ROS 2 Control multi-threading management.
  - **1.7.2:** Version oriented to minor updates for a small demo at the Pontificia Universidad Javeriana.
  - **1.7.3:** Showcase version displayed at the ROS MeetUp Bogotá 2025.

## Forked Reborn Version

This phase begins after the Mintaka Release (thesis handoff) and covers the continued development of ORION by [DanielFLopez1620](https://github.com/DanielFLopez1620), starting in late 2024 / early 2025. It focuses on control refinement, containerization, hardware integration, and stabilization for real-world deployment.

### Version 1.8.x

- **1.8.0:** Control improvements on µ-ROS and hardware interface. Modifications to the ESP32 #1 firmware and the `ros2_control` hardware interface in `orion_control`, with parameter tuning in `orion_description` for better time and command response on PIDs, differential drive, and forward controllers. Alongside this, the G-Mov pan/tilt module was physically assembled and integrated into the robot, introducing the RPi Camera OV5647 on a servo-driven mount and the MPU6050 IMU. Structural refinements and cable management improvements were made to accommodate the new components.
- **1.8.1:** Introduced a three-layer Docker architecture to standardize development and deployment:
  - **`orion_base`:** Shared parent image with ROS 2 Jazzy and all common dependencies.
  - **`orion_dev`:** Full development environment as a VS Code DevContainer, with GUI support and all ORION packages.
  - **`orion_robot`:** Minimal deployment image for the RPi, managed via a `systemd` service for autostart on boot.
- **1.8.2:** Parameter review and general fixes across `orion_control`, `orion_base`, and `orion_utils_py`, focused on improving robot performance and updating package structure. Developed in parallel with `orion_tools` to validate SLAM, navigation, and teleoperation workflows on the real robot. Included power supply and connector improvements after stress-testing with the full sensor stack.
- **1.8.3** *(in progress):* Documentation sprint and stability fixes. Key changes include: adaptation to the LD19 driver's upstream migration of its SDK to a git submodule, structural reorganization of `docs/` utility scripts, addition of `orion_utils_cpp` as a C++ companion to `orion_utils_py`, retirement of `orion_chat`, and a full wiki refresh covering Software Architecture, Setup, Running ORION, Docker Guide, Sensors & Modules, and Troubleshooting.

## Additional resources

### The original thesis team

![team_and_robots](https://github.com/DanielFLopez1620/orion_common/blob/main/docs/readmes/the_team.jpg)

### More about the project

![poster_and_robots](https://github.com/DanielFLopez1620/orion_common/blob/main/docs/readmes/robots_and_poster.jpg)

### Notes

- The thesis-phase hardware versioning covers from January 24th to November 7th, 2024.