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
* **WiFi MAC / Parse MAC**: this is a hierarchical block which process packages at MAC level, following the instructions defined on the 802.11 standard. It receives data from higher levels such as the application level, and use it for creat MAC Data packages which are send to the physical (PHY) level, along with the MCS that should be used. It also receives packages from the PHY level. In this case, it reads the headers, interpret the type of message that has been received, and print a summary of its contend if needed. 

  * Ports:
    * _app in_: asynchronous input port for receiving messages with data that needs to be prepared and transmitted. 
    * _phy in_: asynchronous input port where messages from the PHY level are received.
    * _app out_: asynchronous output port where the content of MAC Data frames is send.
    * _phy out_: asynchronous output port for send MAC frames to the PHY level so they can be transmitted.
    * _per_: asynchronous port which communicate the estimated PER of the communication so it can be monitored in real time.
    * _frame data_: output port which send the summarised information about each received Data frame, such as the SNR or the MCS used.

  * Parameters:
    * _SRC MAC_: MAC address for the transceiver. It will be used for the source address field of the MAC frames.
    * _DST MAC_: MAC address of the receiver. It will be used for the destiny address field of the MAC frames.
    * _BSS MAC_: MAC address of the Basic Service Set (BSS). Currently not used.
    * _Debug_: boolean value indicating if the block should print debug information, such as the summary of the received MAC frames.
    * _Tx Packets File_: path for a file where the number of transmitted packets will be written. It is used only for measuring the communication performance. If left to "", no file will be created.
    * _Rx Packets File_: path for a file where the number of received packets will be written. It is used only for measuring the communication performance. If left to "", no file will be created.


* **WiFi PHY Hier**:

## Example files