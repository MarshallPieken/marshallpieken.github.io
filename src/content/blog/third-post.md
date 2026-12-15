---
title: 'First Embedded Program and Build'
description: 'A Simple embedded Hello World program on the toolchain I set up.'
pubDate: '15 December 2026'
heroImage: '../../assets/blog-placeholder-2.jpg'
---

Today my goal is to boot test the ARM Cortex-M4 and M55 CPUs, simulated in QEMU. Turns out, this is a great excuse to also write a very basic embedded program for testing them. Below are the steps I took to write an embedded Hello World c program, its linker script, and its CMake toolchain to be able to run it on each simulated microcontroller.

## CMake Toolchain Setup



### Sources
---
ARM documentation with a convenient tutorial on making an embedded Hello World program:
- https://learn.arm.com/learning-paths/embedded-and-microcontrollers/bare-metal/hello/ 

A cortexm Github repository to reference for my own toolchain:
- https://github.com/cortexm/baremetal

