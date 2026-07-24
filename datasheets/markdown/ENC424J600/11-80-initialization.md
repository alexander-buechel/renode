<!-- Chapter: 8.0 Initialization | pages 77-84 -->

**ENC424J600/624J600** 

## **8.0 INITIALIZATION** 

Before using an ENCX24J600 device to transmit and receive packets, certain device settings must be initialized. Depending on the application, some configuration options may be left set to their default values. Those that need to be changed are typically set once after power-up and not changed thereafter. 

### **8.1 Reset** 

Because it is possible for the host controller to reset independently from the ENCX24J600 (for example, when using an external debugger to reprogram the host), it is recommended that software issue a System Reset of the ENCX24J600 as the first step of its ordinary initialization routine. 

Also, since it is possible for the host controller to exit its POR, begin code execution before the ENCX24J600 exits POR and latches the Interface mode, special care should be taken in the software to ensure that it does not attempt to blindly initialize the ENCX24J600 registers before the device is actually out of Reset. To take care of these potential pitfalls, it is recommended that firmware take a write-verify-reset-reverify approach to ensure proper start-up. For example: 

1. Write 1234h to EUDAST. 

2. Read EUDAST to see if it now equals 1234h. If it does not, the SPI/PSP interface may not be ready yet, so return to step 1 and try again. 

3. Poll CLKRDY (ESTAT<12>) and wait for it to become set. 

4. Issue a System Reset command by setting ETHRST (ECON2<4>). 

5. In software, wait at least 25 s for the Reset to take place and the SPI/PSP interface to begin operating again. 

6. Read EUDAST to confirm that the System Reset took place. EUDAST should have reverted back to its Reset default of 0000h. 

7. Wait at least 256 s for the PHY registers and PHY status bits to become available. 

The ENCX24J600 is now ready to accept further commands. 

### **8.2 CLKOUT Frequency** 

If the ENCX24J600 is providing a system clock for the host controller, or other hardware features of the application, it is recommended that the application configure the output frequency on the CLKOUT pin first. The frequency is set by using the COCON<3:0> bits (ECON2<11:8>). By default, the output frequency on CLKOUT after a POR is 4 MHz. The last programmed frequency is maintained after all other Reset events. 

### **8.3 Receive Buffer** 

Before packet reception is enabled, the receive buffer must be configured by programming the ERXST Pointer. All memory between this pointer and the end of the physical memory (5FFFh), including those addresses, are reserved as the receive buffer for incoming packets. The value of ERXST must be word-aligned, since all incoming frames must be stored beginning at even addresses. 

If an application expects a large amount of incoming traffic or frequent packet delivery, it is recommended that it allocate a larger receive buffer. Applications needing more space for saving old packets or other temporary storage, or wishing to hold several packets ready for transmission, can allocate less memory for the receive buffer. 

Reception of incoming packets begins at the address designated by ERXST. 

### **8.4 Transmit Buffer** 

No specific transmit buffer is defined. The host applications may write frames to be transmitted to any unused space in the SRAM buffer; no initialization is necessary. 

### **8.5 Receive Filters** 

Before enabling packet reception, configure the receive filters to eliminate unwanted incoming packets. See **Section 10.0 “Receive Filters”** for details. 

### **8.6 MAC Initialization** 

Once the receive buffer and filters are properly configured, several MAC registers must be configured. The order of programming is unimportant. 

- If flow control operation is desired, configure the flow control module as described in **Section 11.0 “Flow Control”** . 

- Verify that the TXCRCEN (MACON2<4>) and PADCFG<2:0> (MACON2<7:5>) bits are set correctly. Most applications will not need to modify these settings from their power-on defaults. 

- Program the MAMXFL register with the maximum frame length to be accepted (received or transmitted). Most network nodes are configured to handle packets that are 1518 bytes or less (1522 bytes or less if VLAN tagging is used). Alternately, set HFRMEN (MACON2<2>) to accept any size frame. 

- Set the RXEN bit (ECON1<0>) to enable packet reception by the MAC. 

For more information on using the output of the CLKOUT pin, see **Section 2.2 “CLKOUT Pin”** . 

DS39935C-page 75 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### 8.6.1 PREPROGRAMMED MAC ADDRESS 

As shipped, each ENCX24J600 device has been preprogrammed with a unique MAC address. This value is stored in nonvolatile memory and reloaded into the MAADR registers after every Power-on and System Reset. The factory preprogrammed MAC address is permanent and will be restored to the MAC registers after each Reset. 

The preprogrammed address in nonvolatile memory cannot be changed by the user, but it can be overwritten in the SFRs. If the user requires a different MAC address value, the MAADR registers will need to be written with the new MAC values by the host application after each Reset. 

### **8.7 PHY Initialization** 

Depending on the application, the PHY may need to be configured during initialization. Typically, when using auto-negotiation, users should write 0x05E1 to PHANA to advertise flow control capability. Only special test code, such as when attempting to do loopback tests, needs other settings in the PHY to be reconfigured. 

### **8.8 Other Considerations Following Reset** 

Beyond the steps already described, there are additional configuration options that may need to be adjusted following a device Reset. Normally, the default configurations of these items on Power-on Reset do not need to be changed. 

For Half-Duplex mode: 

- Verify that DEFER (MACON2<14>), BPEN (MACON2<13>) and NOBKOFF (MACON2<12>) are set correctly. These bits only apply when operating in Half-Duplex mode; most applications do not need to modify these settings from their power-on defaults. For IEEE 802.3 compliance, keep the DEFER bit set. 

### **8.9 After Link Establishment** 

Several MAC configuration parameters are dependent upon the current duplex mode of the link. Once auto-negotiation completes, or the speed and duplex modes are manually reconfigured, these registers must be updated accordingly. For details about auto-negotiation and manual speed/duplex configuration, refer to **Section 12.0 “Speed/Duplex Configuration and Auto-Negotiation”** . 

Once these steps are performed, packet reception is re-enabled by setting RXEN (ECON1<0>). The host controller may also begin to transmit packets as described in **Section 9.1 “Transmitting Packets”** . Before transmitting the first packet after link establishment or auto-negotiation, the MAC duplex configuration must be manually set to match the duplex configuration of the PHY. To do this, configure FULDPX (MACON2<0>) to match PHYDPX (ESTAT<10>). 

For Half-Duplex mode, configure the Back-to-Back Inter-Packet Gap register, MABBIPG (Register 8-4), to set the nibble time offset delay between the end of one transmission and the beginning of the next in a back-to-back sequence. Program the register value as the desired period in nibble times, minus 6. Most applications will program this register to 12h, which represents the minimum Inter-Packet Gap (IPG) specified by IEEE 802.3, of 0.96 s (at 100 Mb/s) or 9.6 s (at 10 Mb/s). 

For Full-Duplex mode, configure the Back-to-Back Inter-Packet Gap register, MABBIPG, to set the nibble time offset delay between the end of one transmission and the beginning of the next in a back-to-back sequence. The register value should be programmed as the desired period in nibble times, minus 3. Most applications will program this register to 15h, which represents the minimum IEEE 802.3 specified Inter-Packet Gap (IPG) of 0.96 s (at 100 Mb/s) or 9.6 s (at 10 Mb/s). 

- Configure the Non-Back-to-Back Inter-Packet Gap register, MAIPG (Register 8-5). Most applications program this register to 12h, which selects maximum performance while complying with the IEEE 802.3 IPG previously specified. 

- Set the MAXRET<3:0> (MACLCON<3:0>) bits to select the maximum number of retransmission attempts after a collision is detected. Most applications do not need to change this from the default value. 

For Full-Duplex mode: 

- Configure the low byte of the Non-Back-to-Back Inter-Packet Gap register, MAIPGL. Most applications program this register to 12h, which selects maximum performance while complying with the IEEE 802.3 IPG previously specified. 

DS39935C-page 76 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### **REGISTER 8-1: ECON2: ETHERNET CONTROL REGISTER 2** 

|R/W-1|R/W-1|R/W-0|R/W-0|R/W-1<sup>**(1)**</sup>|R/W-0<sup>**(1)**</sup>|R/W-1<sup>**(1)**</sup>|R/W-1<sup>**(1)**</sup>|
|---|---|---|---|---|---|---|---|
|ETHEN|STRCH|TXMAC|SHA1MD5|COCON3|COCON2|COCON1|COCON0|
|bit 15|||||||bit 8|
|R/W-0|R/W-0|R/W-0|R/W-0|R/W-0|R/W-0|R/W-0|R/W-0|
|AUTOFC|TXRST|RXRST|ETHRST|MODLEN1|MODLEN0|AESLEN1|AESLEN0|
|bit 7|||||||bit 0|
|**Legend:**||||||||
|R = Readable|bit|W = Writable bi|t|U = Unimplem|ented bit, read|as ‘0’||
|-n = Value at P|OR|‘1’ = Bit is set||‘0’ = Bit is clea|red|x = Bit is unkn|own|



- bit 15 **ETHEN:** Ethernet Enable bit `1` = Device is enabled (normal operation) 

- `0` = Device is disabled (reduced power) 

- bit 14 **STRCH:** LED Stretching Enable bit `1` = Stretch transmit, receive and collision events on LEDA and LEDB to 50 ms `0` = LEDA and LEDB outputs show real-time status without stretching 

- bit 13 **TXMAC:** Automatically Transmit MAC Address Enable bit `1` = MAADR1-MAADR6 registers are automatically inserted into the source address field of all transmitted packets 

`0` = No automatic source address insertion bit 12 **SHA1MD5:** SHA-1/MD5 Hash Control bit `1` = Hashing engine computes a SHA-1 hash `0` = Hashing engine computes an MD5 hash bit 11-8 **COCON<3:0>:** CLKOUT Frequency Control bits<sup>**(1)**</sup> `1111` = 50 kHz nominal ((4 * FOSC)/2000) `1110` = 100 kHz nominal ((4 * FOSC)/1000) `1101` = No output (DC sinking to VSS) `1100` = 3.125 MHz nominal ((4 * FOSC)/32) `1011` = 4.000 MHz nominal ((4 * FOSC)/25) `1010` = 5.000 MHz nominal ((4 * FOSC)/20) `1001` = 6.250 MHz nominal ((4 * FOSC)/16) `1000` = 8.000 MHz nominal ((4 * FOSC)/12.5); duty cycle is not 50% `0111` = 8.333 MHz nominal ((4 * FOSC)/12) `0110` = 10.00 MHz nominal ((4 * FOSC)/10) `0101` = 12.50 MHz nominal ((4 * FOSC)/8) `0100` = 16.67 MHz nominal ((4 * FOSC)/6) `0011` = 20.00 MHz nominal ((4 * FOSC)/5) `0010` = 25.00 MHz nominal ((4 * FOSC)/4) `0001` = 33.33 MHz nominal ((4 * FOSC)/3) `0000` = No output (DC sinking to VSS) bit 7 **AUTOFC:** Automatic Flow Control Enable bit `1` = Automatic flow control is enabled `0` = Automatic flow control is disabled 

bit 6 **TXRST:** Transmit Logic Reset bit 

- `1` = Transmit logic is held in Reset. TXRTS (ECON1<1>) is automatically cleared by hardware when this bit is set. 

- `0` = Transmit logic is not in Reset (normal operation) 

**Note 1:** Reset value on POR events only. All other Resets leave these bits unchanged. 

DS39935C-page 77 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

#### **REGISTER 8-1: ECON2: ETHERNET CONTROL REGISTER 2 (CONTINUED)** 

- bit 6 **RXRST:** Receive Logic Reset bit 

   - `1` = Receive logic is held in Reset. RXEN (ECON1<0>) is automatically cleared by hardware when this bit is set. 

   - `0` = Receive logic is not in Reset (normal operation) 

- bit 4 **ETHRST:** Master Ethernet Reset bit 

   - `1` = All TX, RX, MAC, PHY, DMA, modular exponentiation, hashing and AES logic, and registers (excluding COCON) are reset. Hardware self-clears this bit to ‘ `0` ’. After setting this bit, wait at least 25 s before attempting to read or write to the ENCX24J600 via the SPI or PSP interface. 

   - `0` = Device is not in Reset (normal operation) 

- bit 3-2 **MODLEN<1:0>:** Modular Exponentiation Length Control bits 

   - `11` = Reserved 

   - `10` = 1024-bit modulus and operands 

   - `01` = 768-bit modulus and operands `00` = 512-bit modulus and operands 

- bit 1-0 **AESLEN<1:0>:** AES Key Length Control bits `11` = Reserved `10` = 256-bit key `01` = 192-bit key `00` = 128-bit key 

**Note 1:** Reset value on POR events only. All other Resets leave these bits unchanged. 

DS39935C-page 78 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### **REGISTER 8-2: EIDLED: ETHERNET ID STATUS/LED CONTROL REGISTER** 

|R/W-0|R/W-0|R/W-1|R/W-0|R/W-0|R/W-1|R/W-1|R/W-0|
|---|---|---|---|---|---|---|---|
|LACFG3|LACFG2|LACFG1|LACFG0|LBCFG3|LBCFG2|LBCFG1|LBCFG0|
|bit 15|||||||bit 8|
|R-0|R-0|R-1|R|R|R|R|R|
|DEVID2|DEVID1|DEVID0|REVID4|REVID3|REVID2|REVID1|REVID0|
|bit 7|||||||bit 0|



**Legend:** R = Readable bit W = Writable bit U = Unimplemented bit, read as ‘0’ -n = Value at POR ‘1’ = Bit is set ‘0’ = Bit is cleared x = Bit is unknown 

bit 15-12, **LACFG<3:0>:** LEDA Configuration bits and bit 11-8 **LBCFG<3:0:** LEDB Configuration bits 

- `1111` = Display link and speed state, transmit and receive events<sup>**(1)**</sup> 

- `1110` = Display link and duplex state, transmit and receive events<sup>**(1)**</sup> 

- `1101` = Reserved 

- `1100` = Display link state, collision events; pin is driven high when a link is present and driven low temporarily when a collision occurs 

- `1011` = Display link state, transmit and receive events; pin is driven high when a link is present and driven low while a packet is being received or transmitted 

- `1010` = Display link state, receive events; pin is driven high when a link is present and driven low while a packet is being received 

- `1001` = Display link state, transmit events; pin is driven high when a link is present and driven low while a packet is being transmitted 

- `1000` = Display speed state; pin is driven high when in 100 Mbps mode and a link is present 

- `0111` = Display duplex state; pin is driven high when the PHY is in full duplex (PHYDPX (ESTAT<10>) is ‘ `1` ’) and a link is present 

- `0110` = Display transmit and receive events; pin is driven high while a packet is either being received or transmitted 

- `0101` = Display receive events; pin is driven high while a packet is being received 

- `0100` = Display transmit events; pin is driven high while a packet is being transmitted 

- `0011` = Display collision events; pin is temporarily driven high when a collision occurs 

`0010` = Display link state; pin is driven high when linked 

`0001` = On (pin is driven high) 

`0000` = Off (pin is driven low) 

bit 7-5 **DEVID<2:0>:** Device ID bits 

`001` = ENC624J600 family device 

bit 4-0 **REVID<4:0>:** Silicon Revision ID bits Indicates current silicon revision. 

**Note 1:** These configurations require that a bi-color LED be connected between the LEDA and LEDB pins, and that LACFG<3:0> and LBCFG<3:0> be set to the same value. See **Section 2.5.1 “Using Bi-Color LEDs”** for detailed information. 

DS39935C-page 79 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

#### **REGISTER 8-3: MACON2: MAC CONTROL REGISTER 2** 

|U-0|R/W-1|R/W-0|R/W-0|U-0|U-0|R/W-0|R/W-0|
|---|---|---|---|---|---|---|---|
|—|DEFER|BPEN|NOBKOFF|—|—|r|r|
|bit 15|||||||bit 8|
|R/W-1|R/W-0|R/W-1|R/W-1|R/W-0|R/W-0|R/W-1|R/W-0|
|PADCFG2|PADCFG1|PADCFG0|TXCRCEN|PHDREN|HFRMEN|r|FULDPX|
|bit 7|||||||bit 0|
|**Legend:**||||||||
|R = Readable|bit|W = Writable b|it|U = Unimplem|ented bit, read|as ‘0’||
|-n = Value at P|OR|‘1’ = Bit is set||‘0’ = Bit is clea|red<br>|x = Bit is unk|nown|



- bit 15 **Unimplemented:** Read as ‘ `0` ’ 

- bit 14 **DEFER:** Defer Transmission Enable bit (applies to half duplex only) 

   - `1` = When the medium is occupied, the MAC will wait indefinitely for it to become free when attempting to transmit (use this setting for IEEE 802.3 compliance) 

   - `0` = When the medium is occupied, the MAC will abort the transmission after the excessive deferral limit is reached (24,288 bit times) 

- bit 13 **BPEN:** No Backoff During Back Pressure Enable bit (applies to half duplex only) 

   - `1` = After incidentally causing a collision during back pressure, the MAC immediately begins retransmitting 

   - `0` = After incidentally causing a collision during backpressure, the MAC delays using the binary exponential backoff algorithm before attempting to retransmit (normal operation) 

- bit 12 **NOBKOFF:** No Backoff Enable bit (applies to half duplex only) `1` = After any collision, the MAC immediately begins retransmitting `0` = attempting to retransmit (normal operation) 

- bit 11-10 **Unimplemented:** Read as ‘ `0` ’ bit 9-8 **Reserved:** Write as ‘ `0` ’ bit 7-5 **PADCFG<2:0>:** Automatic Pad and CRC Configuration bits 

   - `1` = After any collision, the MAC immediately begins retransmitting 

   - `0` = After any collision, the MAC delays using the binary exponential backoff algorithm before attempting to retransmit (normal operation) 

`111` = All short frames are zero-padded to 64 bytes and a valid CRC is then appended 

`110` = No automatic padding of short frames 

- `101` = MAC automatically detects VLAN protocol frames which have a 8100h type field and automatically pad to 64 bytes. If the frame is not a VLAN frame, it will be padded to 60 bytes. After padding, a valid CRC is appended. 

- `100` = No automatic padding of short frames 

- `011` = All short frames are zero-padded to 64 bytes and a valid CRC is then appended 

`010` = No automatic padding of short frames 

`001` = All short frames will be zero-padded to 60 bytes and a valid CRC is then appended `000` = No automatic padding of short frames 

- bit 4 **TXCRCEN:** Transmit CRC Enable bit 

   - `1` = MAC appends a valid CRC to all frames transmitted regardless of the PADCFG bits. TXCRCEN must be set if the PADCFG bits specify that a valid CRC will be appended. 

   - `0` = MAC does not append a CRC. The last 4 bytes are checked and if it is an invalid CRC, it is to be reported by setting CRCBAD (ETXSTAT<4>). 

bit 3 **PHDREN:** Proprietary Header Enable bit 

- `1` = Frames presented to the MAC contain a 4-byte proprietary header which is not used when calculating the CRC 

- `0` = No proprietary header is present; the CRC covers all data (normal operation) 

DS39935C-page 80 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### **REGISTER 8-3: MACON2: MAC CONTROL REGISTER 2 (CONTINUED)** 

bit 2 **HFRMEN:** Huge Frame Enable bit 

- `1` = Frames of any size will be allowed to be transmitted and received 

`0` = Frames bigger than MAMXFL will be aborted when transmitted or received 

- bit 1 **Reserved:** Write as ‘ `1` ’ 

- bit 0 **FULDPX:** MAC Full-Duplex Enable bit 

   - `1` = MAC operates in Full-Duplex mode. For proper operation, the PHY must also be set to Full-Duplex mode. 

   - `0` = MAC operates in Half-Duplex mode. For proper operation, the PHY must also be set to Half-Duplex mode. 

#### **REGISTER 8-4: MABBIPG: MAC BACK-TO-BACK INTER-PACKET GAP REGISTER** 

|U-0|U-0|U-0|U-0|U-0|U-0|U-0|U-0|
|---|---|---|---|---|---|---|---|
|—|—|—|—|—|—|—|—|
|bit 15|||||||bit 8|
|U-0|R/W-0|R/W-0|R/W-1|R/W-0|R/W-0|R/W-1|R/W-0|
|—|BBIPG6|BBIPG5|BBIPG4|BBIPG3|BBIPG2|BBIPG1|BBIPG0|
|bit 7|||||||bit 0|
|**Legend:**||||||||
|R = Readable|bit|W = Writable b|it|U = Unimplem|ented bit, read|as ‘0’||
|-n = Value at|POR|‘1’ = Bit is set||‘0’ = Bit is clea|red|x = Bit is unkn|own|



bit 15-7 **Unimplemented:** Read as ‘ `0` ’ 

bit 6-0 **BBIPG<6:0>:** Back-to-Back Inter-Packet Gap Delay Time Control bits <u>When FULDPX (MACON2<0>) = 1 :</u> 

Nibble time offset delay between the end of one transmission and the beginning of the next in a back-to-back sequence. The register value should be programmed to the desired period in nibble times minus 3. The recommended setting is 15h which represents the minimum IEEE specified Inter-Packet Gap (IPG) of 0.96 s (at 100 Mb/s) or 9.6 s (at 10 Mb/s). 

<u>When FULDPX (MACON2<0>) = 0 :</u> 

Nibble time offset delay between the end of one transmission and the beginning of the next in a back-to-back sequence. The register value should be programmed to the desired period in nibble times minus 6. The recommended setting is 12h which represents the minimum IEEE specified Inter-Packet Gap (IPG) of 0.96 s (at 100 Mb/s) or 9.6 s (at 10 Mb/s). 

DS39935C-page 81 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

#### **REGISTER 8-5: MAIPG: MAC INTER-PACKET GAP REGISTER** 

|U-0|R/W-0|R/W-0|R/W-0|R/W-1|R/W-1|R/W-0|R/W-0|
|---|---|---|---|---|---|---|---|
|—|r|r|r|r|r|r|r|
|bit 15|||||||bit 8|
|U-0|R/W-0|R/W-0|R/W-1|R/W-0|R/W-0|R/W-1|R/W-0|
|—|IPG6|IPG5|IPG4|IPG3|IPG2|IPG1|IPG0|
|bit 7|||||||bit 0|



##### **Legend:** 

R = Readable bit W = Writable bit U = Unimplemented bit, read as ‘0’ -n = Value at POR ‘1’ = Bit is set ‘0’ = Bit is cleared x = Bit is unknown 

bit 15 **Unimplemented:** Read as ‘ `0` ’ bit 14-8 **Reserved:** Write as ‘ `0001100` ’ (0Ch) bit 7 **Unimplemented:** Read as ‘ `0` ’ bit 6-0 **IPG<6:0>:** Non Back-to-Back Inter-Packet Gap Delay Time Control bits 

Inter-Packet Gap (IPG) between the end of one packet received or transmitted and the start of the next packet transmitted. For maximum performance while meeting IEEE 802.3 compliance, leave this field set to 12h, which represents an Inter-Packet Gap time of 0.96 s (at 100 Mb/s) or 9.6 s (at 10 Mb/s). 

#### **REGISTER 8-6: MACLCON: MAC COLISION CONTROL REGISTER** 

|U-0|U-0|R/W-1|R/W-1|R/W-0|R/W-1|R/W-1|R/W-1|
|---|---|---|---|---|---|---|---|
|—|—|r|r|r|r|r|r|
|bit 15|||||||bit 8|
|U-0|U-0|U-0|U-0|R/W-1|R/W-1|R/W-1|R/W-1|
|—|—|—|—|MAXRET3|MAXRET2|MAXRET1|MAXRET0|
|bit 7|||||||bit 0|



##### **Legend:** 

R = Readable bit W = Writable bit U = Unimplemented bit, read as ‘0’ -n = Value at POR ‘1’ = Bit is set ‘0’ = Bit is cleared x = Bit is unknown 

bit 15-14 **Unimplemented:** Read as ‘ `0` ’ bit 13-8 **Reserved:** Write as ‘ `110111` ’ (37h) 

bit 7-4 **Unimplemented:** Read as ‘ `0` ’ bit 3-0 **MAXRET<3:0>:** Maximum Retransmissions Control bits (half duplex only) 

Maximum retransmission attempts the MAC will make before aborting a packet due to excessive collisions. 

DS39935C-page 82 

 2010 Microchip Technology Inc. 

