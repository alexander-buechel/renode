<!-- Chapter: Pin Diagrams | pages 1-4 -->



# **ENC424J600/624J600 Data Sheet** 

Stand-Alone 10/100 Ethernet Controller with SPI or Parallel Interface 

DS39935C 

 2010 Microchip Technology Inc. 

##### **Note the following details of the code protection feature on Microchip devices:** 

- Microchip products meet the specification contained in their particular Microchip Data Sheet. 

- Microchip believes that its family of products is one of the most secure families of its kind on the market today, when used in the intended manner and under normal conditions. 

- There are dishonest and possibly illegal methods used to breach the code protection feature. All of these methods, to our knowledge, require using the Microchip products in a manner outside the operating specifications contained in Microchip’s Data Sheets. Most likely, the person doing so is engaged in theft of intellectual property. 

- Microchip is willing to work with the customer who is concerned about the integrity of their code. 

- Neither Microchip nor any other semiconductor manufacturer can guarantee the security of their code. Code protection does not mean that we are guaranteeing the product as “unbreakable.” 

Code protection is constantly evolving. We at Microchip are committed to continuously improving the code protection features of our products. Attempts to break Microchip’s code protection feature may be a violation of the Digital Millennium Copyright Act. If such acts allow unauthorized access to your software or other copyrighted work, you may have a right to sue for relief under that Act. 

Information contained in this publication regarding device applications and the like is provided only for your convenience and may be superseded by updates. It is your responsibility to ensure that your application meets with your specifications. MICROCHIP MAKES NO REPRESENTATIONS OR WARRANTIES OF ANY KIND WHETHER EXPRESS OR IMPLIED, WRITTEN OR ORAL, STATUTORY OR OTHERWISE, RELATED TO THE INFORMATION, INCLUDING BUT NOT LIMITED TO ITS CONDITION, QUALITY, PERFORMANCE, MERCHANTABILITY OR FITNESS FOR PURPOSE **.** Microchip disclaims all liability arising from this information and its use. Use of Microchip devices in life support and/or safety applications is entirely at the buyer’s risk, and the buyer agrees to defend, indemnify and hold harmless Microchip from any and all damages, claims, suits, or expenses resulting from such use. No licenses are conveyed, implicitly or otherwise, under any Microchip intellectual property rights. 

##### **Trademarks** 

The Microchip name and logo, the Microchip logo, dsPIC, KEELOQ, KEELOQ logo, MPLAB, PIC, PICmicro, PICSTART, rfPIC and UNI/O are registered trademarks of Microchip Technology Incorporated in the U.S.A. and other countries. 

FilterLab, Hampshire, HI-TECH C, Linear Active Thermistor, MXDEV, MXLAB, SEEVAL and The Embedded Control Solutions Company are registered trademarks of Microchip Technology Incorporated in the U.S.A. 

Analog-for-the-Digital Age, Application Maestro, CodeGuard, dsPICDEM, dsPICDEM.net, dsPICworks, dsSPEAK, ECAN, ECONOMONITOR, FanSense, HI-TIDE, In-Circuit Serial Programming, ICSP, Mindi, MiWi, MPASM, MPLAB Certified logo, MPLIB, MPLINK, mTouch, Octopus, Omniscient Code Generation, PICC, PICC-18, PICDEM, PICDEM.net, PICkit, PICtail, PIC<sup>32</sup> logo, REAL ICE, rfLAB, Select Mode, Total Endurance, TSHARC, UniWinDriver, WiperLock and ZENA are trademarks of Microchip Technology Incorporated in the U.S.A. and other countries. 

SQTP is a service mark of Microchip Technology Incorporated in the U.S.A. 

All other trademarks mentioned herein are property of their respective companies. 

© 2010, Microchip Technology Incorporated, Printed in the U.S.A., All Rights Reserved. 



Printed on recycled paper. 



_Microchip received ISO/TS-16949:2002 certification for its worldwide headquarters, design and wafer fabrication facilities in Chandler and Tempe, Arizona; Gresham, Oregon and design centers in California and India. The Company’s quality system processes and procedures are for its PIC_<sup>_®_</sup> _MCUs and dsPIC_<sup>_®_</sup> _DSCs, KEELOQ_<sup>_®_</sup> _code hopping devices, Serial EEPROMs, microperipherals, nonvolatile memory and analog products. In addition, Microchip’s quality system for the design and manufacture of development systems is ISO 9001:2000 certified._ 

DS39935C-page ii 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

## **Stand-Alone 10/100 Ethernet Controller with SPI or Parallel Interface** 

- IEEE 802.3™ Compliant Fast Ethernet Controller 

- Integrated MAC and 10/100Base-T PHY 

- Hardware Security Acceleration Engines 

- 24-Kbyte Transmit/Receive Packet Buffer SRAM 

- Supports one 10/100Base-T Port with Automatic Polarity Detection and Correction 

- Supports Auto-Negotiation 

- Support for Pause Control Frames, including Automatic Transmit and Receive Flow Control 

- Supports Half and Full-Duplex Operation 

- Programmable Automatic Retransmit on Collision 

- Programmable Padding and CRC Generation 

- Programmable Automatic Rejection of Erroneous and Runt Packets 

- Factory Preprogrammed Unique MAC Address 

- MAC: 

- Support for Unicast, Multicast and Broadcast packets 

- Supports promiscuous reception 

- Programmable pattern matching 

- Programmable filtering on multiple packet formats, including Magic Packet™, Unicast, Multicast, Broadcast, specific packet match, destination address hash match or any packet 

- PHY: 

- Wave shaping output filter 

- Internal Loopback mode 

- Energy Detect Power-Down mode 

- Available MCU Interfaces: 

- 14 Mbit/s SPI interface with enhanced set of opcodes (44-pin and 64-pin packages) 

- 8-bit multiplexed parallel interface (44-pin and 64-pin packages) 

- 8-bit or 16-bit multiplexed or demultiplexed parallel interface (64-pin package only) 

- Security Engines: 

- High-performance, modular exponentiation engine with up to 1024-bit operands 

- Supports RSA<sup>®</sup> and Diffie-Hellman key exchange algorithms 

- High-performance AES encrypt/decrypt engine with 128-bit, 192-bit or 256-bit key 

- Hardware AES ECB, CBC, CFB and OFB mode capability 

- Software AES CTR mode capability 

- Fast MD5 hash computations 

- Fast SHA-1 hash computations 

- Buffer: 

- Configurable transmit/receive buffer size 

- Hardware-managed circular receive FIFO 

- 8-bit or 16-bit random and sequential access 

- High-performance internal DMA for fast memory copying 

- High-performance hardware IP checksum calculations 

- Accessible in low-power modes 

- Space can be reserved for general purpose application usage in addition to transmit and receive packets 

- Operational: 

- Outputs for two LED indicators with support for single and dual LED configurations 

- Transmit and receive interrupts 

- 25 MHz clock 

- 5V tolerant inputs 

- Clock out pin with programmable frequencies from 50 kHz to 33.3 MHz 

- Operating voltage range of 3.0V to 3.6V 

- Temperature range: -40°C to +85°C industrial 

- Available in 44-Pin (TQFP and QFN) and 64-Pin TQFP Package s 

|**Device**|**SRAM**<br>**(bytes)**|**Pin**<br>**Count**|**Speed**<br>**(Mbps)**|**ModEx**<br>**1024-Bit**|**Security**<br>**MD5**<br>**SHA-1**|**AES**<br>**256-Bit**|**SPI**|**Multip**<br>**8-Bit**|**P**<br>**lexed**<br>**16-Bit**|**SP**<br>**Demult**<br>**8-Bit**|**iplexed**<br>**16-Bit**|
|---|---|---|---|---|---|---|---|---|---|---|---|
|ENC424J600|24K|44|10/100|Y|Y|Y|Y|Y|N|N|N|
|ENC624J600|24K|64|10/100|Y|Y|Y|Y|Y|Y|Y|Y|



DS39935C-page 1 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

### **Pin Diagrams** 

#### **44-Pin TQFP and QFN** 



<!-- Start of picture text -->
33 32 31 30 29 28 27 26 25 24 23<br>CS/CS 34 22 VSSTX<br>SO/WR/EN 35 21 TPOUT-<br>SI/RD/RW 36 20 TPOUT+<br>SCK/AL 37 19 VSSTX<br>AD0 38 18 VDDTX<br>AD1 39 ENC424J600 17 TPIN-<br>AD2 40 16 TPIN+<br>AD3 41 15 VDDRX<br>VSS 42 14 VSSRX<br>VCAP 43 13 VSSPLL<br>VDD 44 12 VDDPLL<br>1 2 3 4 5 6 7 8 9 10 11<br>/SPISEL<br>VSS PSPCFG0 AD14 AD13 AD12 AD11 AD10 AD9 AD8 INT CLKOUT<br>SSOSC OSC2 OSC1 DDOSC AD4 AD5 AD6 AD7 LEDB LEDA RBIAS<br>V V<br><!-- End of picture text -->

DS39935C-page 2 

 2010 Microchip Technology Inc. 

