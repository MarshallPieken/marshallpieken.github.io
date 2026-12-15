---
title: 'Simulated Embedded Workspace Setup'
description: 'Invovles QEMU setup, mistakes, and buildroot for amulating ARM images.'
pubDate: '14 December 2026'
heroImage: ''
---

# Notes for ARM & Aarch64 CPU Emulation in QEMU

## Purpose
---
I want to learn how to emulate a distributed system in software, as well as build them myself down the line. I do not have much embedded programming experience if at all - just books which I've read on how processors and low-level computing work (most notably including Jon Stokes's Inside the Machine; Jim Ledin's Modern Computer Architecture and Organization; and Maria Marksteder's ARM Assembly Internals & Reverse Engineering.) I'm also coming at this with amateur x86_64 NASM Assembly and full-stack & algorithmic Python programming experience, on top of amateur binary engineering experience. This endeavor will be a fantastic excuse to also learn C and C++ for embedded systems from the ground up.

To make its physical implementation more feasible, I've defined the processors I'm emulating to revolve around a Zynq 7000 system-on-chip (SoC), which is based off the AMD (the company which licenses ARM CPU architectures) SoC architecture.

First thing's first, though: I need to actually setup the software-defined environment wherein I program and test embedded components for this eventual bare-metal distributed system.

## Setup
---
My intention here is to emulate the ARM Cortex-M4, Cortex-M5, and Aarch64 Cortex-A53 microprocessors in QEMU as a testbed for developing & testing embedded firmware on these simulated processors. QEMU provides a nifty guide on acquiring them and setting up their CLI commands with gcc compilation, and ARM provides a useful beginner’s guide for learning about the Cortex-series processors and their implementations.

The ARM CPUs listed here are typically for low-level embedded systems programming or real-time operating systems (RTOSes), and do not run kernels or operating systems. For this reason they're used in drones

I was able to follow the guides and set up the CLI interfaces for both the ARM & Aarch64 systems:

```bash
user@display:~/software-dev/embedded-engineering$ arm-none-eabi-gcc --version
arm-none-eabi-gcc (Arm GNU Toolchain 15.3.Rel1 (Build arm-15.149)) 15.3.1 20260627
Copyright (C) 2025 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

user@display:~/software-dev/embedded-engineering$ aarch64-none-elf-gcc --version
aarch64-none-elf-gcc (Arm GNU Toolchain 15.3.Rel1 (Build arm-15.149)) 15.3.1 20260627
Copyright (C) 2025 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

I also now have the Cortex-M4 & M55 MPU images I need: 
```bash
user@display:~/software-dev/embedded-engineering$ qemu-system-arm -machine help | grep Cortex-M4
mps2-an386           ARM MPS2 with AN386 FPGA image for Cortex-M4
netduinoplus2        Netduino Plus 2 Machine (Cortex-M4)
user@display:~/software-dev/embedded-engineering$ qemu-system-arm -machine help | grep Cortex-M55
mps3-an547           ARM MPS3 with AN547 FPGA image for Cortex-M55
```

I also acquire the Aarch64 A9:
```bash
user@display:~/software-dev/embedded-engineering$ qemu-system-aarch64 -machine help | grep zynq-a9
xilinx-zynq-a9       Xilinx Zynq Platform Baseboard for Cortex-A9
```

For reference, the three CPU images I'll use here are the:
- mps2-an386 
- mps3-an547
- xilinx-zynq-a9

via the qemu-system-arm and qemu-system-aarch64 commands.


I wonder what happens if I simply run each one:
```bash
user@display:~/software-dev/embedded-engineering$ qemu-system-aarch64 -machine xilinx-zynq-a9 
Segmentation fault (core dumped)
```
```bash
user@display:~/software-dev/embedded-engineering$ qemu-system-arm -machine mps3-an547 
qemu: fatal: Lockup: can't escalate 3 to HardFault (current priority -1)

R00=00000000 R01=00000000 R02=00000000 R03=00000000
R04=00000000 R05=00000000 R06=00000000 R07=00000000
...
s30=00000000 s31=00000000 d15=0000000000000000
FPSCR: 00040000
VPR: 00000000
Aborted (core dumped)
```
```bash 
user@display:~/software-dev/embedded-engineering$ qemu-system-arm -machine mps2-an386
qemu: fatal: Lockup: can't escalate 3 to HardFault (current priority -1)

R00=00000000 R01=00000000 R02=00000000 R03=00000000
R04=00000000 R05=00000000 R06=00000000 R07=00000000
...
s30=00000000 s31=00000000 d15=0000000000000000
FPSCR: 00000000
Aborted (core dumped)
```
Well that didn't work, but at least QEMU came back correct. It turns out I need to actually acquire and build the images themselves, and these QEMU options are simply QEMU's compatibility with them, allowing you to run images as these devices, granted you have their images. I went ahead and used Buildroot to run an aarch64 A9 embedded CPU. Upon cloning it (), I ran `make manuconfig` and up came the menu in the image below.

![Buildroot menu config top-level menu](../../assets/buildroot-menuconfig.png)

All I did was specify under Toolchain for GDB to be connected. 

To build the buildroot AArch64 A9 image, I used its included makefile script to construct the image via the commands below:
```bash
cd ~/.../buildroot
make list-defconfigs # to ensure that the qemu_aarch_64_virt_defconfig is in there to build it with
make O=output-qemu-virt qemu_aarch64_virt_defconfig # building the actual firmware image
qemu-system-aarch64 -machine xilinx-zynq-a9 # Used qemu to actually run the embedded virtual machine
./output-qemu-virt/images/start-qemu.sh     # running and entering the actual embedded aarch64 VM
```
Buildroot then generated `buildroot/output-qemu-virt/images/start-qemu.sh`, which I ran to enter the constructed firmware image itself, via `./buildroot/output-qemu-virt/images/start-qemu.sh`. I was then able to verify the make of the machine with `uname -a`:
```
# uname -a
Linux buildroot 6.18.7 #1 SMP Mon Dec 14 14:43:13 EST 2026 aarch64 GNU/Linux
```

The Cortex-M4 & M55 simulations do not have their own images. Instead of acquiring someone else's firmware images to slap into them and test, I'll take the opportunity here to write my own (very basic) C program, its linker script, and its CMake toolchainfor emulating its execution on both microprocessors.

The next post will be about making the CMake tooolchain, as well as a bare-methal `hello.c` file and its linker script for running on the QEMU-emulated Cortex M4 and M55 CPUs which we've been setting up in this post. Cheers!

## Sources
---

    • https://en.wikipedia.org/wiki/ARM_Cortex-M
    • https://en.wikipedia.org/wiki/Register-transfer_level
    • https://learn.arm.com/install-guides/gcc/arm-gnu/
    • https://www.qemu.org/docs/master/devel/testing/main.html#qemu-iotests
    • https://community.arm.com/cfs-file/__key/telligent-evolution-components-attachments/01-2142-00-00-00-00-52-96/White-Paper-_2D00_-Cortex_2D00_M-for-Beginners-_2D00_-2016-_2800_final-v3_2900_.pdf
    • https://docs.amd.com/r/en-US/ug585-zynq-7000-SoC-TRM/Introduction?tocId=Hf6C7Oo5ABvv2hkWRoiihQ 
    • https://support.arm.com/documentation/100511/latest/ 
    • https://www.qemu.org/docs/master/system/gdb.html
    • https://sourceware.org/gdb/current/onlinedocs/gdb.html/Connecting.html 
    • https://sourceware.org/gdb/current/onlinedocs/gdb.html/ARM.html
    • https://cmake.org/cmake/help/latest/index.htmle