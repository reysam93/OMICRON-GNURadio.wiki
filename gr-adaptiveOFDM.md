# Time Adaptive transceiver
## What is this?
This code implements an IEEE 802.11 standard transceiver based on OFDM for in point to point transmissions capable of automatically selecting the desired MCS based on the current channel state. For being able to select the best MCS possible the transmitter needs to know the channel state. This is achieve by estimating the minimum SNR of every message that the transceiver receives and assuming that the **channel is symmetric**. Knowing the SNR, the modulation used will be the one which maximise the espectral efficiency while assuring a packet error rate (PER) less than a 10%.

However, the channel estimation will only be valid for a short period of time in which the channel module will stay the same. This period of time is known as the **coherence time**, and it is necessary to periodically estimate the estate of the channel, at least every coherence time, adapting the MCS to its variations. For this reason, the transmission of ACKs has been implemented. Any time the receiver receives a MAC Data frame, it will send an ACK message to the transmitter in BPSK 1/2, so the transmitter will be able to update the channel estate, modifying the MCS if necessary.

A demonstration of this transceiver is available [here](https://www.youtube.com/watch?v=9H-iOsDXLic).

## Installation
For manually installing this module it is necessary to [install the dependencies](https://github.com/reysam93/OMICRON-GNURadio/wiki#manual-installation-and-dependencies) first. After that, it is posible to install it by executing te following commands, assuming that you are in the root directory of this repository:
```
cd gr-adaptiveOFDM/
sudo make clean-build
```

## Blocks
### WiFi MAC / Parse MAC
This is a hierarchical block which process packages at MAC level, following the instructions defined on the 802.11 standard. It receives data from higher levels such as the application level, and use it for creating MAC Data packages which are send to the physical (PHY) level, along with the MCS that should be used. It also receives packages from the PHY level. In this case, it reads the headers, interpret the type of message that has been received, and print a summary of its contend if needed. 

Ports:
  * **app in**: asynchronous input port for receiving messages with data that needs to be prepared and transmitted. 
  * **phy in**: asynchronous input port where messages from the PHY level are received.
  * **app out**: asynchronous output port where the content of MAC Data frames is send.
  * **phy out**: asynchronous output port for send MAC frames to the PHY level so they can be transmitted.
  * **per**: asynchronous port which communicate the estimated PER of the communication so it can be monitored in real time.
  * **frame data**: output port which send the summarised information about each received Data frame, such as the SNR or the MCS used.

Parameters:
  * **SRC MAC**: MAC address for the transceiver. It will be used for the source address field of the MAC frames. If a frame is received which destiny address is different to this source address, the frame will be ignored.
  * **DST MAC**: MAC address of the receiver. It will be used for the destiny address field of the MAC frames.
  * **BSS MAC**: MAC address of the Basic Service Set (BSS). Currently not used.
  * **Debug**: boolean value indicating if the block should print debug information, such as the summary of the received MAC frames.
  * **Tx Packets File**: path for a file where the number of transmitted packets will be written. It is used only for measuring the communication performance. If left to "", no file will be created.
  * **Rx Packets File**: path for a file where the number of received packets will be written. It is used only for measuring the communication performance. If left to "", no file will be created.


### WiFi MAC
The purpose of this block is to process the MAC messages so they can be transmitted. It is one of the blocks that compose the WiFi MAC / Parse MAC hierarchical block and **it should not be used as an independent block**, outside the WiFi MAC / Parse MAC block.  

### WiFi Parse MAC
The purpose of this block is to process received MAC messages . It is one of the blocks that compose the WiFi MAC / Parse MAC hierarchical block and **it should not be used as an independent block**, outside the WiFi MAC / Parse MAC block. 

### WiFi PHY Hier
A hierarchical block which, also following the instructions of the 802.11 standard, takes care of the PHY level processing of frames, both for received and transmitted messages. When receiving a frame from the MAC level, it prepares the message by scrambling it, adding convolutional encoding along with a puncturing pattern for controlling the redundancy, and introducing it into an interleaver. Then, after adding the PHY header the OFDM symbols are generated and the message is ready to be send. In a similar way, it detects when a new frame has arrive, corrects the channel effects and, after reading the PHY header undo the all the preparations explained before, so at the end, the MAC frame is ready to be read.

Ports:
* **mac_in**: asynchronous port for receiving MAC frames which will be prepared for their transmission.
* **samp_in**: synchronous port where the complex samples received by the antenna are processed. New messages are received and detected in this port.
* **mac_out**: output port where MAC frames that have been received and processed are send.
* **samp_out**: output port where the data ready to be transmitted is send as complex numbers.
* **carrier**: this output port is meant for debug and monitoring. The received symbols inside the OFDM subcarriers are send to this port as asynchronous messages so they can be plotted.

Parameters:
* **bandwidth**: represent the bandwidth of the OFDM symbol. The supported options are 5 MHz, 10 MHz, and 20 MHz, as defined in the 802.11 standard.  
* **chan_est**: indicates the algorithm that will be used to estimate the channel state and how has the received messages modified by this channel. The value should be an integer, and the different options are:

  * LS:   0
  * LMS:  1
  * COMB: 2
  * STA:  3

* **debug_encoding**: boolean value meant for debugging. It indicates if the transceiver should use the decided MCS based on the SNR, or a fixed value choose at the start of the execution, indicated on the _encoding_ parameter.
* **delay_file**: path for a file where the delay between received frames will be written. It is used only for measuring the communication performance. If left to "", no file will be created.
* **encoding**: this integer value represent the fixed encoding that will be used if the _debug_encoding_ is set to true. The posible options, and the associated MCS are shown in the following table:

  | MCS | Integer Value | Spectral Efficiency |
  | --- | ------------- | ------------------- |
  | BPSK 1/2 | 0 | 0.5 |
  | BPSK 3/4 | 1 | 0.75 |
  | QPSK 1/2 | 2 | 1 |
  | QPSK 3/4 | 3 | 1.5 |
  | 16-QAM 1/2 | 4 | 2 |
  | 16-QAM 3/4 | 5 | 3 |
  | 64-QAM 2/3 | 6 | 4 |
  | 64-QAM 3/4 | 7 | 4.5 |

* **frequency**: this parameter represents the carrier frequency in which the receiver antenna will be listening. It will be used for correcting the channel's effects over the received messages and it should be the same as the actual carrier frequency used on the transmission.
* **sensitivity**: it represents the threshold for deciding if a new frame has been received. Its value must belong to the interval [0, 1], as it will be compared with the autocorrelation of the received signal, and it is not recommended to modifying it.  
* **tx_enc**: path for a file where the encoding used for transmitting messages will be written. It is used only for measuring the communication performance. If left to "", no file will be created.

### Write Frame Data
The purpose of this block is summarise and write information about the communication process for measuring its performance. For every received frame, this block receives one asynchronous message from the **WiFi MAC / Parse MAC** block containing information about about each frame, so this block can process it and save it into the specified files.
Ports:
* **frame data**: input port where messages with the desired information is received. 

Parameters:
* **SNR File**: path for the file where the estimated channel SNR is saved. If left to "", no file will be created.
* **SNR var File**: path for the file where the maximum and minimum estimated channel SNR is saved, so the SNR variance may be known. If left to "", no file will be created.
* **Encoding File**: path for the file where the MCS used by the received messages is saved. If left to "", no file will be created.
* **Frame Delay File**: path for the file where the frame delay is saved. If left to "", no file will be created.
* **Debug**: if set to True this block will write on the console the same information that it writes on the specified files.

## Example files
There are some examples inside the **example** folder of this module. This are _.grc_files which have to be opened with GNU Radio Companion (GRC) and they allow to directly check how all this code work and play with it. The different files are:
* _wifi_time_adap_phy_hier.grc_: actually, this file is not an example but the definition of the **WiFi PHY Hier** block of this module. This is a hierarchical block implemented with GRC, and for doing any change to this block this file should be modified, executed and GRC restarted, for the changes to take effect. Moreover, if this hierarchical block is missing but the other contents of the modules are installed, you may need to executed the previous step, as its installation is not automatically done with older GRC versions.

* _files_loopback.grc_: this file offer a transceiver and a simulated channel for trying the time adaptive transceiver. The transceiver will send messages to himself over a simulated channel, so the source MAC address and the destiny MAC address of the block **WiFi MAC / Parse MAC** should be the same for it to work. Otherwise, it will ignore all the received messages, as destiny fiel of the received MAC frames will not match with its own address. It is possible to change the frequency selectivity of the channel by modifying the taps parameter of the *Channel Model* block.

* _wifi_transceiver.grc_: this example provides a real transceiver ready to be used. For communicating with another transceiver it just need to correctly configure its MAC address, so the destiny address of transceiver one match the source address of transceiver 2, and the source address of transceiver one match with the destiny address of the second. A USRB for each transceiver will be needed for the communication to take place.
