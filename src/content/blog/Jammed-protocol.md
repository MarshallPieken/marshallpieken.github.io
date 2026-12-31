---
title: 'Jammed Protocol Writeup '
description: 'Construction of a Protocol for Jammed Transceivers in a Dsitributed System'
pubDate: '9 Dec 2026'
heroImage: '../../assets/'
---

This writeup complements my jammed RF writeup, in which I demonstrate (in software) how ensemble averaging can be used to assure communications between two devices. In it, I use GNU Radio to emulate a basic transmitter as well as a receiver, with the channel between the two being AWGN-jammed: This basically means a very *loud* noise source appears on the frequency which they are communicating on, and assumes that they cannot search for other frequencies, thus removing the possibility of other workarounds. 

In order for both devices to transmit on this frequency, I also designed a basic protocol which devices can use to switch to jammed transmission mode. I have yet to implement it into code or firmware at this point. In essence, it required both devices to have a jammed-comms mode available, which they can both switch to and are constantly listening to. Thus, if they receive a transmission on that port from another known device that it's being jammed, it can then communicate with that device on the jammed-RF port instead. Packet header fields are below.

![Basic Protocol Procedure](../../assets/jammed_protocol_handshake.jpeg)

I dreq this up with a basic server-device communication sequence in which the device becomes jammed and notifies the server, though the function of the jammed devices, regardless of their communications, is agnostic to this protocol in particular.

## Header Fields
Below is the general construction of a jammed-RF frame.

| Field | Size | Purpose |
| --- | --- | --- |
| Preamble & Sync word | 16 | clock synchronization |
| Header Length | 1 | RX knows when to stop receiving |
| Destination | 1 | Intended receiver |
| Source | 1 | Transmitter identifying itself |
| Packet Type | 1 | Message purpose indication |
| Flags|  1  | Handshakes, comms session actions |
| Packet Number | 1 | Assuring integrity of message order |
| Data | 28 | Paylaod within the frame |
| CRC |  1 | Integrity assurance |

Note that the packet types and flags, for instance, have room allocated in their header fields for furhter implementations or system-specific implementations in the future.

### Packet Types & Flags
Both of these fields are used in conjunction with one another to indicate priorities and intentions of frames being transmitted. If you are familiar with the [CoAP (Constrained Application Protocol)](https://www.rfc-editor.org/info/rfc7252/) for IoT devices, these fields take on a similar, computationally heavier (more bits per transmission) structure. I also borrow from TCP header flags for my own flags I'm using in this protocol.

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