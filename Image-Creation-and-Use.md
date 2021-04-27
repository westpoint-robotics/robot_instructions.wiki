## Overview

This instruction set covers imaging a computer with a Linux based image.  You will either be burning an Ubuntu image, and completing additional installation and set up using [os-setup](https://github.com/westpoint-robotics/os-setup), or using the image of a computer already configured in a way that should be kept standard.  This could mean a minimally equipped development laptop (Dell machines, labeled "ROS3##"), or a companion computer for a robot (e.g. Intel NUC) that has a complex and extensive solution for SLAM, Object Categorization, and or other such capabilities in place.  The instruction set shows you how to:

1. Find or Create an Image
2. Create [Clonezilla](https://clonezilla.org/) USB.
3. Burn an OS or Hard Drive Image to USB.
4. Use Clonezilla to Image Target Computer

***

## 1. Find or Create an Image

You can find images for [Ubuntu 18.04](http://releases.ubuntu.com/18.04/ubuntu-18.04.5-desktop-amd64.iso) and [Ubuntu 20.04](http://releases.ubuntu.com/20.04/ubuntu-20.04.2.0-desktop-amd64.iso) in the releases pages for ubuntu.com.  **As of April 2021, Ubuntu 20.04 is not widely used in the RRC.**  If you are trying to image a hard drive, and then burn that image to a new target drive, follow [these instructions](https://clonezilla.org/show-live-doc-content.php?topic=clonezilla-live/doc/04_Create_Recovery_Clonezilla) from Clonezilla.  Before that, you will need a USB drive with Clonezilla installed (see 2).  Alternatively, you can use the dd command in the form *$ dd if=[source] of=[target.iso]*  For example:

`dd if=/dev/sda of=~/my_folder/my_image.iso`

See this [tutorial](https://www.thegeekdiary.com/how-to-backup-linux-os-using-dd-command/) for further details.

## 2. Create Clonezilla USB

There are many ways to create an image of a hard drive; Clonezilla is what is supported in the RRC.  The fastest way forward is to get a USB with Clonezilla installed from one of the faculty.  To proceed from scratch, you will need two 4GB or higher USB drives (one for Clonezilla, and one for your image).
  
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


## 3. Burn an OS or Hard Drive Image to USB

   Make sure you have a blank USB of 4GB or larger.  If you are imaging from Windows, use [Rufus](http://rufus.ie/en_US/) to burn your image.  If you are working from a Ubuntu machine, you will use [Startup Disk Creator](https://ubuntu.com/tutorials/create-a-usb-stick-on-ubuntu#3-launch-startup-disk-creator).  You can start at step 3 in the tutorial.  

## 4. Use Clonezilla to Image Target Computer

  These instructions have been validated with Dell computers, but should apply with little difference to an Intel NUC, Gigabyte Brix, etc.  Note, there are short hand comments used below.  For example, "TAB < OK >" means press <kbd>Tab</kbd> until you highlight "< OK >", and then press <kbd>Enter</kbd>.  What is detailed below essentially follows Clonezilla's [restore disk image instructions](https://clonezilla.org/show-live-doc-content.php?topic=clonezilla-live/doc/02_Restore_disk_image) starting at E.  There may be minor differences, but most will be stylistic.

  A.  If you are imaging something other than a laptop, make sure you have a keyboard, mouse and monitor connected.
  
  B. With power OFF, plug in your Clonezilla USB drive.
  
  C. Turn power ON.

  D. At the "Dell" (or similar) splash screen, hold <kbd>F2</kbd> until you are taken to BIOS.

  E. In the "General" tab, navigate to "Boot Sequence" and make sure USB Storage Device is at the top of the list.

  F. Under "Secure Boot", navigate to "Secure Boot Enable" and verify that it is disabled.

  G. Click <kbd>Apply</kbd>, then OK and exit.

  H. The computer should reboot automatically, otherwise power it ON.

  I. If everything is set correctly, the computer will have booted to the Clonezilla USB, and "Clonezilla live (VGA 800X600)" will be selected.  Press <kbd>Enter</kdb> to continue booting.

  J. English TAB < OK >

  K. Default keyboard TAB < OK >

  L. Start Clonezilla TAB < OK >

  M. device-image TAB < OK >

  N. local_dev TAB < OK >

  O. Plug in the USB, or Hard Drive that has the image to be burned.

  P. Wait five seconds, and press <kbd>Enter</kbd>

  Q. Arrow down to sdc1 (** this could be sdb1 as indicated in the Clonezilla instructions, as long as it isn't sda#, which is how the computer being imaged will be designated **), TAB < OK >

  R. There should be only one image to select, but in case there are multiple, you will be looking for one with a name similar to "2020-08-26-17-img_ROS301AUG_26_CZ_IMG".  Select the desired image, and TAB to < DONE >.

  S. Beginner Mode

  T. Select sda as the disk to be overwritten.  TAB < OK >.

  U. TAB < OK > for "Yes, check the image before restoring"

  V. Keep the default to choose what to do after restoring the image, unless you know you want to reboot or poweroff.  Make your selection and TAB < OK >.

  W. When prompted, pres <kbd> Enter </kbd>

  X. You will be prompted to enter "y" twice to continue.  For each, press <kbd>y</kbd> and <kbd>Enter</kbd>.

  Y. Imaging will take several minutes, around 10 to 15.  If everything executes properly, select the option to poweroff.

  Z. Once the computer is shut down, unplug the drive with the image, and the drive with Clonezilla.  You should now be able to power on your newly imaged machine and have it boot to the newly burned image.

#### TODO: Alternate way to create an image of your HD?  Validate.