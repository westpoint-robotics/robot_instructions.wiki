# Linux Box Setup

## Overview

Setting up a Linux box for the purposes of these instructions, refers to, at bare minimum, installing the most recent distribution of Ubuntu used in the Robotics Research Center (RRC) in the EECS department.  This could be for a development laptop (Dell machines, labeled "ROS3##"), a companion computer for a robot (e.g. Intel NUC), or for an embedded device, such as a Raspberry Pi.  The sections below treat development and companion computers the same, with commentary as needed on how you might treat each differently, and in what ways they should be kept in agreement with one another.  Not all steps discussed will be necessary for everyone, or every situation.  Guidance is given for when each step might be appropriate.

***

## Development or Companion Computer

### If I want to do X, I will need to do Y

The following is a common list of situations for setting up a Linux box.  Each situation lists the number(s) used to designate relevant Procedure(s) for getting your computer set up.

* Setting up a development laptop for cadet use: 
* Setting up a development laptop for faculty use
* Setting up a companion computer for a robot (e.g. NUC, Brix)
* Setting up an embedded computer for a robot (e.g. Raspberry Pi, Odroid)

### Procedures

**1. Find or create an image**

   You can find images for [Ubuntu 18.04](http://releases.ubuntu.com/18.04/ubuntu-18.04.5-desktop-amd64.iso) and [Ubuntu 20.04](http://releases.ubuntu.com/20.04/ubuntu-20.04.2.0-desktop-amd64.iso) in the releases pages for ubuntu.com.  **As of April 2021, Ubuntu 20.04 is not widely used in the RRC.**  If you are building your system from scratch, and want precise control, this is the way forward.  Sometimes, however, there may be a development computer, or a robot companion computer you wish to replicate on other machines.  This might be the case if a large amount of work has been done to bring some functionality to a particular robot, and you now want to create a homogeneous swarm, or at least a common foundation for similar, if not identical robots.

   If the latter is the case, you will have to create an image of the computer hard drive you wish to clone to other machines.  There are many ways to create an image of a hard drive; Clonezilla is what is supported in the RRC.  The fastest way forward is to get a USB with Clonezilla installed from one of the faculty.  To proceed from scratch, you will need two 4GB or higher USB drives (one for Clonezilla, and one for your image).
  
*   **Create Clonezilla USB with Linux** 
    
     A. Assuming you are running Ubuntu, download Tuxboot using the following cli:

     ```
     sudo apt-add-repository ppa:thomas.tsai/ubuntu-tuxboot
     sudo apt-get update
     sudo apt-get install tuxboot
     sudo tuxboot
     ```

     B. On-Line Distribution: If you don't want to download a Clonezilla iso, use this option.  Keep the defaults ("Clonezilla Live Stable" as the Online Distribution, and "USB Drive" as the Type), and select your USB drive at the bottom.  Proceed to 4.

     C. Pre Downloaded: If you want to download a Clonezilla iso yourself, you may do so through the [Clonezilla](https://clonezilla.org/downloads/download.php?branch=stable) page, being sure to select "iso" as the file type in step 2.  Proceed to 5.

     D. Press "OK" to create your Clonezilla USB drive.  

     E. Select the second radio button by "Pre Downloaded" and then navigate to wherever you placed the Clonezilla iso.  Press "OK" to create your Clonezilla USB drive.

*    **Create Clonezilla USB with Windows**

     A. If you already have Rufus installed on your computer then skip to the next step (2).  Otherwise download and install Rufus on your MS Windows computer.

     B. [Download](https://clonezilla.org/downloads/download.php?branch=stable) the Clonezilla Live iso file.

     C. From MS Windows, run the Rufus program and follow the instructions in the GUI to install Clonezilla Live on your USB flash drive.


**2. Burn an image to USB**

   Make sure you have a blank USB of 4GB or larger.  If you are imaging from Windows, use [Rufus](http://rufus.ie/en_US/) to burn your image.  If you are working from a Ubuntu machine, you will use [Startup Disk Creator](https://ubuntu.com/tutorials/create-a-usb-stick-on-ubuntu#3-launch-startup-disk-creator).  You can start at step 3 in the tutorial.

**3. Use Clonezilla to image the desired machine**

**4. Install ROS**

**5. Additional installations and settings**

**6. Project specific setup**

***

## Embedded Computer

