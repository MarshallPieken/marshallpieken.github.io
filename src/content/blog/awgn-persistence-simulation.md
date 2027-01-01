---
title: 'AWGN-Persistent Jamming Simulation'
description: 'Emulatiing Communications Through AWGN Jamming in GNURadio'
pubDate: '31 December 2026'
heroImage: '../../assets/AWGN-persistence-out.png'
---


# The Goal
Recently there was a paper published for a protocol called '[NoisyCode: A Lightweight Binary Protocol for Communication Under Full-Band Jamming](https://cri-lab.net/papers/2026-noisycode-a-lightweight-binary-protocol-for-communication-un/paper.pdf)', by Ibrahim & Pietro undee the King Abdullah University of Science and Technology in Saudi Arabia. I came across this and decicided to take a crack at its simulation in GNURadio. You'll see some of the results in hte screenshot below.

## Theory behind it
In essence, a '1' is encoded as any deterministic waveform, while a '0' is encoded as gaussian noise. Ibrhahim & Pietro describe the protocol as taking advantage of a well-known property in RF engineering: When messages are received over the air and then averaged, any zero-mean, uncorrelated interference diminishes while coherent waveforms are preserved. This is what we will base our methds upon. 

Ensemble averaging works by figuring out whether there is a signal alongside the noise by acquiring a moving average of symbols. All devices who could be at risk of the AWGN then are listening for this protocol to be able to switch to it, perform a handshake, and then communicate over it.

## Software Implementation
I was able to use GNURadio to compelete a working sinulation of this jamming-persistent procotol. I found an effective method for demonstrating this to be two number sliders, one being a session average and another being a moveing average, with a histogram of the percent bit error rate from the receiver being displayed in real-time, based off the same moving average. In the GIF below, the terminal standout on the right acts as the receiver's printout, to show how the repeated (ASCII) message is altered from varying bit error rates. Throughout it, I alter the simulated jammer's amplitude in decibels, while keeping all other factors steady - notice simulated transmitter's frequency maintains a steady 0.5 dB. These debibel values are arbitrary, as I was testing for how much stronger the jammer's amplitude is over the transmitter's before the BER starts dropping.

![Jammed RF BER Simulation](../../assets/AWGN-BER-2026-12-31-12-24.gif)

The relatively gradual changes over time are a result of both the self-correcting voltage-controlled oscillated I've programmed with GNU Radio, as well as a self-correcting symbol synchronization block.

Pre-normalization, the noise floor is effectively all of what the receiver sees (at the bottom). After the normalization through ensemble averaging, the receiver is experiencing very clear amplitude modulation in the time domain. After some more processing in the form of converting from complex data to magnitude, binary output is produced, shown in the top diagram. I then apply a bit slicer to find the 1's and 0's of my transmission. 

### Testing Results
As fun as it is to mess around with the receiver's BER in real-time simulationm, I also needed to perform boring, standardized tests on it to assess my simulated system's persistence under jamming. I also performed this with the BER, and the results are in the table below. These are benchmarked off a single transmitter amplitude, with altering jammer amplitudes. Below are the results: each jammer amplitude was tested for two minutes per run.

| TX Amplitude | Jammer Amplitude | TX/Jammer Amps | BER (%) Average |
| --- | --- | --- | --- |
| 0.5 | 1.0 | 2 | 0 |
| 0.5 | 2.0 | 4 | 0 |
| 0.5 | 3.0 | 6 | 0 |
| 0.5 | 4.0 | 8 | 0 |
| 0.5 | 5.0 | 10 | 0.253 |
| 0.5 | 5.5 | 11 | 0.863 |
| 0.5 | 6.0 | 12 | 1.933 |
| 0.5 | 6.5 | 13 | 3.414 |

In my testing, I was able to maintain a 10e-6 bit error rate until the jammer raised above 4.0 dB, or 8 times higher than the transmitter's amplitude. In other words, was able to maintain below a 10e-6 BER when the jammer's noise is *eight times higher than the transmitter's*. 

By contrast, Long Range (LoRA) radio communications, also known for its persistence in RF-heavy environments, persists more under AWGN jamming techniques, per its specifications. In light of this, I found methods of tweaking my own simulations, particularly in the receiver's software-programmed architecture, to surpass LoRa communications. These included some things we see in effectively every receiver architecture nowadays:
- Bit error correction
- Phase-Aligned Averaging
- Longer bits for easier synchronization and persistence

This was only after attempting to correct my AGC and symbol synchronization PLL's timing, to very minor avail: I found I was able to recude the average 2-minute BER, with the jammer amplitude, from about 3.41% to about 3.33%.

I also edited the variables I adjust to be the ratio of amplitude between the jammer and the transmitter themselves, which effectively measures how robust the receiver's BER is. below is another GIF with the adjustments made, that shows a much better BER under jamming, despite a lower bitrate. Also of note is the roughly 30 seconds it takes for the receiver to lock onto the transmitter, which this is recorded after. There are effective ways of lowering this lock-on time as well. The gist is, even when the jammer is 22 times as powerful (in amplitude) as the intended transmitter, the receiver is able to lock on, acquire and decode the transmitted symbols. I made a few changes to the variables: Instead of measuring the finite amplitude levels of the transmitter and jammer, I simply measures the ratio of the jammer's amplitude to the transmitter's amplitude, which I was getting at in the first scenario. This methodology improvement is visible in the GIF below.

![More Robust AWGN-Persistent Reception](../../assets/AWGN-BER-2026-12-31-14-49.gif)

the receiver's BER jumps up a tad towards the end, but is nowhere near as weak as the initial tests. I'll add more test results as I dig further into it.

Given where a protocol like this could be employed, I decided to benchmark my testing against LoRa's Chirp Spread Spectrum results under AWGN jamming conditions, to determine if I really am making any improvements in the jamming-persistent transmissions space: It turns out that my method with an OOK channel  is resilient to jamming, but not as much as the LoRa SF12 sweep method for receiving CSS, measured also in terms of BER. More numbers on this to come with a future update as well. 

I can keep working in increasing my own method's BER, such as reducing the size of the 34-byte message in my simulated repeating transmission. A smaller message being sent, e.g., by a much more lightweight protocol, has fewer chances to experience flipped bits which would mean lower PER and higher reliability.

## Limitations
Thanks to the nature of ensemble averaging, these bits will take a much longer time to be processed by receiving machines, requiring a more lightweight implementation. The specs for a relatiely small header are detailed in my [other JamRF protocol post](https://marshallpieken.github.io/blog/jammed-protocol/), in which I start to detail some of its methods and considerations for implementation.

## Future Steps
I think effective benchmark testing against a software-simulated LoRa SF12 setup, so see whose protocol is more resilient in terms of BER, would help determine ensemble averaging's applicability in real adversarial situations. This can be done through sending the same-length message through two channels (my setup & a LoRa SF12 RX setup) in the future. If useful, I can then also bench test both systems in a closed loop, hardware-based system. 

My immediate next moves are to flesh out block diagrams for both the LoRa transmitter and receiver to be able to process these - which will be added into anther writeup. Thanks for reading!
