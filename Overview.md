# Overview

The goal of this project is to add aesd-char-driver configuration parameters through sysfs. To do so, the base code will be the latest developed code from assignment 9. In addition, this code will be run in a Raspberry Pi 3 Model B+ and will be developed only by myself.

```mermaid
graph TD;
    A[Base Code from Assignment 9]-->C[Raspberry Pi 3 rootfs];
    B[Driver configuration parameter through sysfs]-->C[Raspberry Pi 3 rootfs];
    C[Raspberry Pi 3 rootfs]-->D[Final project];
```

## Target Build System

Buildroot will be used as target build system.

## Hardware Platform

Own Raspberry Pi 3 Model B+.

## Open Source Projects Used

No open source projects will be used.

## Previously Discussed Content

I plan to use all the development done by now. I will base my new development in the previously lectures about sysfs and kernel modules.

## New Content

The new content will be related with adapting the build system to the new hardware board Raspberry Pi. In addition to this, a new paremeter to configure aesd-char-driver will be implemented. This parameter will be able to configure the size of the circular buffer array.

## Shared Material

N/A.

## Source Code Organization

- Buildroot Repository will be hosted at https://github.com/cu-ecen-aeld/final-project-damarre89
- Application code will be hosted in a repository at https://github.com/cu-ecen-aeld/assignments-3-and-later-damarre89

## Team members

Myself.

## Schedule Page

Link to the schedule wiki page: https://github.com/users/damarre89/projects/1/

# Video for final project
[Download here the video](media/damarre89_final_project.MP4)