<!-- Chapter: 12.0 Speed/Duplex Configuration and Auto-Negotiation | pages 111-118 -->

**ENC424J600/624J600** 

## **12.0 SPEED/DUPLEX CONFIGURATION AND AUTO-NEGOTIATION** 

ENC424J600/624J600 devices are capable of operation at 10Base-T and 100Base-TX speeds in Half-Duplex and Full-Duplex modes for each. The speed and Duplex mode can be selected manually, or the part can be configured to automatically select the optimum link parameters based on the capabilities of the link partner. When operating in 10Base-T mode, the part also compensates for incorrect polarity on the TPIN+/- pins (100Base-TX signalling is non-polarized). 

In half-duplex operation, only one Ethernet controller may transmit on the physical medium at any given time. If the host controller initiates a transmission while another device is transmitting, the ENCX24J600 will delay until the remote transmitter finishes its packet. Other devices on the medium should do the same while the ENCX24J600 is transmitting. If two controllers begin transmitting at about the same time, a collision will occur. In this case, the data on the medium is corrupt; the ENCX24J600 aborts transmission and attempts to retransmit later. 

In full-duplex operation, both nodes may transmit simultaneously, so collisions do not occur. For details about transmitting packets, including collision detection and correction, refer to **Section 9.1 “Transmitting Packets”** . 

Speed and Duplex modes are configured in the PHCON1 register (Register 12-1). The PHSTAT1, PHSTAT2 and PHSTAT3 registers (Registers 12-2 through 12-4) provide additional information about the status of the link. The PHANA, PHANLPA and PHANE registers (Registers 12-5 through 12-7) contain information about auto-negotiation status and configuration. 

### **12.1 Manual Configuration** 

Speed and Duplex modes can be manually selected by disabling auto-negotiation. Manual configuration is enabled by clearing the ANEN bit (PHCON1<12>). 

When manual configuration is used, both the Speed and Duplex mode must be selected. Set the SPD100 bit (PHCON1<13>) to select 100Base-TX operation or clear SPD100 to select 10Base-T mode. Set the PFULDPX bit (PHCON1<8>) to configure Full-Duplex mode or clear PFULDPX to use half-duplex operation. 

After reconfiguring the Speed and Duplex modes, update the MACON2, MACLCON, MAIPG and MABBIPG registers as described in **Section 8.9 “After Link Establishment”** . 

### **12.2 Auto-Negotiation** 

Auto-negotiation allows Ethernet devices to agree upon the fastest supported transmission rate. When an Ethernet link is broken, a series of Fast Link Pulses (FLPs) are transmitted periodically to initiate a link. Among other things, these pulses encode information about the node’s speed and duplex capabilities. 

If a remote partner exists and supports auto-negotiation, it will reply with a burst of FLPs to advertise its own link capabilities. If both devices support 100Base-TX full duplex, the link will be established and that mode will be used. Otherwise, the link falls back to 100Base-TX half duplex, 10Base-T full duplex or 10Base-T half duplex, in that order. 

If the remote link partner does not support autonegotiation, the device will use an algorithm known as Parallel Detection to determine if the link partner is a 10Base-T device or 100Base-TX device. Parallel Detection will optimally resolve the operating speed, however, it will not have any means of learning the duplex state of the remote node. Therefore, the ENCX24J600 PHY will always resort to the half-duplex state when auto-negotiation is not available. A duplex mismatch will occur if the remote device is operating in Full-Duplex mode. To determine whether or not the remote link supports auto-negotiation, check the value of the LPANABL bit (PHANE<0>). 

Auto-negotiation is enabled by default at power-up, but can be disabled by clearing the ANEN bit. To restart the auto-negotiation process, set RENEG (PHCON1<9>). After setting RENEG, the hardware automatically clears this bit to ‘ `0` ’ immediately. 

During auto-negation, the information in the PHANA register is advertised to the link partner by transmitting the information encoded in the Fast Link Pulses. The ANDONE bit (PHSTAT1<5>) is set by the hardware when the auto-negotiation process completes. The value of SPDDPX<2:0> (PHSTAT3<4:2>) indicates which operation mode has been selected. The remote link partner’s capabilities are also stored in the PHANLPA register. 

**Note:** When auto-negotiation is enabled, SPD100 (PHCON1<13>) and PFULDPX (PHCON1<8>) are control only bits. They have no effect on Speed or Duplex modes and do not indicate the current selection when read. 

DS39935C-page 109 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

When LINKIF link status change interrupt flag is set, it means auto-negotiation or parallel detection is complete. Once auto-negotiation is complete, the MAC registers related to Duplex mode must be reconfigured. Determine the new Duplex mode by reading the PHYDPX bit (ESTAT<10>). Once this is done, update 

the MACON2, MACLCON, MAIPG and MABBIPG registers as described in **Section 8.9 “After Link Establishment”** . 

#### **REGISTER 12-1: PHCON1: PHY CONTROL REGISTER 1** 

|R/W-0|R/W-0|R/W-0|R/W-1|R/W-0|R/W-0|R/W-0|R/W-0|
|---|---|---|---|---|---|---|---|
|PRST|PLOOPBK|SPD100<sup>**(1)**</sup>|ANEN|PSLEEP|r|RENEG|PFULDPX<sup>**(1)**</sup>|
|bit 15|||||||bit 8|
|R/W-0|R-0|R-0|R-0|R-0|R-0|R-0|R-0|
|r|r|r|r|r|r|r|r|
|bit 7|||||||bit 0|
|**Legend:**||||||||
|R = Readabl|e bit|W = Writable bit||U = Unimplem|ented bit, rea|d as ‘0’||
|-n = Value at|POR|‘1’ = Bit is set||‘0’ = Bit is clea|red|x = Bit is unk|nown|



bit 15 **PRST:** PHY Reset bit `1` = Perform PHY Reset. Hardware automatically clears this bit to ‘ `0` ’ when the Reset is complete. `0` = PHY is not in Reset (normal operation) 

- bit 14 **PLOOPBK:** PHY Loopback Enable bit `1` = Loopback is enabled 

- `0` = Normal operation 

- bit 13 **SPD100:** PHY Speed Select Control bit<sup>**(1)**</sup> `1` = 100 Mbps 

- `0` = 10 Mbps 

- bit 12 **ANEN:** PHY Auto-Negotiation Enable bit `1` = Auto-negotiation is enabled. SPD100 and PFULDPX are ignored. 

   - `0` = Auto-negotiation is disabled. SPD100 and PFULDPX control the operating speed and duplex. 

- bit 11 **PSLEEP:** PHY Sleep Enable bit 

   - `1` = PHY is powered down 

- `0` = Normal operation 

- bit 10 **Reserved:** Write as ‘ `0` ’, ignore on read 

- bit 9 **RENEG:** Restart Auto-Negotiation Control bit 

- `1` = Restart the auto-negotiation process. Hardware automatically clears this bit to ‘ `0` ’ when the auto-negotiation process starts. 

- `0` = Normal operation 

- bit 8 **PFULDPX:** PHY Duplex Select Control bit<sup>**(1)**</sup> `1` = Full duplex `0` = Half duplex 

- bit 7 **Reserved:** Write as ‘ `0` ’, ignore on read bit 6-0 **Reserved:** Ignore on read 

**Note 1:** Applicable only when auto-negotiation is disabled (ANEN = `0` ). 

DS39935C-page 110 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### **REGISTER 12-2: PHSTAT1: PHY STATUS REGISTER 1** 

|R-0|R-1<sup>**(1)**</sup><br>R-1<sup>**(1)**</sup><br>R-1<sup>**(1)**</sup><br>R-1<sup>**(1)**</sup><br>R-0|R-0|R-0|
|---|---|---|---|
|r|FULL100<br>HALF100<br>FULL10<br>HALF10<br>r|r|r|
|bit 15|||bit 8|
|R-0|R-0<br>R-0<br>R/LH-0<br>R-1<sup>**(1)**</sup><br>R/LL-0|R-0|R-1<sup>**(1)**</sup>|
|r|r<br>ANDONE<br>LRFAULT<br>ANABLE<br>LLSTAT|r|EXTREGS|
|bit 7|||bit 0|
|**Legend:**|LL = Latch Low bit<br>U = Unimplemented bit, read|as ‘0’||
|R = Readab|le bit<br>W = Writable bit<br>LH = Latch High bit|LL = Latch-L|ow bit|
|-n = Value a|t POR<br>‘1’ = Bit is set<br>‘0’ = Bit is cleared|x = Bit is un|known|
|bit 15|**Reserved:**Read as ‘`0`’|||
|bit 14|**FULL100:**100Base-TX Full-Duplex Ability Status bit<br>`1`= PHY is capable of 100Base-TX full-duplex operation<sup>**(1)**</sup>|||
|bit 13|**HALF100:**100Base-TX Half-Duplex Ability Status bit<br>`1`= PHY is capable of 100Base-TX half-duplex operation<sup>**(1)**</sup>|||
|bit 12|**FULL10:**10Base-T Full-Duplex Ability Status bit<br>`1`= PHY is capable of 10Base-T full-duplex operation<sup>**(1)**</sup>|||
|bit 11|**HALF10:**10Base-T Half-Duplex Ability Status bit<br>`1`= PHY is capable of 10Base-T half-duplex operation<sup>**(1)**</sup>|||
|bit 10-6|**Reserved:**Ignore on read|||
|bit 5|**ANDONE:**Auto-Negotiation Done Status bit<br>`1`= Auto-negotiation is complete<br>`0`= Auto-negotiation is disabled or still in progress|||
|bit 4|**LRFAULT:**Latching Remote Fault Condition Status bit<br>`1`= Remote Fault condition has been detected. This bit latches high an<br>after PHSTAT1 is read.<br>`0`= No remote Fault has been detected since the last read of PHSTAT1|d automatica|lly returns to ‘`0`’|
|bit 3|**ANABLE:**Auto-Negotiation Ability Status bit<br>`1`= PHY is capable of auto-negotiation<sup>**(1)**</sup>|||
|bit 2|**LLSTAT:**Latching Link Status bit<br>`1`= Ethernet link is established and has stayed continuously establi<br>PHSTAT1<br>`0`= Ethernet link is not established or was not established for a period si|shed since t<br>nce the last re|he last read of<br>ad of PHSTAT1|
|bit 1|**Reserved:**Ignore on read|||
|bit 0|**EXTREGS:**Extended Capabilities Registers Present Status bit|||
||`1`= PHY has extended capability registers at addresses, 16 thru 31<sup>**(1)**</sup>|||



**Note 1:** This is the only valid state for this bit; a ‘ `0` ’ represents an invalid condition. 

DS39935C-page 111 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

#### **REGISTER 12-3: PHSTAT2: PHY STATUS REGISTER 2** 

|R/W-x|R/W-x|R/W-x<br>R/W-x|R/W-x|R/W-x|R/W-x|R/W-x|
|---|---|---|---|---|---|---|
|r|r|r<br>r|r|r|r|r|
|bit 15||||||bit 8|
|R/W-0|R/W-0|R/W-0<br>R-0|R-1|R-0|R-1|R-1|
|r|r|r<br>PLRITY|r|r|r|r|
|bit 7||||||bit 0|
|**Legend:**|||||||
|R = Readable|bit|W = Writable bit|U = Unimplem|ented bit, read|as ‘0’||
|-n = Value at P|OR|‘1’ = Bit is set|‘0’ = Bit is cle|ared|x = Bit is unk|nown|



bit 15-5 **Reserved:** Write as ‘ `0` ’, ignore on read bit 4 **PLRITY:** TPIN+/- Polarity Status bit (applies to 10Base-T only) 

- `1` = Wiring on the TPIN+/- pins is reversed polarity. PHY internally swaps the TPIN+/- signals to get the correct polarity. 

`0` = Wiring on the TPIN+/- is correct polarity 

bit 3-0 **Reserved:** Ignore on read 

#### **REGISTER 12-4: PHSTAT3: PHY STATUS REGISTER 3** 

|R/W-0|R/W-0<br>R/W-0<br>R-0|R/W-0|R/W-0|R/W-0|R/W-0|
|---|---|---|---|---|---|
|r|r<br>r<br>r|r|r|r|r|
|bit 15|||||bit 8|
|R/W-0|R/W-1<br>R/W-0<br>R-0|R-0|R-0|R/W-0|R/W-0|
|r|r<br>r<br>SPDDPX2|SPDDPX1|SPDDPX0|r|r|
|bit 7|||||bit 0|
|**Legend:**||||||
|R = Readab|le bit<br>W = Writable bit|U = Unimplem|ented bit, read|as ‘0’||
|-n = Value a|t POR<br>‘1’ = Bit is set|‘0’ = Bit is cle|ared|x = Bit is unkn|own|
|bit 15-7|**Reserved:**Write as ‘`0`’, ignore on read|||||
|bit 6|**Reserved:**Write as ‘`1`’|||||
|bit 5<br>bit 4-2|**Reserved:**Write as ‘`0`’, ignore on read<br>**SPDDPX<2:0>:**Current Operating Speed<br>`111`= Reserved<br>`110`= 100 Mbps, full duplex<br>`101`= 10 Mbps, full duplex<br>`100`= Reserved<br>`011`= Reserved<br>`010`= 100 Mbps, half duplex<br>`001`= 10 Mbps, half duplex<br>`000`= Reserved|and Duplex Sta|tus bits|||
|bit 1-0|**Reserved:**Write as ‘`0`’, ignore on read|||||



DS39935C-page 112 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### **REGISTER 12-5: PHANA: PHY AUTO-NEGOTIATION ADVERTISEMENT REGISTER** 

|R-0|R-0<br>R/W-0<br>R-0<br>R/W-0<br>R/W-0|R-0|R/W-1|
|---|---|---|---|
|ADNP|r<br>ADFAULT<br>r<br>ADPAUS1<br>ADPAUS0|r|AD100FD|
|bit 15|||bit 8|
|R/W-1|R/W-1<br>R/W-1<br>R/W-0<br>R/W-0<br>R/W-0|R/W-0|R/W-1|
|AD100|AD10FD<br>AD10<br>ADIEEE4<br>ADIEEE3<br>ADIEEE2|ADIEEE1|ADIEEE0|
|bit 7|||bit 0|
|**Legend:**||||
|R = Readabl|e bit<br>W = Writable bit<br>U = Unimplemented bit, read|as ‘0’||
|-n = Value a|t POR<br>‘1’ = Bit is set<br>‘0’ = Bit is cleared|x = Bit is unk|nown|
|bit 15|**ADNP:**Advertise Next Page Ability bit<br>`1`= Invalid<br>`0`= Local PHY does not support auto-negotiation next page abilities|||
|bit 14|**Reserved:**Read as ‘`0`’|||
|bit 13|**ADFAULT:**Advertise Remote Fault Condition bit<br>`1`= Local PHY has a Fault condition present<br>`0`= Local PHY does not have a Fault condition present|||
|bit 12|**Reserved:**Read as ‘`0`’|||
|bit 11-10|**ADPAUS<1:0>:**Advertise PAUSE Flow Control Ability bits<br>`11`= Local device supports both symmetric PAUSE and asymmetric PAU<br>`10`= Local device supports asymmetric PAUSE toward link partner only<br>`01`= Local device supports symmetric PAUSE only (Normal Flow Contro<br>`00`= Local device does not support PAUSE flow control|SE toward loc<br>l mode)|al device|
|bit 9|**Reserved:**Read as ‘`0`’|||
|bit 8|**AD100FD:**Advertise 100Base-TX Full-Duplex Ability bit<br>`1`= Local PHY is capable of 100Base-TX full-duplex operation<br>`0`= Local PHY is incapable of 100Base-TX full-duplex operation|||
|bit 7|**AD100:**Advertise 100Base-TX Half-Duplex Ability bit<br>`1`= Local PHY is capable of 100Base-TX half-duplex operation<br>`0`= Local PHY is incapable of 100Base-TX half-duplex operation|||
|bit 6|**AD10FD:**Advertise 10Base-T Full-Duplex Ability bit<br>`1`= Local PHY is capable of 10Base-T full-duplex operation<br>`0`= Local PHY is incapable of 10Base-T full-duplex operation|||
|bit 5|**AD10:**Advertise 10Base-T Half-Duplex Ability bit<br>`1`= Local PHY is capable of 10Base-T half-duplex operation<br>`0`= Local PHY is incapable of 10Base-T half-duplex operation|||
|bit 4-0|**ADIEEE<4:0>:**Advertise IEEE Standard Selector Field bits<br>`00001`= IEEE 802.3 Std.<br>All other values reserved by IEEE. Always specify a selector value of ‘`00`|`001`’ for this d|evice.|



DS39935C-page 113 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

#### **REGISTER 12-6: PHANLPA: PHY AUTO-NEGOTIATION LINK PARTNER ABILITY REGISTER** 

|R-0|R-0<br>R-0<br>R-0<br>R-0<br>R-0<br>R-0|R-0|
|---|---|---|
|LPNP|LPACK<br>LPFAULT<br>r<br>LPPAUS1<br>LPPAUS0<br>LP100T4|LP100FD|
|bit 15||bit 8|
|R-0|R-0<br>R-0<br>R-0<br>R-0<br>R-0<br>R-0|R-0|
|LP100|LP10FD<br>LP10<br>LPIEEE4<br>LPIEEE3<br>LPIEEE2<br>LPIEEE1|LPIEEE0|
|bit 7||bit 0|
|**Legend:**|||
|R = Readab|le bit<br>W = Writable bit<br>U = Unimplemented bit, read as ‘0’||
|-n = Value a|t POR<br>‘1’ = Bit is set<br>‘0’ = Bit is cleared<br>x = Bit is unkno|wn|
|bit 15|**LPNP:**Link Partner Next Page Ability bit<br>`1`= Link partner PHY supports auto-negotiation next page abilities<br>`0`= Link partner PHY does not support auto-negotiation next page abilities||
|bit 14|**LPACK:**Link Partner Acknowledge Local PHY Code Word Status bit<br>`1`= Link partner PHY has successfully received the local PHY abilities saved in PHANA<br>`0`= Link partner PHY has not received the local PHY abilities saved in PHANA||
|bit 13|**LPFAULT:**Link Partner Remote Fault Condition bit<br>`1`= Link partner PHY has a Fault condition present<br>`0`= Link partner PHY does not have a Fault condition present||
|bit 12<br>bit 11-10|**Reserved:**Ignore on read<br>**LPPAUS<1:0>:**Link Partner PAUSE Flow Control Ability bits<br>`11`= Link partner supports both symmetric PAUSE and asymmetric PAUSE toward local<br>partner generates and responds to PAUSE control frames. Alternatively, if the loca<br>supports asymmetric PAUSE, the link partner will respond to PAUSE control fra<br>generate any.<br>`10`= Link partner supports asymmetric PAUSE toward local device only; it can transmit PA<br>frames, but cannot act upon PAUSE frames sent to it<br>`01`= Link partner supports symmetric PAUSE only, and generates and responds to PA<br>frames<br>`00`= Link partner does not support PAUSE flow control|device. Link<br>l device only<br>mes, but not<br>USE control<br>USE control|
|bit 9|**LP100T4:**Link Partner 100Base-T4 Ability bit<br>`1`= Link partner PHY is capable of operating in 100Base-T4 mode<br>`0`= Link partner PHY is incapable of operating in 100Base-T4 mode||
|bit 8|**LP100FD:**Link Partner 100Base-TX Full-Duplex Ability bit<br>`1`= Link partner PHY is capable of 100Base-TX full-duplex operation<br>`0`= Link partner PHY is incapable of 100Base-TX full-duplex operation||
|bit 7|**LP100:**Link Partner 100Base-TX Half-Duplex Ability bit<br>`1`= Link partner PHY is capable of 100Base-TX half-duplex operation<br>`0`= Link partner PHY is incapable of 100Base-TX half-duplex operation||
|bit 6|**LP10FD:**Link Partner 10Base-T Full-Duplex Ability bit<br>`1`= Link partner PHY is capable of 10Base-T full-duplex operation<br>`0`= Link partner PHY is incapable of 10Base-T full-duplex operation||
|bit 5|**LP10:**Link Partner 10Base-T Half-Duplex Ability bit<br>`1`= Link partner PHY is capable of 10Base-T half-duplex operation||



- `0` = Link partner PHY is incapable of 10Base-T half-duplex operation 

- bit 4-0 **LPIEEE<4:0>:** Link Partner IEEE Standard Selector Field bits `00001` = IEEE 802.3 Std. 

All other values are reserved by IEEE. Remote node should also specify this as the selector value. 

DS39935C-page 114 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### **REGISTER 12-7: PHANE: PHY AUTO-NEGOTIATION EXPANSION REGISTER** 

|R-0|R-0|R-0<br>R-0|R-0|R-0|R-0|R-0|
|---|---|---|---|---|---|---|
|r|r|r<br>r|r|r|r|r|
|bit 15||||||bit 8|
|R-0|R-0|R-0<br>R/LH-0|R-0|R-0|R/LH-0|R-0|
|r|r|r<br>PDFLT|r|r|LPARCD|LPANABL|
|bit 7||||||bit 0|
|**Legend:**||LH = Latch High bit|||||
|R = Readable|bit|W = Writable bit|U = Unimplem|ented bit, rea|d as ‘0’||
|-n = Value at|POR|‘1’ = Bit is set|‘0’ = Bit is clea|red|x = Bit is unkn|own|



bit 15-5 **Reserved:** Ignore on read 

bit 4 **PDFLT:** Parallel Detection Fault Status bit 

- `1` = Parallel detection did not detect a valid link partner; automatically cleared when register is read `0` = Parallel detection is still in progress or a valid link partner is connected 

bit 3-2 **Reserved:** Ignore on read bit 1 **LPARCD:** Link Partner Abilities Received Status bit `1` = PHANLPA register has been written with a new value from the link partner; automatically cleared when register is read 

- `0` = PHANLPA contents have not changed since the last read of PHANE 

bit 0 **LPANABL:** Link Partner Auto-Negotiation Able Status bit 

- `1` = Link partner implements auto-negotiation 

- `0` = Link partner does not implement auto-negotiation 

DS39935C-page 115 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### **NOTES:** 

DS39935C-page 116 

 2010 Microchip Technology Inc. 

