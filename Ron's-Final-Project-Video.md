# Overview
This page provide's an overview of Ron's contribution to the AESD Final Project

# Video Outline
See [Ron's Final Project Video](https://youtu.be/TodEsQUs2qA)

The video demonstrates:

* Project overview
* Completed works in three sprint
* Introduce the hardware setup
* Run live socket test and driver test

# Challenges
My most difficult challenge when implementing this project were:

* A regression issue was found in the aesd driver. Improvements were implemented to make it work.
* After switched the hardware target to Raspberry Pi 4B, the QEMU needs to have a separate test branch to work.
* The default Buildroot for Raspberry Pi 4B only generates kernel and rootfs images. Need to configure the defconfig to also include other Raspberry Pi specific files to generate a final SD card image.
* Some small issue in configurating the Ethernet connection for the Raspberry Pi 4B.

# Lessons Learned
The most important topics I learned from this project were:

* Hands-on experience to build a Linux image for a hardware platform with Buildroot.
* For Raspberry Pi as the hardware target, need to update the defconfig to generate an SD card image that's ready to be used.
