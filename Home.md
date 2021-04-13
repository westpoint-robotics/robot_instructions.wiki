
# Robot Instructions

The intention for this repository is to facilitate efforts of USMA West Point cadets, faculty and collaborators to do useful work with robotic platforms in a relatively short time.  The instructions include an index of topics in the event that you need help with one particular problem, or aspect of building your robotic system.  But if you are starting from the ground up, or nearly so, this wiki is meant to guide you through the decisions you will need to make and problems you will have to solve to achieve your goal.  Goals are organized by the type of action you want your robot to perform, such as Simultaneous Localization and Mapping (SLAM), object categorization, or threat assessment.  The wiki contains sections discussing how to proceed with each of these, and piecewise steps through sub problems, including platform selection to get you working with a robot that can successfully engage in the desired activity.  If you find yourself starting with a mobile platform, and not fully knowing what you will need to do with it, you can refer to the index under "mobile platforms" and from there find the one you're working with.  You will be guided to the repository(ies) you need to get your robot to the point of being able to move in the world. 

***

## Computer and Embedded Device Setup

* For nearly all projects, you will need a [ROS](http://wiki.ros.org/) enabled Linux computer.  For some projects this will just be a development laptop, though for many projects, you may also need a Linux machine as the main computer you use for your robot.  If you are a cadet, please consult an instructor or advisor.  For faculty members needing to set up or restore a computer to have basic ROS functionality, see [os-setup](https://github.com/westpoint-robotics/os-setup).  The os-setup repository has a number of avenues to explore depending on your specific needs.  For guidance, and additional detail, please see the [Linux Box Setup](https://github.com/westpoint-robotics/robot_instructions/wiki/Linux-Box-Setup) page.

* For projects requiring a smaller embedded device (e.g. [Raspberry Pi or Odroid](https://github.com/westpoint-robotics/usma_embedded_computer)), you will need to make sure it is properly configured, and set up with ROS as needed.


***

## Simultaneous Localization and Mapping (SLAM)

Simultaneous Localization and Mapping, or SLAM refers to a category of algorithms that do was their name suggests.  SLAM uses data about an agent (robotic, human, automotive, etc.) moving through an unknown environment to build a single coherent or "global" map from a set of sub maps of more immediate surroundings.  The sub maps are constructed using nearby environmental features, and a matching of a subset of local features with features in the global map allows SLAM to localize the agent within the global map, and continue adding to or refining the global map using the sub map.  There are many [SLAM strategies](https://en.wikipedia.org/wiki/Simultaneous_localization_and_mapping), and specific algorithms, but the one referenced here is [Google Cartographer](https://google-cartographer.readthedocs.io/en/latest/), which has a high accuracy, and is robust compared to alternative algorithms.
As implied above, no robotic platform is needed to perform SLAM (from here on "Cartographer" will be used interchangeably for SLAM and Google's implementation as such).  However, we will be proceeding under some assumptions, and you will need to make decisions on the particular sensors to use for your system to work, whether that system is built into a backpack, sitting on a push cart, or integrated into a robot or car.

### Assumptions
* You will be using a computer (see Computer and Embedded Device Setup) running Linux with ROS installed.
* You will be using a mobile platform, either an Unmanned Ground Vehicle (UGV), or an Unmanned Aerial Vehicle (UAV).
* You will be using a LiDAR, or depth camera, and an IMU.

### Selections
* Mobile Platform (see the Index in the sidebar)
* Visual Sensor (see Index)
* IMU
   * Onboard: embedded in the mobile platform.  
   * [Microstrain](https://github.com/ros-drivers/microstrain_mips) GX5 series.  
   * Internal to LiDAR (e.g. the Ouster OS1 series), or depth camera (e.g. the RealSense D435i, the "i" indicates an embedded IMU).


***

## Object Categorization

The primary approach used for object categorization in the Robotics Center is called You Only Look Once (YOLO).  This is a computationally intense algorithm, and requires [HARDWARE].  For relevant software set up and usage,follow [YOLO with ROS](https://github.com/westpoint-robotics/darknet-yolov3-ros).  
In terms of camera hardware and ROS packages, you can go as simple as a web camera.  However, higher end cameras will give you better results, and may make it easier to implement other algorithms, such as SLAM, or threat assessment.  The [FLIR](https://www.flir.com/browse/industrial/machine-vision-cameras/) Blackfly cameras are robotics quality RGB cameras, and can be used with installation of the ROS compliant [Spinnaker](https://github.com/westpoint-robotics/usma_spinnaker) packages.   Intel's [depth and tracking cameras](https://www.intelrealsense.com/) are good options if you also want to perform SLAM, if you want information on where a categorized object of interest is relative to your robot, if you want to track such an object, or some combination of the above.  For any of the RealSense cameras, you will need the ROS RealSense [camera and description](https://github.com/IntelRealSense/realsense-ros) packages, as well as [librealsense drivers](https://github.com/IntelRealSense/librealsense2-release).

***

## Threat Assessment 
https://github.com/westpoint-robotics/usma_threat_ros


