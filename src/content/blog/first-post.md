---
title: 'First Essay'
description: 'This is interesting, is this text a subtitle?'
pubDate: '9 Dec 2026'
heroImage: '../../assets/blog-placeholder-3.jpg'
---

<!--The title is effectively a H1 (one hashtag) header. Others should be smaller.-->
## Learning C and C++ 
I'm not a C++, or for that matter, a C programmer at all at this point. I will be working through many resources and texts over the next couple of weeks to get a start in programming in the languages. Within a year or two, I would love to be able to write my own fluent C and C++ programs, specifically for RF and signals intelligence tooling capabilities. As of now, I am merely able to draw my own GNU Radio flowgraphs to get the results I want in a variety of DSP situations, and I'm also not afraid to write out signals processing algoriths in python via numpy & vectors, however long it typically takes. I would love to be able to become at least an amateur in being anble to implement capabilities into hardware via embedded C, and be albe to use C++ for writing optimized programs in the future, as well as contribute to projects such as inspectrum.

I know this is a massive journey to start - we'll see how it goes. First off, I need to *read*. Resources below are going to help me understand the fields. Alongside this, I've made a github repo for write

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