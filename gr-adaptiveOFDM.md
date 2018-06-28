# Time Adaptive transceiver
## What is this?
This code implements an IEEE 802.11 standard transceiver based on OFDM for in point to point transmissions capable of automatically selecting the desired MCS based on the current channel state. For being able to select the best MCS possible the transmitter needs to know the channel state. This is achieve by estimating the minimum SNR of every message that the transceiver receives and assuming that the **channel is symmetric**. Knowing the SNR, the modulation used will be the one which maximise the espectral efficiency while assuring a packet error rate (PER) less than a 10%.

However, the channel estimation will only be valid for a short period of time in which the channel module will stay the same. This period of time is known as the **coherence time**, and it is necessary to periodically estimate the estate of the channel, at least every coherence time, adapting the MCS to its variations. For this reason, the transmission of ACKs has been implemented. Any time the receiver receives a MAC Data frame, it will send an ACK message to the transmitter in BPSK 1/2, so the transmitter will be able to update the channel estate, modifying the MCS if necessary.

TODO: Add a video example


## Installation
For manually installing this module it is necessary to [install the dependencies](https://github.com/reysam93/OMICRON-GNURadio/wiki#manual-installation-and-dependencies) first. After that, it is posible to install it by executing te following commands, assuming that you are in the root directory of this repository:
```
cd gr-adaptiveOFDM/
sudo make clean-build
```

## Blocks
* **WiFi MAC / Parse MAC**: this block implements the 802.11 MAC processing. 
   * EJEMPLO!
* **WiFi PHY Hier**:

## Example files