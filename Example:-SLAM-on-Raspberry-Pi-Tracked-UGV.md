## Overview
This instruction set steps through building a small tracked UGV controlled by two DC motors, and using a Raspberry Pi 4 (RPi) for primary computation.  The RPi 4 is used, rather than earlier models, as there is no stable support of the Intel RealSense camera used for SLAM for earlier models, and the RPi4 is the first Pi with USB3, which allows for the speeds needed by RealSense.  The particular mobile platform used is a COTS kit, and the Mobile Platform section outlines the resources for acquiring and building the kit, as well as the aspects that are actually crucial to the project.  The Compute to Drive section covers the hardware, RPi setup, and software required to drive the mobile platform with an XBox Controller.  The remaining sections cover how to get this teleoperable robot to perform Simultaneous Localization and Mapping (SLAM) using an implementation of Google Cartographer that makes use of ROS.  The sensor selections and the software configurations and implementations downstream of those selections are not the only, or necessarily the best way to get an RPi based robot performing SLAM; however, this is meant to be a low barrier to entry example to getting started with a UGV with SLAM capabilities.

## Mobile Platform
[SZDroit T200 COTS kit](https://smile.amazon.com/gp/product/B08R3TKHMZ/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&psc=1)

**Notes** on building the kit.
1. Screws for mounting the sides to the electronics deck were too short.  Kit provided 2.5M 8mm screws; 10mm were required.
2. Tracks had too much slack.  There were 5 extra links per track.  No tool was provided to extract them.  It was sufficient to lock the track in a vice, and use a thin blunted nail and hammer to knock two of the pins, 5 links apart far enough out the other side to be grabable by needle nose pliers.  One pin and five links were then left over, and the nail and hammer could be used to place one of the pins through the newly shortened track.
3. To mount the tracks on the wheels required the non-toothed wheel furthest from the toothed wheel to remain uninstalled until the tracks were properly placed.

## Compute to Drive
The computer used for motor control (commonly referred to as a "front seat driver" in multi-computer systems) is a [Raspberry Pi 3B+](https://www.raspberrypi.org/products/raspberry-pi-3-model-b-plus/) (referred to as "RPi" from here on).  These instructions guide the reader through installing Ubuntu MATE as the operating system for the RPi, and using the [DFRobot Motor Driver Hat](https://www.dfrobot.com/product-1911.html) to get the SZDroit T200 motors working.  Once the motors spin, the Teleop section describes how to drive the robot with an XBox 360 controller.

1. [RPi 4 installations and setup](https://github.com/westpoint-robotics/usma_embedded_computer/blob/master/rpi4.md)
2. [DFRobot Motor Driver Hat repository](https://github.com/DFRobot/DFRobot_RaspberryPi_Motor)

## Teleop

## Sensor(s) for SLAM
### [Intel Realsense D435i](https://www.intelrealsense.com/depth-camera-d435i/)
System space installations:
```
sudo apt install ros-noetic-realsense2-camera
sudo apt install ros-noetic-realsense2-description
sudo apt install ros-noetic-librealsense2
sudo apt install ros-noetic-pointcloud-to-laserscan
```
In user space:
```
cd ~/catkin_ws/src
git clone https://github.com/westpoint-robotics/usma_LiDAR
```
Move "pc2l" within the usma_LiDAR directory into ~/catkin/src.  You may ignore the rest of usma_LiDAR at this stage.

```
cd ~/catkin_ws
catkin_make
```
## Configurations for SLAM

## Compute for SLAM