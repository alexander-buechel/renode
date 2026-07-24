<!-- Chapter: 13.0 Interrupts | pages 119-124 -->

**ENC424J600/624J600** 

## **13.0 INTERRUPTS** 

ENC424J600/624J600 devices have multiple interrupt sources tied to a single output pin, allowing the device to signal the occurrence of events to the host controller. The interrupt pin is active-low and is designed for use by host controllers that can detect falling edges. Interrupts can also be used on a polling basis without connecting the interrupt pin. To use interrupts in this manner, monitor the INT bit (ESTAT<15>) on a periodic basis. 

Interrupts are managed by two registers. The EIE register contains the individual interrupt enable bits for each interrupt driven by the MAC and cryptographic components. The EIR register holds the individual interrupt flags. When an interrupt occurs, the corresponding interrupt flag is set. If the interrupt is enabled and the INTIE (EIE<15>) global interrupt enable bit is set, the INT pin is driven low and the INT flag (ESTAT<15>) becomes set. This logic is shown in Figure 13-1. 

Even when an interrupt is not enabled, its corresponding interrupt flags are still set when the interrupt condition occurs. This allows the host controller to poll for certain lower priority events while using the interrupt pin for more important tasks. 

When an enabled interrupt occurs, the INT pin remains low until all flags causing interrupts are cleared or masked off (the enable bit is cleared). If more than one interrupt source is enabled, the host controller must poll each flag to determine the source(s) of the interrupt. A good practice is for the host controller to clear the Global Interrupt Enable bit, INTIE (EIE<15>), immediately after an interrupt event. This causes the interrupt pin to return to the non-asserted (high) state. Once the interrupt has been serviced, the INTIE bit is set again to re-enable interrupts. If a new interrupt occurs while servicing another, the act of resetting the global enable bit will cause a new falling edge to occur on the interrupt pin and ensure that the host does not miss any events. 

When clearing EIR interrupt flags, it is required that bitoriented operations be used. These include Bit Field Set and Bit Field Clear opcodes for the SPI interface, and using the Bit Set and Bit Clear registers for the PSP interfaces. This procedure ensures that interrupts occurring during the write procedure are not inadvertently missed. 

**FIGURE 13-1: ENC424J600/624J600 INTERRUPT LOGIC** 



<!-- Start of picture text -->
MODEXIF<br>MODEXIE<br>HASHIF<br>HASHIE<br>AESIF<br>AESIE<br>LINKIF<br>LINKIE<br>INT<br>PKTIF<br>PKTIE INTIE<br>DMAIF<br>DMAIE<br>TXIF<br>TXIE<br>TXABTIF<br>TXABTIE<br>RXABTIF<br>RXABTIE<br>PCFULIF<br>PCFULIE<br>EIR/EIE<br><!-- End of picture text -->

DS39935C-page 117 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

#### **REGISTER 13-1: EIR: ETHERNET INTERRUPT FLAG REGISTER** 

|R/W-0|R/W-0<br>R/W-0<br>R/W-0<br>R/W-1|R/W-0|R/W-1|R/W-0|
|---|---|---|---|---|
|CRYPTEN|MODEXIF<br>HASHIF<br>AESIF<br>LINKIF|r|r|r|
|bit 15||||bit 8|
|R/W-0|R-0<br>R/W-0<br>R-0<br>R/W-0|R/W-0|R/W-0|R/W-0|
|r|PKTIF<br>DMAIF<br>r<br>TXIF|TXABTIF|RXABTIF|PCFULIF|
|bit 7||||bit 0|
|**Legend:**|||||
|R = Readable|bit<br>W = Writable bit<br>U = Unimple|mented bit, rea|d as ‘0’||
|-n = Value at|POR<br>‘1’ = Bit is set<br>‘0’ = Bit is cle|ared|x = Bit is unk|nown|
|bit 15|**CRYPTEN:**Modular Exponentiation and AES Cryptograp<br>`1`= All cryptographic engine modules are enabled<br>`0`= Modular exponentiation and AES modules are disabl<br>is still available|hic Modules En<br>ed and powere|able bit<br>d down; MD5/|SHA-1 hashing|
|bit 14|**MODEXIF:**Modular Exponentiation Interrupt Flag bit<br>`1`= Modular exponentiation calculation is complete<br>`0`= No interrupt pending||||
|bit 13|**HASHIF:**MD5/SHA-1 Hash Interrupt Flag bit<br>`1`= MD5/SHA-1 hash operation is complete<br>`0`= No interrupt pending||||
|bit 12|**AESIF:**AES Encrypt/Decrypt Interrupt Flag bit<br>`1`= AES encrypt/decrypt operation is complete<br>`0`= No interrupt pending||||
|bit 11|**LINKIF:**PHY Link Status Change Interrupt Flag bit<br>`1`= PHY Ethernet link status has changed. Read PHYLN<br>`0`= No interrupt pending|K (ESTAT<8>) t|o determine th|e current state.|
|bit 10-7|**Reserved:**Ignore on read, don’t care on write||||
|bit 6|**PKTIF:**RX Packet Pending Interrupt Flag bit||||
||`1`= One or more RX packets have been saved and<br>PKTCNT<7:0> (ESTAT<7:0>) bits are non-zero. To c<br>zero by setting PKTDEC (ECON1<8>).<br>`0`= No RX packets are pending|are ready fo<br>lear this flag, d|r software pr<br>ecrement the P|ocessing. The<br>KTCNT bits to|
|bit 5|**DMAIF:**DMA Interrupt Flag bit<br>`1`= DMA copy or checksum operation is complete<br>`0`= No interrupt pending||||
|bit 4|**Reserved:**Ignore on read, don’t care on write||||
|bit 3|**TXIF:**Transmit Done Interrupt Flag bit<br>`1`= Packet transmission has completed. TXRTS (ECON<br>`0`= No interrupt pending|1<1>) has been|cleared by ha|rdware.|
|bit 2|**TXABTIF:**Transmit Abort Interrupt Flag bit<br>`1`= Packet transmission has been aborted due to an err<br>the cause. TXRTS (ECON1<1>) has been cleared by<br>`0`= No interrupt pending|or. Read the ET<br>hardware.|XSTAT registe|r to determine|



DS39935C-page 118 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### **REGISTER 13-1: EIR: ETHERNET INTERRUPT FLAG REGISTER (CONTINUED)** 

- bit 1 **RXABTIF:** Receive Abort Interrupt Flag bit 

   - `1` = An RX packet was dropped because there is insufficient space in the RX buffer to store the complete packet or the PKTCNT field is saturated at FFh 

   - `0` = No interrupt pending 

- bit 0 **PCFULIF:** Packet Counter Full Interrupt Flag bit 

   - `1` = PKTCNT field has reached FFh. Software must decrement the packet counter to prevent the next RX packet from being dropped. 

   - `0` = No interrupt pending 

DS39935C-page 119 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

#### **REGISTER 13-2: EIE: ETHERNET INTERRUPT ENABLE REGISTER** 

|R/W-1|R/W-0<br>R/W-0<br>R/W-0<br>R/W-0|R/W-0|R/W-0|R/W-0|
|---|---|---|---|---|
|INTIE|MODEXIE<br>HASHIE<br>AESIE<br>LINKIE|r|r|r|
|bit 15||||bit 8|
|R/W-0|R/W-0<br>R/W-0<br>R-1<br>R/W-0|R/W-0|R/W-0|R/W-0|
|r|PKTIE<br>DMAIE<br>r<sup>**(1)**</sup><br>TXIE|TXABTIE|RXABTIE|PCFULIE|
|bit 7||||bit 0|
|**Legend:**|||||
|R = Readab|le bit<br>W = Writable bit<br>U = Unimpleme|nted bit, rea|d as ‘0’||
|-n = Value a|t POR<br>‘1’ = Bit is set<br>‘0’ = Bit is cleare|d|x = Bit is unkn|own|
|bit 15|**INTIE:**INT Global Interrupt Enable bit<br>`1`=INT<br>pin is controlled by the INT status bit (ESTAT<15>)<br>`0`= INT<br>pin is driven high||||
|bit 14|**MODEXIE:**Modular Exponentiation Interrupt Enable bit<br>`1`= Enabled<br>`0`= Disabled||||
|bit 13|**HASHIE:**MD5/SHA-1 Hash Interrupt Enable bit<br>`1`= Enabled<br>`0`= Disabled||||
|bit 12|**AESIE:**AES Encrypt/Decrypt Interrupt Enable bit<br>`1`= Enabled<br>`0`= Disabled||||
|bit 11|**LINKIE:**PHY Link Status Change Interrupt Enable bit<br>`1`= Enabled<br>`0`= Disabled||||
|bit 10-7|**Reserved:**Write as ‘`0`’||||
|bit 6|**PKTIE:**RX Packet Pending Interrupt Enable bit<br>`1`= Enabled<br>`0`= Disabled||||
|bit 5|**DMAIE:**DMA Interrupt Enable bit<br>`1`= Enabled<br>`0`= Disabled||||
|bit 4|**Reserved:**Ignore on read, don’t care on write<sup>**(1)**</sup>||||
|bit 3|**TXIE:**Transmit Done Interrupt Enable bit<br>`1`= Enabled<br>`0`= Disabled||||
|bit 2|**TXABTIE:**Transmit Abort Interrupt Enable bit<br>`1`= Enabled<br>`0`= Disabled||||
|bit 1|**RXABTIE:**Receive Abort Interrupt Enable bit<br>`1`= Enabled<br>`0`= Disabled||||
|bit 0|**PCFULIE:**Packet Counter Full Interrupt Enable bit<br>`1`= Enabled<br>`0`= Disabled||||



**Note 1:** This bit is read-only and cannot be cleared. Hardware does not modify it. 

DS39935C-page 120 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

### **13.1 Interrupt Sources** 

ENC424J600/624J600 devices have multiple interrupt sources, each individually selectable. The various interrupt sources are described in the following sections. 

For any of the following interrupts to propagate out of the device, the INTIE (EIE<15>) global interrupt enable must be set. 

#### 13.1.1 MODULAR EXPONENTIATION COMPLETE 

The modular exponentiation complete interrupt occurs when a modular exponentiation operation is completed. This flag is set when MODEXST (ECON1<15>) is cleared. The interrupt should be cleared by software once it has been serviced. 

To enable the modular exponentiation complete interrupt, set MODEXIE (EIE<14>). 

For more information on the modular exponentiation feature, refer to **Section 15.1 “Modular Exponentiation”** . 

#### 13.1.2 MD5/SHA-1 HASH COMPLETE 

The MD5/SHA-1 hash complete interrupt occurs when the hashing module completes a block or calculation. The interrupt flag is required when using the hashing engine; therefore, the flag must be cleared by software after the interrupt has been serviced. 

To enable the MD5/SHA-1 complete interrupt, set HASHIE (EIE<13>). 

For more information on the MD5/SHA-1 hashing feature, refer to **Section 15.2 “MD5 and SHA-1 Hashing”** . 

#### 13.1.3 AES COMPLETE 

The Advanced Encryption Standard (AES) complete interrupt occurs when a block has been encrypted or decrypted using the AES engine. This flag is set when AESST (ECON1<11>) is cleared. The interrupt should be cleared by software once it has been serviced. 

To enable the AES complete interrupt, set AESIE (EIE<12>). 

For more information on the Advanced Encryption Standard engine, refer to **Section 15.3 “Advanced Encryption Standard (AES)”** . 

#### 13.1.4 LINK CHANGE 

The link change interrupt occurs when the PHY link status changes. This flag is set by hardware when a link has either been established or broken between the device and a remote Ethernet partner. The current link status can be read from PHYLNK (ESTAT<8>). The interrupt should be cleared by software once it has been serviced. 

To enable the link change interrupt, set LINKIE (EIE<11>). 

#### 13.1.5 RECEIVED PACKET PENDING 

The received packet pending interrupt occurs when one or more frames have been received and are ready for software processing. This flag is set when the PKTCNT<7:0> (ESTAT<7:0>) bits are non-zero. This interrupt flag is read-only and will automatically clear when the PKTCNT bits are decremented to zero. For more details about receiving and processing incoming frames, refer to **Section 9.0 “Transmitting and Receiving Packets”** . 

To enable the received packet pending interrupt, set PKTIE (EIE<6>). The corresponding interrupt flag is PKTIF (EIR<6>). 

#### 13.1.6 DMA COMPLETE 

The DMA complete interrupt occurs when a DMA operation (either copy or checksum calculation) completes. This flag is set when DMAST (ECON1<5>) is cleared. The interrupt should be cleared by software once it has been serviced. 

To enable the DMA complete interrupt, set DMAIE (EIE<5>). 

#### 13.1.7 TRANSMIT COMPLETE 

The transmit complete interrupt occurs when the transmission of a frame has ended (whether or not it was successful). This flag is set when TXRTS (ECON1<1>) is cleared. The interrupt should be cleared by software once it has been serviced. 

To enable the transmit complete interrupt, set TXIE (EIE<3>). 

DS39935C-page 121 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### 13.1.8 TRANSMIT ABORT 

The transmit abort interrupt occurs when the transmission of a frame has been aborted. An abort can occur for any of the following reasons: 

- Excessive collisions occurred as defined by the Retransmission Maximum, MAXRET<3:0> bits (MACLCON<3:0>), setting. If this occurs, the COLCNT bits (ETXSTAT<3:0>) will indicate the number of collisions that occurred. 

- A late collision occurred after 63 bytes were transmitted. If this occurs, LATECOL (ETXSTAT<10>) will be set. 

- The medium was busy and the packet was deferred. If this occurs, EXDEFER (ETXSTAT<8>) will be set. 

- The application aborted the transmission by clearing TXRTS (ECON1<1>). 

The interrupt should be cleared by software once it has been serviced. 

To enable the transmit abort interrupt, set TXABTIE (EIE<2>). 

#### 13.1.9 RECEIVE ABORT 

The receive abort interrupt occurs when the reception of a frame has been aborted. A frame being received is aborted when the Head Pointer attempts to overrun the Tail Pointer, or when the packet counter has reached FFh. In either case, the receive buffer is full and cannot fit the incoming frame, so the packet has been dropped. This interrupt does not occur when packets are dropped due to the receive filters rejecting a packet. The interrupt should be cleared by software once it has been serviced. 

### **13.2 Wake-on-LAN/Remote Wake-up** 

Wake-on-LAN or remote wake-up is useful for conserving system power. The host controller and other subsystems can be placed in Low-Power mode, then configured to wake-up when a Magic Packet™ is received by the ENC424J600/624J600 devices. 

For Wake-on-LAN to operate correctly, the device must not be in Low-Power mode and the receive module must be enabled. When a Magic Packet arrives, the device wakes the host controller via the INT signal. 

To configure the device for Wake-on-LAN: 

1. Set the host controller to wake-up on an external interrupt signal from INT. 

2. Set CRCEN (ERXFCON<6>), RUNTEN (ERXFCON<4>) and MPEN (ERXFCON<14>). Clear all other filter enable bits. This configures the device to only accept Magic Packets. 

3. Service all pending packets. 

4. Set PKTIE (EIE<6>) and INTIE (EIE<15>) to interrupt when a packet is accepted. 

5. Put the host controller and other subsystems to Sleep to save power. 

Once a Magic Packet is received, PKTCNT is incremented to ‘ `1` ’, causing the device to assert the interrupt signal. When the host wakes up, it needs to restore the normal filter configuration and continue performing its tasks. 

For more details about the Magic Packet filter, refer to **Section 10.10 “Magic Packet™ Collection Filter”** . 

To enable the receive abort interrupt, set RXABTIE (EIE<1>). The corresponding interrupt flag is RXABTIF (EIR<1>). 

#### 13.1.10 RECEIVE PACKET COUNTER FULL 

The receive packet counter full interrupt occurs when the PKTCNT (ESTAT<7:0>) bits have reached FFh. This indicates that the counter for received frames is full and no more packets can be received. If a packet arrives after this flag is set, it will cause the receive abort interrupt flag to be set. This flag is cleared by hardware once the PKTCNT bits are decremented. 

To enable the receive packet counter full interrupt, set PCFULIE (EIE<0>). 

DS39935C-page 122 

 2010 Microchip Technology Inc. 

