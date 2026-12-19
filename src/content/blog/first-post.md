---
title: 'My Goals with this Website'
description: 'Basic introduction to my intentions'
pubDate: '9 Dec 2026'
heroImage: ''
---

<!--The title is effectively a H1 (one hashtag) header. Others should be smaller.-->
## Learning microprocessor architectures
In particular, I'm learning the protocols, interfaces, and various mappings for ARM architectures. In my writeus you will see I am targeting the ARM Cortex-M4, Cortex-M7, Cortex-M55, and Cortex-A9 prcessors. I intend too boot these in QEMU, per chosen board specications to interact with them over UART: You can see in [my first build](https://marshallpieken.github.io/blog/third-post/) that I used an SN386 baord for emlation.

## Learning C and C++ 
I'm not experienced C++, or C for that matter, at the outset of this. I will be working through many resources and texts over the next couple of weeks to get a start in programming in the languages. Within a year or two, I would love to be able to write my own fluent C and C++ programs, specifically for RF and signals intelligence tooling capabilities. As of now, I am able to draw my own GNU Radio flowgraphs to get the results I want in a variety of DSP situations, and I've also written nurmerous signals processing algoriths in python via numpy & vectors. I would love to be able to become at least an amateur in being anble to implement capabilities into hardware via embedded C, and be able to use C++ for writing optimized programs in the future, as well as contribute to DSP projects which I've used quite a bit, such as [Inspectrum](https://github.com/miek/inspectrum).

I know this is a massive journey to start - we'll see how it goes. First off, I need to *read*. Resources below are going to help me understand the fields. Alongside this, I've made a github repo for write

## Digital Signals Processing
the eventual, overarching goal here is to learn how to create signals processing capabililies at the firmware level, for the ARM architectures. This will allow me ot fully bridge my current over-the-air PHY-level signals understanding with the processors which interact with the chips that transmit signals over the air.

## Firmware Disassembly Reverse Engineering
As another benefit to understanding the hardware-software bridge at the firmware level, as well as how to program the firmware itself, I intend to post various disassembly writeups - these will start with basic programs I write to boot-test the QEMU-emulated distributed systems all the way to disassembling real firmware in actual DSP, flight controller, and other firmwares, wherein I can potentially idenitfy vulnerabilities in them & alter their capabilities to fit specific preferences. This will take a while to get to, and as you'll see in my subsequent posts, I have a long way to go.

### Learning Resources
*These are some of the more notably helpful resources I've been listening to, reading end-to-end, and picking through certain sections of in order to fill in my own knowledge gaps. Some of them are technical textbooks I intend to break into certain form of programming with, while others are citeable papers which I can use as references for my architectural reasonings fown the line. This will be added to over time as I learn from more sources and cite them in my own writeups.*

**Digital Signals Processing**
- Software Defined Radio for Engineers, Travis Collins et al.
- The Halting Problems of Network Stack Insecurity, Sassaman et al.
  - https://files.usenix.org/s3fs-public/cdn/105516-Sassaman.pdf
- Over the Air: Exploiting Broadcom's Network Stack, Beniamini at Google's Project Zero
  - https://projectzero.google/2017/04/over-air-exploiting-broadcoms-wi-fi_4.html
- Amnesia:33 : How TCP/IP Stacks Breed Critical Vulnerabilities in IoT, OT, and IT devices
  - https://www.forescout.com/resources/amnesia33-how-tcp-ip-stacks-breed-critical-vulnerabilities-in-iot-ot-and-it-devices/
- 

**Embedded programming and architecture**
- Making Embedded Systems (2nd ed.), Elicia White
    - Paramount for understanding the architecture of embedded systems, as well as the purposes of each of their components.
- Blue Fox ARM Assembly Internals and Reverse Engineering, Maria Markstedter
    - Slightly out of scope for C/C++, but extremely helpful in understanding the underlying processing for the system, assuming it's ARM-based. Also great if you don't want to read over 1k pages of ARM manuals to try to familiarize yourself.
- Rust Atomics and Locks, Mara Bos

**C**
- The C Programming Language, Kerninghan & Ritchie
    - https://www.cs.sfu.ca/~ashriram/Courses/CS295/assets/books/C_Book_2nd.pdf
- Embedded C Programming, IIT MAdras Youtube channel
    - https://www.youtube.com/watch?v=3cqu_xnuPnw&list=PLUQpHm_JtukII_8U9pucV61MX2YE2CSUt
    - This one's unorthodox but their free youtube courses go very in-depth into DSP and low-level programming.

**C++**
- Practical C++ Programming, Steve Oualline