---
title: 'JamRF - My Own Protocol for AWGN Jamming Persistence'
description: 'Construction of a Protocol for Jammed Transceivers in a Dsitributed System'
pubDate: '31 Dec 2026'
heroImage: '../../assets/jammed_protocol_handshake.jpeg'
---

This writeup complements my jammed RF writeup and is a *work in progress*. In the other writeup, I demonstrate (in software) how ensemble averaging can be used to assure communications between two devices. In it, I use GNU Radio to emulate a basic transmitter as well as a receiver, with the channel between the two being AWGN-jammed: This basically means a very *loud* noise source appears on the frequency which they are communicating on, and assumes that they cannot search for other frequencies, thus removing the possibility of other workarounds. 

In order for both devices to transmit on this frequency, I also designed a basic protocol, dubbed JamRF, which devices can use to switch to jammed transmission mode. I have yet to implement it into code or firmware at this point. In essence, it required both devices to have a jammed-comms mode available, which they can both switch to and are constantly listening to. Thus, if they receive a transmission on that port from another known device that it's being jammed, it can then communicate with that device on the jammed-RF port instead. Packet header fields are below.

![Basic Protocol Procedure](../../assets/jammed_protocol_handshake.jpeg)

The steps, without questionable handwriting:
1) Device notifies of jamming
2) Server switches to jammed protocol
3) Server ACKs (acknowledges) comms over jammed protocol to other device
4) commands, control, and data telemetry transmissions resume. 

In essence, upon detecting that its has become jammed, a device switches to this protocol and sends out a JAM packet with the SYN flag flipped. This then triggers the receiving device, specified by the destination, to then receive and transmit via this protocol with the jammed device. Since this effectively works as a frame for other protocols, this can simply be wrapped as a frame around other telemetry for devices to communicate.

Though I drew this up with a basic server-device communication sequence in which the device becomes jammed and notifies the server, though the function of the jammed devices, regardless of their communications, is agnostic to this protocol in particular.

*Each of the more technical sections below will be fleshed out more as I keep building out this procotol and its potential implementations.*

## Header Fields
Below is the general construction of a jammed-RF frame. Including the preamble, sync word, and payload data, it's 138 bits long. I may work on researching other lightweight protocols to find ways of shortening this as well. In the meantime, below is what I dreamed up.

| Field | Size (in bits) | Purpose |
| --- | --- | --- |
| Preamble & Sync word | 32 | clock synchronization; message start |
| Destination | 4 | Intended receiver |
| Source | 4 | Transmitter identifying itself |
| Packet Type & Flags | 8 | Message purpose indication & session actions |
| Packet Number | 32 | Assuring integrity of message order |
| Payload | 32 | Payload within the frame |
| Authentication Tag | 32 | Integrity assurance |

Note that the packet types and flags, for instance, have room allocated in their header fields for furhter implementations or system-specific implementations in the future.

### Packet Types & Flags
Both of these fields are used in conjunction with one another to indicate priorities and intentions of frames being transmitted. If you are familiar with the [CoAP (Constrained Application Protocol)](https://www.rfc-editor.org/info/rfc7252/) for IoT devices, these fields take on a similar, computationally heavier (more bits per transmission) structure. I also borrow from TCP header flags for my own flags I'm using in this protocol. Each of these sections takes a hex nibble (4 bits), leaving room for one more frame type and flag to be defined in the future, or for specific systems.

**Frame Types**
| Type | Purpose | Ok if dropped? |  
| --- | --- | --- |
| JAM | Jammed handshake | No |
| CMD | Sending/Receiving C2 commands | No |
| DATA | Carrying telemetry or other metadata | Yes |

**Flags**
| Flag | Purpose |
| --- | --- |
| SYN | Synchronization request in handshake |
| ACK | Acknowledgement in handshake |
| RST | Reset connection or session |

As is demonstrated in the whiteboraded handshake above, these are combined with one another to create various combinations of messages.

If a no-drop packet is dropped five times in a row, a connection reset must be issued. JAM handshakes also occur not only upon switching communication modes, but also at regular periodic intervals for communciations assurance.

## Security Considerations
Encryption can be achieved in a lightweight sense through the use of pre-shared keys on each device in the distributed system of concern, which device administrators would have to rotate & test periodically. There are also a number of encryption protocols to consider here, including DMR's stream or block cipher with an output feedback mode, or a diffie-hellman key exchange can theoretically work as well, pending system link budgeting and timing requirements. System-native encryption can take place within the frame as well, leaving the JamRF frame unencrypted.

Other offensive-based questions include spoofing and replay attacks - the packet number is effectively a weak mitigation to blind mid-data transfer replay attacks, while an authentication tag can effectively prevent the victim's PLL from locking on to an adversary's garbage transmission upon reception.

## Furhter Improvements
First off is fleshing out the internal structure for JamRF's Authentication Tag feature. I also need to pick a lightweight yet robust encryption method for the protocol.

More requirements will also be identified as the protocol goes into implementation on a testbed of my making, which I can then leverage to test various offensive methods against it and determine how to make it more resilient in adversarial environments.