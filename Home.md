# OMICRON-GNURadio
This repository contains the work done by the Communications and Signal Theory department (TSC) of the university King Juan Carlos (URJC), inside the project [OMICRON](http://tsc.urjc.es/wikiOMICRON/index.php/Project_OMICRON), funded by the Spanish Ministerio de Economía y Competitividad.

## General description
The aim of this work is to develop a real Wi-Fi transceiver based on Orthogonal Frequency Division Multiplexing (OFDM) which is capable of **adapting the Modulation and Coding Scheme (MCS)** to the wireless channel variations, both in time and frequency domains. Therefore, an standard 802.11 transceiver has been used as basis, for implementing these features. 

Wireless channels typically present mobility and multipath, two characteristics which make necessary using an statistical approach for modelling them. In addition, because of this properties, wireless channels are known as **doubly selective channels**, presenting time and frequency selectivity. Therefore, the features implemented in this repository achieve an improvement of the espectral efficiency of the transceivers, as they are capable of recognise the variations on the channel's module and adapt the MCS to maximise the rate.

For doing so, the transceivers have been developed using the Software Defined Radio (SDR) technology, using the [USRP B210](https://www.ettus.com/product/details/UB210-KIT) as radio interface, and [GNU Radio](https://www.gnuradio.org/) for programming its behaviour.