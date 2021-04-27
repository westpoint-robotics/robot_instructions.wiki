![SLAM](https://github.com/westpoint-robotics/robot_instructions/blob/main/visuals/SLAM.png)

## Overview

Simultaneous Localization and Mapping, or SLAM refers to a category of algorithms that do was their name suggests.  SLAM uses data about an agent (robotic, human, automotive, etc.) moving through an unknown environment to build a single coherent or "global" map from a set of sub maps of more immediate surroundings.  The sub maps are constructed using nearby environmental features, and a matching of a subset of local features with features in the global map allows SLAM to localize the agent within the global map, and continue adding to or refining the global map using the sub map.  There are many [SLAM strategies](https://en.wikipedia.org/wiki/Simultaneous_localization_and_mapping), and specific algorithms, but the one referenced here is [Google Cartographer](https://google-cartographer.readthedocs.io/en/latest/), which has a high accuracy, and is robust compared to alternative algorithms.
As implied above, no robotic platform is needed to perform SLAM (from here on "Cartographer" will be used interchangeably for SLAM and Google's implementation as such).  However, we will be proceeding under some assumptions, and you will need to make decisions on the particular sensors to use for your system to work, whether that system is built into a backpack, sitting on a push cart, or integrated into a robot or car.

## Assumptions
* You will be using a computer (see [Computer and Embedded Device Setup](https://github.com/westpoint-robotics/robot_instructions/wiki/Computer-and-Embedded-Device-Setup)) running Linux with ROS installed.
* You will be using a mobile platform, either an Unmanned Ground Vehicle (UGV), or an Unmanned Aerial Vehicle (UAV).
* You will be using a LiDAR, or depth camera, and an IMU.

## Selections
* Mobile Platform (see the Index in the sidebar)
* Pointcloud/Laser Scan Sensor (see Index)
* IMU
   * Onboard: embedded in the mobile platform.  
   * [Microstrain](https://github.com/ros-drivers/microstrain_mips) GX5 series.  
   * Internal to LiDAR (e.g. the Ouster OS1 series), or depth camera (e.g. the RealSense D435i, the "i" indicates an embedded IMU).

## Examples

* [Tracked UGV with Raspberry Pi](https://github.com/westpoint-robotics/robot_instructions/wiki/Example:-SLAM-on-Raspberry-Pi-Tracked-UGV)
* Jackal with SARA Sensor Frame