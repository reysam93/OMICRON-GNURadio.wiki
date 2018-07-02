# Frequency Adaptive transceiver
## What is this?
This transceiver goes one step further than the time adaptive transceiver, taking into account not only the temporal variations, but also the frequency variations of the wireless channel. This means that different subcarriers may present different modulations if their SNR is sufficiently different. This is an important step, because due to the wireless channels being double selective channels, it is essential  to adapt the MCS to both temporal and frequency variations for maximising the espectral efficiency of the whole communication process. However, even if the main goal is to achieve a higher rate, the maximum PER is still fixed to the 10%, assuring that the delay due to loosing package will not be excessive. 

For implementing this feature, the OFDM symbols have been divided in 4 resource blocks (RB), each of them composed of 12 subcarriers. This way, the minimum SNR of the different RB is estimated, and it is posible to select different modulations for the different RB if necessary. However, while each of the RB may have a different modulation, to choose between BPSK, QPSK, 16-QAM and 64-QAM, the whole OFDM symbol must have the same puncturing pattern, which still can be a puncturing pattern of 1/2, 2/3 or 3/4 of redundancy.

Despite the fact that this double adaptive transceiver achieve a higher espectral efficiency than the previous version (the time adaptive transceiver), it has the counterpart that **it is not standard compliant**, at we have had to change the PHY header for indicating the MCS of the different RB and the puncturing of the whole frame. 

[Add example??]

## Installation
It is also posible to manually installing this module, without installing the other modules of this repository. For doing so it is necessary to install the dependencies first. After that, it is posible to install it by executing te following commands, assuming that you are in the root directory of this repository:

```
cd gr-frequencyAdaptiveOFDM/
sudo make clean-build
```

## Blocks
Despite the fact that almost all of the blocks of this module have being modified for including this new feature, when comparing them with the blocks of the gr-adaptiveOFDM most of them looks exactly the same, using the same ports and parameters for configuring them. This is because we wanted that both modules could be used in the same way, making mor easier comparing them. For this reason, in this section will only explain the blocks which have any difference in its usage, while the rest of the block will only have a link to its wiki page inside the time adaptive transceiver module.

## Example files
