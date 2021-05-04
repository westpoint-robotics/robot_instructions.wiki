## Overview
This instruction set steps through building a small tracked UGV controlled by two DC motors, and using a Raspberry Pi 3B+ (RPi) for primary computation.  The particular mobile platform used is a COTS kit, and the Mobile Platform section outlines the resources for acquiring and building the kit, as well as the aspects that are actually crucial to the project.  The Compute to Drive section covers the hardware, RPi setup, and software required to drive the mobile platform with an XBox Controller.  The remaining sections cover how to get this teleoperable robot to perform Simultaneous Localization and Mapping (SLAM) using an implementation of Google Cartographer that makes use of ROS.  The sensor selections and the software configurations and implementations downstream of those selections are not the only, or necessarily the best way to get an RPi based robot performing SLAM; however, this is meant to be a low barrier to entry example to getting started with a UGV with SLAM capabilities.

## Mobile Platform
[SZDroit T200 COTS kit](https://smile.amazon.com/gp/product/B08R3TKHMZ/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&psc=1)

## Compute to Drive
[Raspberry Pi 3B+](https://www.raspberrypi.org/products/raspberry-pi-3-model-b-plus/)

[RPi 3B+ installations and setup](https://github.com/westpoint-robotics/usma_embedded_computer/blob/master/rpi3b.md)

[DFRobot Motor Driver Hat](https://www.dfrobot.com/product-1911.html)

[DFRobot Motor Driver Hat repository](https://github.com/DFRobot/DFRobot_RaspberryPi_Motor)

## Sensor(s) for SLAM
[Intel Realsense D345i](https://www.intelrealsense.com/depth-camera-d435i/)
`sudo apt install ros-melodic-realsense2-camera`
`sudo apt install ros-melodic-realsense2-description`

## Configurations for SLAM

## Compute for SLAM