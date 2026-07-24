<!-- Chapter: 9.0 Transmitting and Receiving Packets | pages 85-96 -->

**ENC424J600/624J600** 

## **9.0 TRANSMITTING AND RECEIVING PACKETS** 

#### **FIGURE 9-1: EXAMPLES OF TX BUFFER WRAPPING** 



<!-- Start of picture text -->
0000h<br>Packet 2<br>(cont.)<br>0100h<br>4200h<br>General<br>Purpose<br>Buffer<br>Packet 1<br>4600h<br>Packet 2<br>ERXST 4800h<br>Packet 3<br>(cont.)<br>4900h<br>Receive<br>Buffer<br>5F00h<br>Packet 3<br>5FFFh<br> Example<br>ETXST ETXLEN<br>Packet<br>1 4200h 1024<br>2 4600h 768<br>3 5F00h 512<br><!-- End of picture text -->

Beyond providing the transceiver interface to the network medium, ENC424J600/624J600 devices also handle many of the mechanical tasks of packet management, off-loading much of the routine Ethernet housekeeping from the host application. The device manages the separate transmit and receive buffers, handles transmission and potential collisions, filters incoming packets, and stores received packets with the additional information required for processing. The host controller writes data to the memory, configures the length of the packet to send, initiates the transmissions and reads incoming packets from the receive buffer. Padding and checksum generation, as well as status information on received packets, are all handled automatically. 

### **9.1 Transmitting Packets** 

The general purpose buffer is bounded by the beginning of the address space (0000h) and the last byte before the beginning of the receive buffer (ERXST – 1). Since ERXST must be word-aligned, both buffers start on even addresses and end on odd addresses. For details on buffer allocation, see **Section 3.5 “SRAM Buffer”** . 

The packet to be transmitted is defined by two values: the Transmit Data Start Pointer, ETXST, and the Transmit Buffer Length Pointer, ETXLEN. When transmitting a packet, the device reads the ETXLEN bytes, beginning at the address indicated by ETXST. If the end of the general purpose buffer is encountered during this process, the operation will wrap around to the beginning of the general purpose buffer space (0000h). Packets can also be transmitted directly from the receive buffer (for instance, when changing the source and destination addresses). If the end of the receive buffer is encountered, the operation wraps to the beginning of the receive buffer instead. This wrap-around behavior precludes packets from spanning both buffers. 

The value of ETXLEN only indicates the number of bytes to read from memory, _not_ the number of bytes to be transmitted. If the device is configured to insert the source MAC address, add padding or append the CRC; the actual number of bytes transmitted on the physical medium will increase. Figure 9-2 shows how to configure ETXLEN for three identical packets of data when various transmission options are configured. 

Figure 9-1 shows three examples of the wrapping behavior. Packet 1 in the diagram is transmitted without any wrapping. Packet 2 reaches the end of the general purpose buffer, and therefore, wraps to address 0000h. Packet 3 is being transmitted from the receive buffer, and therefore, wraps to ERXST when the end of the receive buffer is reached. 

Before transmitting any packets, the device needs to be initialized (see **Section 8.0 “Initialization”** ). Setting TXRTS (ECON1<1>) initiates the transmission. This bit is automatically cleared by hardware when the operation is complete. In addition, the device can also be configured to assert the TXIF interrupt and the external interrupt signal on completion (see **Section 13.0 “Interrupts”** for additional details). 

The device can be configured to insert the source MAC address using the values from the MAADR registers. This feature is enabled by setting the TXMAC bit (ECON2<13>). When enabled, the device reads the 6-byte destination address from memory, inserts the 6-byte source MAC address from the MAADR registers into the transmitted byte stream, then continues reading and transmitting the remaining bytes from memory. 

Transmission operations can be aborted by manually clearing the TXRTS bit at any time. If a packet transmission is in progress, it will be aborted immediately and the device will send a jam signal, effectively notifying the link partner to discard any partial packet it has received. 

DS39935C-page 83 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

#### **FIGURE 9-2: EXAMPLES FOR SELECTING ETXLEN VALUES** 

##### **Example 1: Source Address and Padding Provided by Application** 

|0120h<br>0130h<br>0156h<br>015Bh|
|---|
|00<br>1F<br>2E<br>3D<br>4C<br>5B<br>00<br>04<br>A3<br>11<br>22<br>33<br>80<br>00<br>00<br>01<br>02<br>28<br>00<br>00<br>00<br>00<br>00<br>00<br>1F<br>2E 3D<br>...<br>...|
|Destination<br>Address<br>Source<br>Address<br>Protocol<br>Data<br>Padding<br>Next Packet|
|MAC address insertion disabled (TXMAC =`0`)<br>Automatic padding disabled (PADCFG<2:0> =`000`)<br>CRC generation enabled (TXCRCEN =`1`)<br><br><br><br><br>ETXST = 0120h<br>ETXLEN =**3Ch**<br>**Example 2: Padding Provided by Application, Source Address to be Inserted by ENCX24J600**|
|0120h<br>012Ah<br>0150h<br>0155h|
|80<br>00<br>00<br>01<br>02<br>28<br>00<br>00<br>00<br>00<br>00<br>00<br>1F<br>2E 3D<br>...<br>...<br>00<br>1F<br>2E<br>3D<br>4C<br>5B|
|Destination<br>Address<br>Protocol<br>Data<br>Padding<br>Next Packet|
|MAC address insertion enabled (TXMAC =`1`)<br>Automatic padding disabled (PADCFG<2:0> =`000`)<br>CRC generation enabled (TXCRCEN =`1`)<br>**Example 3: Source Address and Padding to be Inserted by ENCX24J600**<br>ETXST = 0120h<br>ETXLEN =**36h**|
|0120h<br>012Ah<br>0150h|
|80<br>00<br>00<br>01<br>02<br>28<br>00<br>1F<br>2E 3D<br>...<br>...<br>00<br>1F<br>2E<br>3D<br>4C 5B|
|Destination<br>Address<br>Data<br>Protocol<br>Next Packet|
|MAC insertion enabled (TXMAC =`1`)<br>Automatic padding enabled (PADCFG<2:0> =`101`)<br>CRC generation enabled (TXCRCEN =`1`)<br>ETXST = 0120h<br>ETXLEN =**31h**|



DS39935C-page 84 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

While transmission is active (TXRTS is set), it is recommended that ETXST and ETXLEN, as well as the TXMAC bit (ECON2<13>), not be modified. Since ERXST controls the end of the transmit buffer, and therefore, buffer wrap-around, it must also remain unchanged. 

To transmit a packet: 

1. Initialize the MAC as described in **Section 8.6 “MAC Initialization”** . Most applications should leave PADCFG<3:0> and TXCRCEN set to their default values, which enables automatic padding and CRC generation. For automatic insertion of the source MAC address during transmission, set the TXMAC bit to ‘ `1` ’. 

2. If desired, enable the transmit done and/or transmit abort interrupts by setting TXIE and/or TXABTIE (EIE<3:2>). Clear TXIF and TXABTIF (EIR<3:2>) if they are currently set. To generate the interrupt, also set INTIE (EIE<15>). 

3. Copy the packet to the SRAM buffer. 

4. Program ETXST to the start address of the packet. 

5. Program ETXLEN with the length of data copied to the memory. 

6. Set the TXRTS bit to initiate transmission. 

7. Wait for the hardware to clear TXRTS and trigger a transmit interrupt, indicating transmission has completed. 

8. Read the ETXSTAT register for status information as described in the next section. 

The transmit function does not modify the ETXST Pointer or ETXLEN data length after the operation completes. To send another packet, the Start Pointer must be manually moved to the location of the next packet and the transmit length must be updated. If desired, the application can retransmit the last packet by setting TXRTS again without modifying ETXST or ETXLEN. 

#### 9.1.1 TRANSMISSION STATUS 

After transmitting a packet (either successfully or unsuccessfully), the ETXSTAT and ETXWIRE registers contain status information about the operation. The values in these registers will persist until the next packet is transmitted (again, either successfully or unsuccessfully). Therefore, ETXSTAT and ETXWIRE should be treated as valid only when TXRTS is clear. 

The LATECOL (ETXSTAT<10>), MAXCOL (ETXSTAT<9>) and EXDEFER (ETXSTAT<8>) bits are error flags indicating that packet transmission has failed. (These errors are possible only in Half-Duplex mode; therefore, these status bits should be ignored when operating in Full-Duplex mode.) The device asserts these flags and clears the TXRTS bit to prevent a single packet from stalling device operation. When 

any of these flags are set, the packet was not successfully transmitted and the host controller should determine whether to retry or ignore the error. 

The CRCBAD (EXTSTAT<4>) bit is a warning. It is only meaningful when automatic CRC generation is disabled and indicates that the checksum computed by the MAC did not match the one appended by software. If the software CRC is incorrect, the packet will be rejected by the remote node. When automatic MAC hardware generation of the CRC is enabled, this bit can be ignored as the CRC is always correct. 

The DEFER bit (ETXSTAT<7>) and the COLCNT<3:0> bits (ETXSTAT<3:0>) are status indicators. DEFER simply indicates that the device had to wait before transmitting due to flow control or other traffic on the network. The COLCNT bits indicate the number of collisions that occurred before the packet was successfully transmitted. 

The ETXWIRE register is a count of the number of actual bytes the MAC transmitted onto the physical medium before the transmission completed, either successfully or unsuccessfully. In Full-Duplex mode, this count is the total length of the packet, including padding and CRC. In Half-Duplex mode, this status register includes all extra bytes that were transmitted due to any collisions that occurred. Therefore, it can be used to gauge how much total bandwidth the application is using. 

#### 9.1.2 SPECIAL CASE TRANSMISSION 

When the value of ETXLEN is 07h or less, the ability to set the TXRTS bit is locked out in hardware. This is because the resulting packet would be unable to meet IEEE 802.3 requirements. 

If the PHY is unlinked at the time software sets the TXRTS bit to transmit a packet, the transmission will complete normally with applicable interrupts still occurring. However, the PHY submodule will also suppress the transmission of any data onto the physical medium. This avoids interference with auto-negotiation, which may be already using the physical medium. This behavior is also necessary to meet IEEE 802.3 specifications. 

If an attempt is made to transmit a packet that is larger than specified in the MAC Maximum Frame Length register, and huge frames are disabled (MACON2<2> = `0` ), the transmission will start normally. However, once the MAC has transmitted the number of bytes defined in MAMXFL, the MAC will immediately cease transmission. This results in the packet being partially transmitted and then truncated without a valid CRC being appended. In almost all cases, this results in the remote node rejecting the packet as having an invalid CRC. 

DS39935C-page 85 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

In full duplex, the MAC inhibits transmission of any packets until the pause timer expires when two conditions are met: 

- Flow control is enabled (RXPAUS bit is set) and 

- A valid pause frame was received from the remote node 

It will still be possible for software to set the TXRTS bit to start a transmission. However, this has the effect of queuing the packet for future transmission instead of causing an immediate transmission to start. Once the pause timer expires, the queued packet will transmit normally, causing any applicable interrupts to occur. 

### **9.2 Receiving Packets** 

As Ethernet frames arrive, they are written to the circular receive buffer, bounded by the Receive Buffer Start Address (ERXST) register and the end of the physical memory at 5FFFh. The hardware also maintains a counter indicating the number of pending frames. 

Each frame starts on an even address. The hardware maintains a Receive Head Pointer, ERXHEAD, indicating the next location to be written, and automatically wraps back to ERXST when it reaches the end of memory. The Tail Pointer, ERXTAIL, is maintained by software. Addresses from the Tail Pointer, up to the Head Pointer, are considered to be protected by software. This allows the host controller to prevent incoming frames from overwriting data that has not yet been processed. 

When ERXTAIL points to the same location as ERXHEAD, the receive packet buffer is considered to be full. Due to this definition, there is no empty condition. For simplicity, applications may choose to keep the Tail Pointer always set to two bytes behind the next frame to be processed, or two bytes behind the Head Pointer when no frames are pending. Figure 9-3 shows these pointer relationships. 

If ERXHEAD reaches ERXTAIL while receiving a frame, or if the receive filters reject the packet, the ERXHEAD Pointer is rolled back to its previous location and the packet is discarded. 

**FIGURE 9-3: EXAMPLES OF RECEIVE BUFFER WRAP BETWEEN ERXHEAD AND ERXTAIL** 



<!-- Start of picture text -->
ERXST 5FFFh<br>Initial state, buffer is empty: H ... T XX<br>Buffer is empty: T XX H ...<br>Buffer contains pending<br>data to be processed: T XX 01 02 03 04 05 ... 8A 8B 8C H<br>Buffer has wrapped and<br>contains pending data: 05 06 07 08 0A H ... T XX 01 02 03 04<br>Buffer has wrapped<br>and is currently full: 92 93 94 95 96 97 98 99 H T XX 01 02 ... 8A 8B 8C 8D 8E 8F 90 91<br>H Head Pointer (ERXHEAD) Free byte for incoming data<br>T Tail Pointer (ERXTAIL), skip when reading Byte protected from incoming data<br>01 02 Next Packet Pointer for pending frame XX Dummy byte, skip when reading<br><!-- End of picture text -->

DS39935C-page 86 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

It is possible for the host application to write to the receive buffer. However, it is recommended not to do so outside of the area protected by the Tail Pointer in order to prevent it from being subsequently overwritten by future receive packets. 

ERXHEAD is a read-only register and may be updated at any time by hardware. The high byte is shadowed to ensure it can be safely read on 8-bit interfaces (SPI or PSP). When reading ERXHEAD, read the low byte first. This operation simultaneously copies the high byte to a shadow register. Reading the high byte automatically reads from this shadow register. This ensures that the value has not been modified since the low byte was obtained, even if another packet has been received in the interim. 

#### 9.2.1 CONFIGURING PACKET RECEPTION 

Once the MAC and PHY are properly initialized, the device is ready to begin receiving packets. 

To enable reception: 

1. Program the ERXST Pointer (low byte first if writing a byte at a time) to the first address to be used for the receive buffer. This pointer must indicate an even address. The Head Pointer, ERXHEAD, will automatically be set to the same value. 

2. In the host controller application, create a variable, `NextPacketPointer` , to hold the address value of the next received packet. Initialize this variable to be equal to the current value of ERXST. 

3. Program the Tail Pointer, ERXTAIL, to the last even address of the buffer or 5FFEh. 

4. Configure interrupts as desired. See **Section 13.0 “Interrupts”** for more information. 

5. Set RXEN (ECON1<0>) to enable reception. 

Once RXEN is set, it is recommended that ERXST not be modified. The host controller must monitor the ENCX24J600 to determine when a packet has arrived and is ready to be processed. This is accomplished by using the packet pending interrupt as described in **Section 13.1.5 “Received Packet Pending”** . Alternatively, poll the PKTCNT bits for a non-zero value. 

#### 9.2.2 STORAGE OF INCOMING PACKETS 

Packets are stored sequentially in the receive buffer. Each frame is stored as it was presented to the MAC, including all padding and frame check (CRC) bytes, but excluding any preamble or start of stream/frame delimiter bytes. Frames are always saved starting on an even address, so those with an odd length skip one byte before the next frame begins. A sample packet stored in memory is shown in Figure 9-4. 

When a packet is received, the hardware increments the Packet Counter bits, PKTCNT (ESTAT<7:0>). Incoming bytes are written sequentially, beginning at the Head Pointer, ERXHEAD. If the Head Pointer reaches the Tail Pointer, ERXTAIL, during reception, or if incrementing the PKTCNT bits would cause an overflow, the packet will be discarded and the Head Pointer restored. 

Each received frame is preceded in memory by a pointer to the next frame and a Receive Status Vector (RSV). The RSV includes the length of the frame, and flags indicating the type of packet and which filters were matched. This format of the RSV is shown in Table 9-1. 

To retrieve a packet from the buffer: 

1. Verify that a packet is waiting by ensuring that the PKTCNT<7:0> bits are non-zero or that PKTIF (EIR<6>) is set. 

2. Begin reading at address pointed to by the application variable, `NextPacketPointer` (see **Section 9.2.1 “Configuring Packet Reception”** ). 

3. Read the first two bytes of the packet, which are the address of the next packet and write to `NextPacketPointer` . 

4. Read the next six bytes, which are the Receive Status Vector (RSV). 

5. Read the Ethernet frame. The number of bytes to be read is indicated by the received byte count in the RSV read during step 4. 

6. As the frame is read and processed, incremental amounts of memory buffer can be freed up by updating the ERXTAIL Pointer value to the point where the packet has been processed, taking care to wrap back at the end of the received memory buffer. Once the whole frame has been processed, the final value of ERXTAIL should be equal to ( `NextPacketPointer` – 2). 

7. Set PKTDEC (ECON1<8>) to decrement the PKTCNT bits. PKTDEC is automatically cleared by hardware if PKTCNT decrements to zero. 

DS39935C-page 87 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

**FIGURE 9-4: EXAMPLE OF A RECEIVED PACKET IN BUFFER MEMORY** 

||**Mem**<br>|**ory**<br>||
|---|---|---|---|
|Byte Address|High|Low|Byte Address|
|:<br>:<br>Previous<br>|:<br>:|:<br>:|:<br>:|
|011Dh<br>Packet|FCS[2]|FCS[3]|011Ch|
|011Fh|FCS[0]|FCS[1]|011Eh<br>ERXTAIL|
|0121h|01h|68h|0120h<br>Pointer to Next Packet|
|0123h|RSV[1]|RSV[0]|0122h<br>|
|0125h|RSV[3]|RSV[2]|0124h<br>Receive<br>Status|
|0127h|RSV[5]|RSV[4]|0126h<br>Vector|
|0129h|04h|00h|0128h|
|012Bh|00h|A3h|012Ah<br>Destination<br>|
|012Dh|02h|01h|012Ch<br>Address|
|012Fh|34h|12h|012Eh|
|0131h<br>Current|78h|56h|0130h<br>Source<br>Add|
|0133h<br><br>Packet|BCh|9Ah|0132h<br>ress|
|0135h|00h|80h|0134h|
|0137h|data[1]|data[0]|0136h|
|:<br>:<br>015Fh|:<br>:<br>PAD|:<br>:<br>data[40]|015Eh<br>:<br>:|
|0161h|PAD|PAD|0160h|
|0163h|PAD|PAD|0162h|
|0165h|FCS[2]|FCS[3]|0164h|
|0167h|FCS[0]|FCS[1]|0166h|
|0169h|XX|XX|0168h<br>Start of Next Packet|
|016Bh<br>Next|RSV[1]|RSV[0]|016Ah|
|016Dh<br>Packet|RSV[3]|RSV[2]|016Ch|
|016Fh|RSV[5]|RSV[4]|016Eh|
|:<br>:|:<br>:|:<br>:|:<br>:|



DS39935C-page 88 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### **TABLE 9-1: RECEIVE STATUS VECTOR** 

|**Byte**|**Bit(s)**|**Field**|**Description**|
|---|---|---|---|
|5|47:40|Zeros|00h|
|4|39|Zero|‘`0`’|
||38|Reserved||
||37|Reserved||
||36|Unicast Filter Match|Current frame met criteria for the Unicast Receive filter.|
||35|Pattern Match Filter Match|Current frame met criteria for the Pattern Match Receive filter as<br>configured when thepacket was received.|
||34|Magic Packet™ Filter Match|Current frame met criteria for the Magic Packet Receive filter as<br>configured when thepacket was received.|
||33|Hash Filter Match|Current frame met criteria for the Hash Receive filter as<br>configured when the packet was received.|
||32|Not-Me Filter Match|Current frame met criteria for the Not-Me Receive filter.|
|3|31|Runt Filter Match|Current frame met criteria for the Runt Packet Receive filter.|
||30|Receive VLAN Type Detected|Current frame was recognized as a VLAN tagged frame.|
||29|Receive Unknown Opcode|Current frame was recognized as a control frame but it contained<br>an unknown opcode.|
||28|Receive Pause Control Frame|Current frame was recognized as a control frame containing a<br>validpause frame opcode and a valid destination address.|
||27|Receive Control Frame|Current frame was recognized as a control frame for having a<br>valid type/length designatingit as a control frame.|
||26|Dribble Nibble|Indicates that after the end of this packet, an additional 1 to 7 bits<br>were received. The extra bits were thrown away.|
||25|Receive Broadcast Packet|Current frame has a valid Broadcast address.|
||24|Receive Multicast Packet|Current frame has a valid Multicast address.|
|2|23|Received Ok|Receivedpacket had a valid CRC and no symbol errors.|
||22|Length Out of Range|Frame type/length field was larger than 1500 bytes(type field).|
||21|Length Check Error|Frame length field value in the packet does not match the actual<br>data byte length and specifies a valid length.|
||20|CRC Error|Frame CRC field value does not match the CRC calculated by the<br>MAC.|
||19|Reserved||
||18|Carrier Event Previously Seen|A carrier event was detected at some time since the last receive.<br>The carrier event is not associated with this packet. A carrier event<br>is activity on the receive channel that does not result in a packet<br>receive attempt beingmade.|
||17|Reserved||
||16|Packet Previously Ignored|A frame larger than 50,000 bit times occurred or a packet has<br>been dropped since the last receive.|
|1<br>0|15:0|Received Byte Count|Length of the received frame in bytes. This includes the<br>destination address, source address, type/length, data, padding<br>and CRC fields. This field is stored in little-endian format.|



DS39935C-page 89 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

#### **REGISTER 9-1: ECON1: ETHERNET CONTROL REGISTER 1** 

|R/W-0|R/W-0<br>R/W-0<br>R/W-0<br>R/W-0<br>R/W-0<br>R/W-0|R/W-0|
|---|---|---|
|MODEXST|HASHEN<br>HASHOP<br>HASHLST<br>AESST<br>AESOP1<br>AESOP0|PKTDEC|
|bit 15||bit 8|
|R/W-0|R/W-0<br>R/W-0<br>R/W-0<br>R/W-0<br>R/W-0<br>R/W-0|R/W-0|
|FCOP1|FCOP0<br>DMAST<br>DMACPY<br>DMACSSD<br>DMANOCS<br>TXRTS|RXEN|
|bit 7||bit 0|
|**Legend:**|||
|R = Readabl|e bit<br>W = Writable bit<br>U = Unimplemented bit, read as ‘0’||
|-n = Value at|POR<br>‘1’ = Bit is set<br>‘0’ = Bit is cleared<br>x = Bit is unk|nown|
|bit 15|**MODEXST:**Modular Exponentiation Start bit<br>`1`= Modular exponentiation calculation started/busy; automatically cleared by hardwar<br>`0`= Modular exponentiation calculation done/Idle|e when done|
|bit 14|**HASHEN:**MD5/SHA-1 Hash Enable bit<br>`1`= MD5/SHA-1 hashing engine enabled. Data written to the hashing engine by the D<br>the hash.<br>`0`= MD5/SHA-1 hashing engine disabled|MA is added to|
|bit 13|**HASHOP:**MD5/SHA-1 Hash Operation Control bit<br>`1`= MD5/SHA-1 hash engine loads the Initial Value (IV) from the hash memory. This m<br>used for HMAC hash operations.<br>`0`= Normal MD5/SHA-1 hash operation|ode is typically|
|bit 12|**HASHLST:**MD5/SHA-1 Hash Last Block Control bit<br>`1`= The next DMA transfer to the hash engine completes the hash. If needed, padding i<br>generated and added to the hash.<br>`0`= The next DMA transfer to the hash engine adds data to the hash. Further data additi<br>are still possible.|s automatically<br>ons to the hash|
|bit 11|**AESST:**AES Encrypt/Decrypt Start bit<br>`1`= AES encrypt/decrypt operation is started/busy; automatically cleared by hardware<br>`0`= AES encrypt/decrypt operation is done/Idle|when done|
|bit 10-9|**AESOP<1:0>:**AES Operation Control bits<br>`11`= Reserved<br>`10`= ECB/CBC decrypt<br>`01`= CBC/CFB encrypt<br>`00`= ECB/CFB/OFB encrypt or key initialization||
|bit 8|**PKTDEC:**RX Packet Counter Decrement Control bit<br>`1`= Decrement PKTCNT (ESTAT<7:0>) bits by one. Hardware immediately clears P<br>allowing back-to-back decrement operations.<br>`0`= Leave PKTCNT bits unchanged|KTDEC to ‘`0`’,|
|<br>bit 7-6|<br> <br>**FCOP<1:0>:**Flow Control Operation Control/Status bits<br>When FULDPX (MACON2<0>)=<br>1<br>:<br>`11`= End flow control by sending a pause frame with 0000h pause timer value; autom<br>by hardware when done<br>`10`= Enable flow control by periodically sending pause frames with a pause timer defin<br>`01`= Transmit single pause frame defined by EPAUS; automatically cleared by hardwar<br>`00`= Flow control disabled/Idle<br>When FULDPX (MACON2<0>)=<br>0<br>:<br>`1x`,`01`= Enable flow control by continuously asserting backpressure (transmitting prea<br>`00`= Flow control disabled/Idle|<br>atically cleared<br>ed by EPAUS<br>e when done<br>mble)|



DS39935C-page 90 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### **REGISTER 9-1: ECON1: ETHERNET CONTROL REGISTER 1 (CONTINUED)** 

- bit 5 **DMAST:** DMA Start bit 

   - `1` = DMA is started/busy; automatically cleared by hardware when done 

`0` = DMA is done/Idle bit 4 **DMACPY:** DMA Copy Control bit 

   - `1` = DMA copies data to memory location at EDMADST 

   - `0` = DMA does not copy data; EDMADST is ignored 

- bit 3 **DMACSSD:** DMA Checksum Seed Control bit 

   - `1` = DMA checksum operations are initially seeded by the one’s complement of the checksum contained in EDMACS 

   - `0` = DMA checksum operations are initially seeded by 0000h 

- bit 2 **DMANOCS:** DMA No Checksum Control bit 

   - `1` = DMA does not compute checksums; EDMACS remains unchanged 

- `0` = DMA computes checksums; hardware updates EDMACS at the completion of all DMA operations 

- bit 1 **TXRTS:** Transmit Request to Send Status/Control bit 

   - `1` = Transmit an Ethernet frame; automatically cleared by hardware when done 

   - `0` = Transmit logic done/Idle 

- bit 0 **RXEN:** Receive Enable bit 

   - `1` = Packets which pass the current RX filter configuration are written to the receive buffer 

   - `0` = All packets received are ignored 

DS39935C-page 91 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

#### **REGISTER 9-2: ETXSTAT: ETHERNET TRANSMIT STATUS REGISTER** 

|U-0|U-0|U-0|R-0|R-0|R-0|R-0|R-0|
|---|---|---|---|---|---|---|---|
|—|—|—|r|r|LATECOL<sup>**(1)**</sup>|MAXCOL<sup>**(1)**</sup>|EXDEFER<sup>**(1)**</sup>|
|bit 15|||||||bit 8|
|R-0|R-0|R-0|R-0|R-0|R-0|R-0|R-0|
|DEFER<sup>**(1)**</sup>|r|r|CRCBAD|COLCNT3<sup>**(1)**</sup>|COLCNT2<sup>**(1)**</sup>|COLCNT1<sup>**(1)**</sup>|COLCNT0<sup>**(1)**</sup>|
|bit 7|||||||bit 0|
|**Legend:**||||||||
|R = Readable bit||W = Writable bit||U = Unimplem|ented bit, read|as ‘0’||
|-n = Value at POR||‘1’ = Bit is set||‘0’ = Bit is cle|ared|x = Bit is unkn|own|



|bit 15-13|**Unimplemented:**Read as ‘`0`’|
|---|---|
|bit 12-11|**Reserved:**Ignore on read|
|bit 10|**LATECOL:**Transmit Late Collision Status bit<sup>**(1)**</sup>|
||`1`= A collision occurred after transmitting more than MACLCONH + 8 bytes. The last transmission was<br>aborted.|
||`0`= No late collision occurred during the last transmission|
|bit 9|**MAXCOL:**Transmit Maximum Collisions Status bit<sup>**(1)**</sup>|
||`1`= MACLCONL + 1 collisions occurred while transmitting the last packet. The last transmission was<br>aborted.|
||`0`= MACLCONL or less collisions occurred while transmitting the last packet|
|bit 8|**EXDEFER:**Transmit Excessive Defer Status bit<sup>**(1)**</sup>|



- `1` = The medium was busy with traffic from other nodes for more than 24,288 bit times. The last transmission was aborted. 

- `0` = The MAC deferred for less than 24,288 bit times while transmitting the last packet 

- bit 7 **DEFER:** Transmit Defer Status bit<sup>**(1)**</sup> `1` = The medium was busy with traffic from other nodes, so the MAC was forced to temporarily defer transmission of the last packet 

- `0` = No transmit deferral or an excessive deferral occurred while attempting to transmit the last packet 

- bit 6-5 **Reserved:** Ignore on read bit 4 **CRCBAD:** Transmit CRC Incorrect Status bit 

   - `1` = The FCS field of the last packet transmitted did not match the CRC internally generated by the MAC during transmission 

- `0` = The FCS field of the last packet transmitted was correct or the MAC is configured to append an internally generated CRC 

- bit 3-0 **COLCNT<3:0>:** Transmit Collision Count Status bits<sup>**(1)**</sup> Number of collisions that occurred while transmitting the last packet. 

**Note 1:** Applicable in Half-Duplex mode only; collisions and deferrals are not possible in Full-Duplex mode. 

DS39935C-page 92 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### **REGISTER 9-3: ESTAT: ETHERNET STATUS REGISTER** 

|R-0|R-0|R-0|R-0|R-0|R-0|R-0|R-0|
|---|---|---|---|---|---|---|---|
|INT|FCIDLE|RXBUSY|CLKRDY|r|PHYDPX|r|PHYLNK|
|bit 15|||||||bit 8|
|R-0|R-0|R-0|R-0|R-0|R-0|R-0|R-0|
|PKTCNT7|PKTCNT6|PKTCNT5|PKTCNT4|PKTCNT3|PKTCNT2|PKTCNT1|PKTCNT0|
|bit 7|||||||bit 0|



|**Legend:**|||
|---|---|---|
|R = Readable bit|W = Writable bit|U = Unimplemented bit, read as ‘0’|
|-n = Value at POR|‘1’ = Bit is set|‘0’ = Bit is cleared<br>x = Bit is unknown|



- bit 15 **INT:** Interrupt Pending Status bit 

   - `1` = One of the EIR bits is set and enabled by the EIE register. If INTIE (EIE<15>) is set, the INT pin is also driven low. 

   - `0` = No enabled interrupts are currently pending. The INT pin is being driven high. 

- bit 14 **FCIDLE:** Flow Control Idle Status bit 

   - `1` = Internal flow control state machine is Idle. It is safe to change the FCOP (ECON1<7:6>) and FULDPX (MACON2<0>) bits. 

   - `0` = Internal flow control state machine is busy. Do not modify the FCOP (ECON1<7:6>) or FULDPX (MACON2<0>) bits. 

- bit 13 **RXBUSY:** Receive Logic Active Status bit 

   - `1` = Receive logic is currently receiving a packet. This packet may be discarded in the future if an RX buffer overflow occurs or a receive filter rejects it, so this bit does not necessarily indicate that an RX packet pending interrupt will occur. 

   - `0` = Receive logic is Idle 

- bit 12 **CLKRDY:** Clock Ready Status bit 

   - `1` = Normal operation 

   - `0` = Internal Ethernet clocks are not running and stable yet. Only the ESTAT and EUDAST registers should be accessed. 

- bit 11 **Reserved:** Ignore on read 

- bit 10 **PHYDPX:** PHY Full Duplex Status bit 

   - `1` = PHY is operating in Full-Duplex mode 

   - `0` = PHY is operating in Half-Duplex mode 

- bit 9 **Reserved:** Ignore on read 

- bit 8 **PHYLNK:** PHY Linked Status bit 

   - `1` = Ethernet link has been established with a remote Ethernet partner 

   - `0` = No Ethernet link present 

bit 7-0 **PKTCNT<7:0>:** Receive Packet Count bits Number of complete packets that are saved in the RX buffer and ready for software processing. Set the PKTDEC (ECON1<8>) bit to decrement this field. 

DS39935C-page 93 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### **NOTES:** 

DS39935C-page 94 

 2010 Microchip Technology Inc. 

