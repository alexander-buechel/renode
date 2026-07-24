<!-- Chapter: 1.0 Device Overview | pages 7-10 -->

**ENC424J600/624J600** 

## **1.0 DEVICE OVERVIEW** 

This document contains device-specific information for the following devices: 

- ENC424J600 

- ENC624J600 

The ENC424J600 and ENC624J600 are stand-alone, Fast Ethernet controllers with an industry standard Serial Peripheral Interface (SPI) or a flexible parallel interface. They are designed to serve as an Ethernet network interface for any microcontroller equipped with SPI or a standard parallel port. 

ENC424J600/624J600 devices meet all of the IEEE 802.3 specifications applicable to 10Base-T and 100Base-TX Ethernet, including many optional clauses, such as auto-negotiation. They incorporate a number of packet filtering schemes to limit incoming packets. They also provide an internal, 16-bit wide DMA for fast data throughput and support for hardware IP checksum calculations. 

For applications that require the security and authentication features of SSL, TLS and other protocols related to cryptography, a block of security engines is provided. The engines perform RSA, Diffie-Hellman, AES, MD5 and SHA-1 algorithm computations, allowing reduced code size, faster connection establishment and throughput, and reduced firmware development effort. 

Communication with the microcontroller is implemented via the SPI or parallel interface, with data rates ranging from 14 Mbit/s (SPI) to 160 Mbit/s (demultiplexed, 16-bit parallel interface). Dedicated pins are used for LED link and activity indication and for transmit/receive/DMA interrupts. 

A generous 24-Kbyte on-chip RAM buffer is available for TX and RX operations. It may also be used by the host microcontroller for general purpose storage. Communication protocols, such as TCP, can use this memory for saving data which may need to be retransmitted. 

For easy end product manufacturability, each ENC624J600 family device is preprogrammed with a unique nonvolatile MAC address. In most cases, this allows the end device to avoid a serialized programming step. 

The only functional difference between the ENC424J600 (44-pin) and ENC624J600 (64-pin) devices are the number of parallel interface options they support. These differences, along with a summary of their common features, are provided in Table 1-1. A general block diagram for the devices is shown in Figure 1-1. A list of the pin features, sorted by function, is presented in Table 1-2. 

**TABLE 1-1: DEVICE FEATURES FOR ENC424J600/624J600** 

|**Feature**|**ENC424J600**|**ENC624J600**|
|---|---|---|
|Pin Count|44|64|
|Ethernet OperatingSpeed|10/100 Mbps(auto-negotiat|e, auto-sense or manual)|
|Ethernet Duplex Modes|Half and Full(auto-neg|otiate and manual)|
|Ethernet Flow Control|Pause and Backpressur|e(auto and manual)|
|Buffer Memory (bytes)|24K(organized as|12K word x 16)|
|Internal Interrupt Sources|11(mappable to a single|external interrupt flag)|
|Serial Host Interface(SPI)|Yes|Yes|
|Parallel Host Interface:|||
|Operating modes|2|8|
|Muliplexed,<br>8-bit|Yes|Yes|
|16-bit|No|Yes|
|Demultiplexed, 8-bit|No|Yes|
|16-bit|No|Yes|
|Cryptographic Security Options:|||
|AES, 128/192/256-bit|Yes|Yes|
|MD5/SHA-1|Yes|Yes|
|Modular Exponentiation, 1024-bit|Yes|Yes|
|Receive Filter Options|Accept or reject packets with CRC m<br>or reject, Unicast, Not-Me Uni<br>Magic Packet™, Pattern|atch/mismatch, runt error collect<br>cast, Multicast, Broadcast,<br>Table and Hash Table|
|Packages|44-Pin TQFP, QFN|64-Pin TQFP|



DS39935C-page 5 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

**FIGURE 1-1: ENC424J600/624J600 BLOCK DIAGRAM** 



<!-- Start of picture text -->
I/O Bus Arbiter MAC<br>Interface Interface m3 RX Control<br>Logic<br>PHY<br>SO RX Filter TPOUT+<br>MII TX<br>CS/CS m0 DMA and Interface TPOUT-<br>m1<br>Checksum<br>SCK/AL<br>TPIN+<br>SI/RD/RW<br>Crypto Cores<br>RX<br>TPIN-<br>AD<15:0> (1)<br>TX Control<br>m2<br>A<14:0> (1) Logic<br>MIIM<br>WR/WRL/ Flow Control<br>EN/B0SEL (1) Interface RBIAS<br>Memory<br>B1SELWRH/ (1) Control SRAM Host Interface<br>Registers 24 Kbytes<br>PSPCFGx (1)<br>SPISEL<br>OSC1<br>25 MHz<br>Oscillator<br>OSC2<br>Control Logic Power-on PLL Voltage<br>Reset Regulator<br>INT LEDA LEDB CLKOUT VCAP<br>Note 1: A<14:0>, AD15, WRL/B0SEL, WRH/B1SEL and PSPCFG<4:1> are available on 64-pin devices only. PSPCFG0 is available on 44-pin<br>devices only.<br>SPI<br>Common<br>Parallel<br><!-- End of picture text -->

DS39935C-page 6 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

### **TABLE 1-2: ENC424J600/624J600 PINOUT DESCRIPTIONS** 

|**Pi N**|**Pin Nu**|**mber**|**Pi T**|**Input**|**Dii**|
|---|---|---|---|---|---|
|**n ame**|**44-Pin**|**64-Pin**|**n ype**|**Buffer**|**escrpton**|
|AD0|38|53|I/O|CMOS|PSP Multiplexed Address Input and/or Bidirectional<br>|
|AD1|39|54|I/O|CMOS|Data Bus|
|AD2|40|55|I/O|CMOS||
|AD3|41|56|I/O|CMOS||
|AD4|5|5|I/O|CMOS||
|AD5|6|6|I/O|CMOS||
|AD6|7|7|I/O|CMOS||
|AD7|8|8|I/O|CMOS||
|AD8|25|35|I/O|CMOS||
|AD9|26|36|I/O|CMOS||
|AD10|27|37|I/O|CMOS||
|AD11|28|38|I/O|CMOS||
|AD12|29|39|I/O|CMOS||
|AD13|30|40|I/O|CMOS||
|AD14|31|41|I/O|CMOS||
|AD15|—|42|I/O|CMOS||
|A0|—|57|I|CMOS|PSP Demultiplexed Address Input Bus|
|A1|—|58|I|CMOS||
|A2|—|59|I|CMOS||
|A3|—|60|I|CMOS||
|A4|—|61|I|CMOS||
|A5|—|9|I|CMOS||
|A6|—|10|I|CMOS||
|A7|—|11|I|CMOS||
|A8|—|12|I|CMOS||
|A9|—|13|I|CMOS||
|A10|—|19|I|CMOS||
|A11|—|20|I|CMOS||
|A12|—|43|I|CMOS||
|A13|—|44|I|CMOS||
|A14|—|45|I|CMOS||
|AL|37|52|I|CMOS|PSP Address Latch|
|B0SEL|—|50|I|CMOS|PSP Byte 0 Select|
|B1SEL|—|48|I|CMOS|PSP Byte 1 Select|
|CLKOUT|23|33|O|—|Programmable Clock Output for External Use|
|CS|34|49|I|CMOS|SPI ChipSelect(active-low)|
|CS|34|49|I|CMOS|PSP ChipSelect(active-high)|
|EN|35|50|I|CMOS|PSP R/W<br>Enable strobe|
|INT|24|34|O|—|Interrupt Output(active-low)|
|LEDA|10|15|O|—|Programmable Ethernet Status/ActivityLED|
|LEDB|9|14|O|—|Programmable Ethernet Status/ActivityLED|
|**Legend:**<br>I =|Input; O =|Output; P =|Power; CM|OS = CMO|S compatible input buffer; ANA = Analog level input/output|



DS39935C-page 7 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

**TABLE 1-2: ENC424J600/624J600 PINOUT DESCRIPTIONS (CONTINUED)** 

|**Pin Name**|**Pin N**|**umber**|**Pin Type**|**Input**|**Description**|
|---|---|---|---|---|---|
||**44-Pin**|**64-Pin**||**Buffer**||
|OSC1|3|3|I|ANA|25 MHz Crystal Oscillator/Clock Input|
|OSC2|2|2|O|—|25 MHz Crystal Oscillator Output|
|PSPCFG0|32|—|I|CMOS|PSP Mode Select 0|
|PSPCFG1|—|45|I|CMOS|PSP Mode Select 1|
|PSPCFG2|—|17|I|CMOS|PSP Mode Select 2|
|PSPCFG3|—|18|I|CMOS|PSP Mode Select 3|
|PSPCFG4|—|52|I|CMOS|PSP Mode Select 4|
|RBIAS|11|16|I|ANA|PHY Bias(external resistor)Connection|
|RD|36|51|I|CMOS|PSP Read Strobe|
|RW|36|51|I|CMOS|PSP Combined Read/Write<br>Signal|
|SCK|37|52|I|CMOS|SPI Serial Clock Input|
|SI|36|51|I|CMOS|SPI Serial Data Input(from Master)|
|SO|35|50|O|—|SPI Serial Data Out(to Master)|
|SPISEL|24|34|I|CMOS|SPI/PSP Interface Select|
|TPIN-|17|27|I|ANA|Differential Ethernet Receive Minus Signal Input|
|TPIN+|16|26|I|ANA|Differential Ethernet Receive Plus Signal Input|
|TPOUT-|21|31|O|—|Differential Ethernet Transmit Minus Signal Output|
|TPOUT+|20|30|O|—|Differential Ethernet Transmit Plus Signal Output|
|VCAP|43|63|P|—|Regulator External Capacitor connection|
|VDD|44|21, 47,<br>64|P|—|Positive 3.3V Power Supply for Digital Logic|
|VDDOSC|4|4|P|—|Positive 3.3V Power Supplyfor 25 MHz Oscillator|
|VDDPLL|12|22|P|—|Positive 3.3V Power Supplyfor PHY PLL Circuitry|
|VDDRX|15|25|P|—|Positive 3.3V Power Supplyfor PHY RX Circuitry|
|VDDTX|18|28|P|—|Positive 3.3V Power Supplyfor PHY TX Circuitry|
|VSS|33, 42|46, 62|P|—|Ground Reference for Digital Logic|
|VSSOSC|1|1|P|—|Ground Reference for 25 MHz Oscillator|
|VSSPLL|13|23|P|—|Ground Reference for PHY PLL Circuitry|
|VSSRX|14|24|P|—|Ground Reference for PHY RX Circuitry|
|VSSTX|19, 22|29, 32|P|—|Ground Reference for PHY TX Circuitry|
|WR|35|50|I|CMOS|PSP Write Strobe|
|WRH|—|48|I|CMOS|PSP Write High Strobe|
|WRL|—|50|I|CMOS|PSP Write Low Strobe|



**Legend:** I = Input; O = Output; P = Power; CMOS = CMOS compatible input buffer; ANA = Analog level input/output 

DS39935C-page 8 

 2010 Microchip Technology Inc. 

