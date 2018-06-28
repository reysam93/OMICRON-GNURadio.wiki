# Time Adaptive transceiver
## What is this?
This code implements an IEEE 802.11 standard transceiver based on OFDM for in point to point transmissions capable of automatically selecting the desired MCS based on the current channel state. For being able to select the best MCS possible the transmitter....

The channel is estimated at the transmitter and the modulation and coding is selected according to the desired SNR, so when the module of the channel is low the transmitter will select a more robust modulation with a reduced rate. As wireless channels are time variant, different modulations will be used during transmission, using the highest rate possible while assuring a package error rate (PER) less than a 10%.

## Installation

## Blocks



For the channel state information at the transmitter (CSIT), a symmetric channel is assumed. Also, it is assumed that the noise power is the same in both ends of the communication. This way, every time a new WiFi frame is receive, its SNR is estimated, and it is used to select the modulation and the redundancy of the transmission. However, this estimation will only be used during a brief time, while the channel is considering to be the same, being this time the coherent time of the channel.

In the IEEE 802.11 standard, the same modulation must be used for all OFDM symbols inside a WiFi frame, and for all subcarriers inside a symbol. Taking this into account, the SNR used for selecting the modulation and coding is the minimum SNR among all the subcarriers instead of the mean SNR for assuring a more robust encoding.

Finally, for assuring that the channel estimation is updated frequently, the transmission of ACKs has also been implemented. Any time the receiver receives a WiFi data frame, it will send an ACK message to the transmitter in BPSK, so the transmitter will be able to adapt the modulation and coding used if the channel is different.