---
title: 'First Embedded Program and Build'
description: 'A Simple embedded Hello World program on a QEMU-simulated ARM Cortex-M4 chip.'
pubDate: '18 December 2026'
heroImage: '../../assets/an386-system-overview.png'
---

For boot-testing my ARM Cortext-M4 QEMU image - This also turned out to be a fantastic opportunity to write my own embedded source code and modified linker script. Since I've never programmed in C++ before, I get to start this from bare scratch. If you want to see how I set up the QEMU emulation testbed, feel free to skim my second post on this blog. 

For reference, I'm also going to be pulling from various soruces listed at the bottom of this page, which will help greatly in understanding how the programs are structured.

### Understanding the Architecture 
To understand what I even need to do, I ought to understand how the ARM RISC architecture works: Let's start with the Cortex-M4. 

First, i need to map memory to it in order for it to process anything. This is required since there is no MMU (memory managemnt unit), which means that I need to enter the addresses myself which are fixed by the board. I templated off [baremetal's minimal examples](https://github.com/cortexm/baremetal) to carry me thorugh this learning exercise and establish a baseline of expectations for myself to be able to perform. I reference baremetal's files for different sections, before using it to write out my own simulated ARM Cortex-M4 CPU initialization code based off AN386 board architecture specification. 

The Cortex-M4 architecture PDF download is available [here](https://documentation-service.arm.com/static/5ed1094dca06a95ce53f8a9f). I'm using its section 3.1's Memory Map for reference, with external XBT Synchronous RAM (SSRAM1) space allocation for my basic starting program.

I also used the [Cortex-M System Design Kit documentation](https://pack-content.cmsis.io/Keil/V2M-MPS2_CMx_BSP/1.8.2/Boards/ARM/V2M-MPS2/Documents/DDI0479C_cortex_m_system_design_kit_r1p0_trm.pdf) for learning the exact bit structure of the volatile register mappings I used in my small main.cpp program, allowing me to find which bits to flip to build the loops I needed in it.  

I'll get more into it below, for building main.cpp's mapping & logic, as well as altering a linker script I was able to cop for my purposes.

### main.cpp
I templated off of _ for this as well- but with a few twists. I had to identify the register mappings specific to the ARM Cortex-M4's chip, as well as the AN386's infrastructure. The CMSDK ABP subsystem, section 3.6 of the AN386 Application Note, lists UART0 at address _: I decided to use this for my communications to the host machine via QEMU, and thus based my register mappings off it. I was able to base this judgement off of fogure 3-2 - the AN386's System Overview, also shown below.

![AN386_system_overview](../../assets/an386-system-overview.png)

The parts I was focused on here are the Cortex-M4 and the CMSDK ABP Subsystem, within the gray CMSDK system block. The CMSDK SBP Subsystem has the 5 UART TX/RX interfaces which I communicate with the M4's System interface on in this program.

In particular, I'm using four ABP UART memory mappings: DATA, STATE, CTRL, and BAUDDIV. Table 4-7, in section 4.3.1 in the Cortex-M System Design Kit shows their bit mappings:

![Table-4-7-ABP--UART-memory-map](../../assets/Table-4-7-ABP--UART-memory-map.png)

Each of their bit positions for their flags, in the Description column, are what I was able to achieve main.cpp functionality with: We'll get into it below. 

Each of their register mappings are defiened in the Base Offset column shown in Table 4-7. These are the register mappings in UART0's address space:

```cpp
/*Mapping the registers to their addresses. their sizes are defined by Table 4-7 APB (UART memory map) in the TRM. */ 
static volatile unsigned &UART0_DATA = *reinterpret_cast<unsigned *>(0x40004000 + 0x0);      // DATA
static volatile unsigned &UART0_STATE = *reinterpret_cast<unsigned *>(0x40004000 + 0x004);    // STATE
static volatile unsigned &UART0_CTRL = *reinterpret_cast<unsigned *>(0x40004000 + 0x008);   // CTRL
static volatile unsigned &UART0_BAUDDIV = *reinterpret_cast<unsigned *>(0x40004000 + 0x010);   // the baud's N-divider.
```

For those of you as unfamiliar with C++ as I was going into this, here's a breakdown of the syntax:
- `static` prevents multiple instances of its declaration from being created in files which call it. There's only one hardware-defined UART0_DATA register space, for instance, and multiple functions calling it can alter it for disparate function calls, as well as cause race conditions & potential crashes.
- `unsigned` means the data's largest bit does *not* indicate whether it's positive or negative. [ChipVerify](https://chipverify.com/digital-fundamentals/signed-unsigned-binary) breaks this down in effective detail by showing the binary differences for each.
- `&` is the [address-of operator](https://en.cppreference.com/cpp/language/operator_member_access), which makes a pointer and assigns it to the UART0_... register, in effect mapping the register declaration. 
- `*reinterpret_cast` effectively converts a raw int memory address into a typed hardware pointer while dereferencing it to allow I/O to that register. It basically tells the program to treat `0x40004000` as a memory address, not an integer.
- `<unsigned *>` defines an `int*` pointer (to an unsigned integer). It's pointing the reinterpretation to the UART0 memory address. 
- `0x40004000` is UART0's base address, defined in the ABP UUART Memory Map, above.
- The `0x0`, `0x004`, `0x008`, and `0x010` are simply the ARM architecture-specific base offsets defined in table 4-7 of the Cortex-M series design. These being added to the UART0 base memory address creates the address mappings for these registers.

the register mappings complete, I was able to move on to the program logic, below.

```cpp
/* the actual message we want to send over UART*/
static const char message[] = "Hello World!\r\n";

/* where the registers are used.*/
void main_app() {
    UART0_BAUDDIV =  0xFF;      // TRM minimum is 16
    UART0_CTRL = 0x01;          // Set the bit-flag for enabling TX (bit 0 flipped to 1,table 4-7 in the TRM) 

    for (const char *p = message; *p != '\0'; ++p) {
        /* actual loop for control; waiting until the TX buffer has room.  */
        while (UART0_STATE & 0x1) { // while STATE & its TX_buffer_full bit:
            // intentioonally blank
        };
    
        UART0_DATA = *p; // 8 bits wide - start with first letter of "Hello World!"
    }
    while(true){} // lil cute tiny while loop 
}
```

I declared the message to be sent itself as an array of characters. [`static`](https://en.cppreference.com/cpp/language/static) in this sense (ouside of any declared classes) means that other .cpp files which link to main.cpp cannot see it. `const` [qualifies the type of the variable being declared](https://en.cppreference.com/c/language/const), stating that it may be used in read-only memory by the compiler. 

**main_app** houses the logic for passing the message array through the UART0 registers, as well as its edge cases.

`UART0_BAUDDIV`'s `0xFF` is simply a value I chose according to the APB UART memory map, wherein it must be at least 16 - here I chose 255. The same table also shows `UART0_CTRL`'s bit mappings: In this case, I flipped the "TX enable" bit to allow the UARRT0 interface to trasnmit the message from the ABP UART intrface itself. 

`for (const char *p = message; *p != '\0'; ++p)` defines the loop which declares a pointer `*p` to the `message` char array, ends it at `message`'s `\0`. This is something I haven't mentioned yet: `messsage` is actually a *string literal*, a specific type of char array, as denoted by its declaration. Every string literal automatically has `\0` (in ASCII) appended to it to denote its termination. My loop takes advantage of that. More can be read about where i'ts stored and how to interact with it in the [cppreference documentation](https://en.cppreference.com/cpp/language/string_literal). The last bit, `++p`, simply iterates through the char array, calling its logic on each char. 

The nest while loop allows the char passing through as long as `UART_STATE`'s 0x1 (TX_buffer_full) bit is flipped. In other words, while the TX buffer (8 bits, defiend in _) has a character in it, execute. when the `while` loop fails (TX_buffer_full not flipped anymore), it terminates; the `for` terminates when `\0` is passed through. `UART0_DATA = *p` simply asssigns the `UART0_DATA` register space to the pointer `*p`. This points the `for` loop at the `DATA` register space in its first iteration.

The `while (true){}` empty loop at the bottom keeps the main_app() from returning. There's nothing to return to on bare metal, which I'm simulating here - this means that it would simply terminate if not for this line.


### Linker Script
I made heavy use of the baremetal/ld/\*.ld scripts here, with modifications only in the stm32f031x6.ld file. I renamed it to an386.ld, per the AN386 board we are emulating here, and edited that file per board-specific changes:
```
MEMORY {
    FLASH(rx) : ORIGIN = 0x00000000, LENGTH = 64K
    SRAM(rwx) : ORIGIN = 0x20000000, LENGTH = 4K
}

INCLUDE "ld/_flash.ld"
INCLUDE "ld/_sram.ld"
```
The changes here include the `ORIGIN` of `FLASH` to `0x00000000`, since the ARM Cortex-M4 SMM on V2M-MPS2 manual, section 3.1 (the memory map) shows that its addressing start at 0x0. I also altered `FLASH`'s `LENGTH` to `64K`. This is specified in table 3.1 of the same document, shown below:

![ZBTSRAM1 64-bit flash memory image](../../assets/ZBTSRAM1.png)

_flash.ld and _sram.ld remained the same.



### Other General Sources
ARM cortex-M C++ scripting & programming:

- https://www.intel.com/content/www/us/en/developer/articles/code-sample/create-a-cpp-persistent-memory-hello-world-program-using-libpmemobj.html

- https://www.five-embeddev.com/articles/2021/04/30/riscv-and-modern-c++-part1-2/ 

    This Bare-Metal C++ guide is phenomenal:
- https://arobenko.github.io/bare_metal_cpp/ 
- https://github.com/arobenko/bare_metal_cpp_src 

- https://github.com/cortexm/baremetal/tree/master

- https://github.com/vpetrigo/arm-cmake-toolchains/tree/master 

ARM documentation for Cortem-M4 & Cortex-M55:

M4 processor memory model: 
- https://support.arm.com/documentation/100166/0001/Programmers-Model/Processor-memory-model 

M55 proocessor memory model:
- https://support.arm.com/documentation/101051/0100/Memory-model/Memory-map?lang=en 

ARM instruction set:
- https://iitd-plos.github.io/col718/ref/arm-instructionset.pdf