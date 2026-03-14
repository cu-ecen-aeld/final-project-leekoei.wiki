# Overview
This project updated the Assignment 9 from the course "Linux Kernel Programming and Introduction to Yocto Project", and make the buildroot target device as the Raspberry Pi 4B. Another laptop or Raspberry Pi is used to  run the test script for verification. 

![rpi-project](https://github.com/user-attachments/assets/0bac7ac9-78e7-438f-adab-08b195b9f1e4)

The Raspberry Pi 4B unit that runs the Buildroot generated Linux image is connected to a Raspberry Pi touch screen:
![Raspberry-Pi-4B](https://github.com/cu-ecen-aeld/final-project-leekoei/blob/main/pics/IMG_1694.jpeg)
This unit is connected to the WiFi router through an Ethernet cable to provide wired connection.

Another Raspberry Pi 5 was used to run the test scripts. This unit has the Raspberry Pi OS 64-bit running, and connected to the same network with Wi-Fi connection:
![Raspberry-Pi-5](https://github.com/cu-ecen-aeld/final-project-leekoei/blob/main/pics/IMG_1697.jpeg)


# Target Build System
Buildroot is used to build the Linux image for the target hardware.

# Hardware Platform
A Raspberry Pi 4B board is used as the target hardware.

# Open Source Projects Used
There is no additional open source component used in this project, other than the buildroot project.

# Previously Discussed Content
The previous assignments are used in this project, including but not limited to aesdsocket and aesdchar componets.

# New Content
The new content outside the previous assignment is to cross-compile Linux image for Raspberry Pi target.

# Shared Material
The following project was used in this project:

https://github.com/leekoei/aesd-assignment-leekoei

https://github.com/cu-ecen-aeld/assignment-5-leekoei

# Source Code Organization
Buildroot Repository will be hosted at https://github.com/cu-ecen-aeld/assignment-5-leekoei

Application code will be hosted in in a repository at https://github.com/leekoei/aesd-assignment-leekoei

# Group Overview
This is an individual project.

# Schedule Page
The shared schedule page is located at:
https://github.com/users/leekoei/projects/1/views/6?visibleFields=%5B%22Title%22%2C%22Assignees%22%2C%22Status%22%2C261228922%2C%22Linked+pull+requests%22%2C%22Sub-issues+progress%22%5D&groupedBy%5BcolumnId%5D=261228922

# Sprint Summary
## Sprint 1
The two tasks in this sprint were completed. The summary can be found at:

https://github.com/cu-ecen-aeld/final-project-leekoei/blob/sprint-3/sprint-1/report-sprint-1.md

Commits in this sprint:

https://github.com/cu-ecen-aeld/assignment-5-leekoei/commit/ed0a9ba600aca3484553f529d1b66119545fe542

https://github.com/cu-ecen-aeld/assignment-5-leekoei/commit/fc47b04043f6497a9054981da494cc43e2b12449

https://github.com/leekoei/aesd-assignment-leekoei/commit/cc7cf3c0aeb308a02510247bae6318dd001369b2

## Sprint 2
The two tasks in this sprint were completed. The summary can be found at:

https://github.com/cu-ecen-aeld/final-project-leekoei/blob/sprint-3/sprint-2/report-sprint-2.md

Commits in this sprint:

https://github.com/cu-ecen-aeld/assignment-5-leekoei/commit/00861c43203af3528b077f97969e1ad00682bb56

## Sprint 3
The task in this sprint was completed. The summary can be found at:

https://github.com/cu-ecen-aeld/final-project-leekoei/blob/main/sprint-3/report-sprint-3.md

This sprint is final test on hardware, and no new commit created.
