<!-- Chapter: 10.0 Receive Filters | pages 97-106 -->

**ENC424J600/624J600** 

## **10.0 RECEIVE FILTERS** 

To minimize the number of frames that the host controller must process, ENC424J600/624J600 devices incorporate 11 different receive filters to discard unwanted frames. The following filters are available: 

- CRC Error Collection Filter 

- Runt Error Collection Filter 

- CRC Error Rejection Filter 

- Runt Error Rejection Filter 

- Unicast Collection Filter 

- Not-Me Unicast Collection Filter 

- Multicast Collection Filter 

- Broadcast Collection Filter 

- Hash Table Collection Filter 

- Magic Packet™ Collection Filter 

- Pattern Match Collection Filter 

Each filter is software configurable, and can be individually enabled or disabled, using the ERXFCON register (Register 10-1). Each filter is either a Collection or a Rejection filter, with incoming frames passing sequentially through each enabled filter. The first filter to make a definitive decision for a frame takes priority over all others. Collection filters either force a frame to be accepted or defer the decision to a lower priority filter. Similarly, Rejection filters either discard frames or defer to lower priority filters. Frames that pass through all filters without specifically being accepted are discarded. Figure 10-1 demonstrates this decision tree. 

At power-up, the CRC Error Rejection, Runt Error Rejection, Unicast Collection and Broadcast Collection filters are enabled, and all others are disabled. With these settings, the device will only accept Broadcast frames and frames specifically addressed to the local MAC address. Invalid frames and those destined for other nodes will be automatically rejected. 

- **Note 1:** The MAC internally processes and filters Ethernet control frames as they arrive and before they reach these filters. For the application to receive Ethernet control frames, enable the PASSALL option (MACCON1<1> = `1` ). 

   - **2:** If the Ethernet Receive Enable bit, RXEN (ECON1<0>), is set, the filters may make an incorrect decision if any of the receive filters are reconfigured at the exact moment a new frame is being received. To avoid this behavior, clear the RXEN bit prior to changing any receive filter settings. 

DS39935C-page 95 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

#### **REGISTER 10-1: ERXFCON: ETHERNET RX FILTER CONTROL REGISTER** 

|R/W-0|R/W-0<br>U-0<br>R/W-0<br>R/W-0<br>R/W-0<br>R/W-0<br>R/W-0|
|---|---|
|HTEN|MPEN<br>—<br>NOTPM<br>PMEN3<br>PMEN2<br>PMEN1<br>PMEN0|
|bit 15|bit 8|
|R/W-0|R/W-1<br>R/W-0<br>R/W-1<br>R/W-1<br>R/W-0<br>R/W-0<br>R/W-1|
|CRCEEN|CRCEN<br>RUNTEEN<br>RUNTEN<br>UCEN<br>NOTMEEN<br>MCEN<br>BCEN|
|bit 7|bit 0|
|**Legend:**||
|R = Readabl<br>-n = Value at|e bit<br>W = Writable bit<br>U = Unimplemented bit, read as ‘0’<br>POR<br>‘1’ = Bit is set<br>‘0’ = Bit is cleared<br>x = Bit is unknown|
|bit 15|**HTEN:**Hash Table Collection Filter Enable bit<br>`1`= Accept packets having a hashed destination address that points to a set bit in the Hash Table<sup>**(1)**</sup><br>`0`= Filter is disabled|
|bit 14|**MPEN:**Magic Packet™ Collection Filter Enable bit<br>`1`= Accept packets containing a Magic Packet pattern for the local MAC address<sup>**(1)**</sup><br>`0`= Filter is disabled|
|bit 13|**Unimplemented:**Read as ‘`0`’|
|bit 12|**NOTPM:**Pattern Match Inversion Control bit<br>`1`= Pattern Match checksum mismatch required for a successful Pattern Match<br>`0`= Pattern Match checksum match required for a successful Pattern Match|
|bit 11-8|**PMEN<3:0>:**Pattern Match Collection Filter Enable bits<br>When NOTPM=<br>0<br>:<br>A packet is accepted by the filter if the pattern checksum matches AND the selected mode’s condition is<br>true.<br>When NOTPM=<br>1<br>:<br>A packet is accepted by the filter if pattern checksum does_not_match AND the selected mode’s condition<br>is true.<br>`1111`<br>`....`= Reserved<br>`1010`<br>`1001`= Magic Packet for local Unicast address<sup>**(1)**</sup><br>`1000`= Hashed packet destination points to a bit in the Hash Table registers that is set<sup>**(1)**</sup><br>`0111`= Packet destination is_not_the Broadcast address<sup>**(1)**</sup><br>`0110`= Packet destination is the Broadcast address<sup>**(1)**</sup><br>`0101`= Packet destination is_not_a Multicast address<sup>**(1)**</sup><br>`0100`= Packet destination is a Multicast address<sup>**(1)**</sup><br>`0011`= Packet destination is_not_the local Unicast address<sup>**(1)**</sup><br>`0010`= Packet destination is the local Unicast address<sup>**(1)**</sup><br>`0001`= Accept all packets with a checksum match defined by NOTPM<sup>**(1)**</sup><br>`0000`= Filter is disabled|
|bit 7|**CRCEEN:**CRC Error Collection Filter Enable bit<br>`1`= Packets with an invalid CRC will be accepted, regardless of all other filter settings<br>`0`= Filter is disabled|



- **Note 1:** This filtering decision can be overridden by the CRC Error Rejection filter and Runt Error Rejection filter decisions, if enabled, by CRCEN or RUNTEN. 

   - **2:** This filtering decision can be overridden by the CRC Error Collection filter and Runt Error Collection filter decisions, if enabled, by CRCEEN or RUNTEEN. 

DS39935C-page 96 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### **REGISTER 10-1: ERXFCON: ETHERNET RX FILTER CONTROL REGISTER (CONTINUED)** 

bit 6 **CRCEN:** CRC Error Rejection Filter Enable bit `1` = Packets with an invalid CRC will be discarded<sup>**(2)**</sup> `0` = Filter is disabled bit 5 **RUNTEEN:** Runt Error Collection Filter Enable bit `1` = Accept packets that are 63 bytes or smaller, regardless of all other filter settings `0` = Filter is disabled bit 4 **RUNTEN:** Runt Error Rejection Filter Enable bit `1` = Discard packets that are 63 bytes or smaller<sup>**(2)**</sup> `0` = Filter is disabled bit 3 **UCEN:** Unicast Destination Collection Filter Enable bit `1` = Accept packets with a destination address matching the local MAC address<sup>**(1)**</sup> `0` = Filter is disabled bit 2 **NOTMEEN:** Not-Me Unicast Destination Collection Filter Enable bit `1` = Accept packets with a Unicast destination address that does not match the local MAC address<sup>**(1)**</sup> `0` = Filter is disabled bit 1 **MCEN:** Multicast Destination Collection Filter Enable bit `1` = Accept packets with a Multicast destination address<sup>**(1)**</sup> `0` = Filter is disabled bit 0 **BCEN:** Broadcast Destination Collection Filter Enable bit `1` = Accept packets with a Broadcast destination address of FF-FF-FF-FF-FF-FF<sup>**(1)**</sup> `0` = Filter is disabled **Note 1:** This filtering decision can be overridden by the CRC Error Rejection filter and Runt Error Rejection filter decisions, if enabled, by CRCEN or RUNTEN. 

- **2:** This filtering decision can be overridden by the CRC Error Collection filter and Runt Error Collection filter decisions, if enabled, by CRCEEN or RUNTEEN. 

DS39935C-page 97 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

#### **FIGURE 10-1: RECEIVE FILTER DECISION TREE** 



<!-- Start of picture text -->
No<br>Yes<br>Packet Arrives CRCEEN set? CRC is valid?<br>No<br>Yes<br>Yes<br>RUNTEEN set? Yes Length < 64<br>bytes?<br>No<br>No<br>No<br>Yes<br>CRC is valid? CRCEN set?<br>No<br>Yes<br>Yes<br>Length < 64  Yes<br>RUNTEN set?<br>bytes?<br>No<br>No<br>Yes<br>Yes<br>UCEN set? Unicast for me?<br>No<br>No<br>Yes<br>Yes Unicast for<br>NOTMEEN set?<br>someone else?<br>No<br>No<br>Yes<br>Yes Multicast<br>MCEN set?<br>destination?<br>No<br>No<br>Yes<br>Yes Broadcast<br>BCEN set?<br>destination?<br>No<br>No<br>Yes<br>Yes Hash Table<br>HTEN set?<br>bit set?<br>No<br>No<br>Yes<br>MPEN set? Yes Magic Packet™<br>for me?<br>No<br>No<br>Pattern<br>Reject or  Match? (1)<br>Accept<br>Disabled<br>Discard Packet Accept Packet<br>Note 1: For details on the Pattern Match filter, refer to  Section 10.11 “Pattern Match Collection Filter” .<br><!-- End of picture text -->

DS39935C-page 98 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

### **10.1 CRC Error Collection Filter** 

The CRC Error Collection filter allows applications to accept frames with an invalid Frame Check Sequence (FCS). This filter is primarily intended for performing network, cable and layout noise immunity diagnostics. 

The filter computes the CRC over incoming frame data and compares the result with the FCS appended at the end of each frame. If the computed CRC does not match the FCS, the filter will accept the frame. If the CRC is correct or the CRC Error Collection filter is disabled, the frame passes through to the next lower priority filter. 

This filter is disabled at power-up. To enable the filter, set CRCEEN (ERXFCON<7>). Enabling this filter will cause frames with bit transmission errors and/or invalid data to be accepted into the packet buffer. To comply with IEEE 802.3 specifications, this filter should be disabled. 

### **10.2 Runt Error Collection Filter** 

The Runt Error Collection filter allows applications to accept frames shorter than 64 bytes (counting from the start of the Ethernet source address to the end of the Frame Check Sequence, inclusive). Runt packets are ordinarily generated by early half-duplex collisions and should not be treated as valid packets. This filter is primarily intended for detecting duplex mismatches or performing network utilization diagnostics. 

The filter checks the length of each frame and accepts any frame with a length of 63 or fewer bytes. Frames that are 64 bytes or longer are passed on to the next lower priority filter. 

This filter is disabled at power-up. To enable the filter, set RUNTEEN (ERXFCON<5>). If the filter is disabled, all frames will be passed on to the next lower priority filter, regardless of length. 

To comply with IEEE 802.3 specifications and properly discard collision fragments, this filter should be disabled. 

### **10.3 CRC Error Rejection Filter** 

The CRC Error Rejection filter verifies the Frame Check Sequence of incoming frames. If the CRC is invalid, the frame is discarded. Frames with a valid CRC will be passed on to the next filter. 

The MAC truncates received frames if they exceed the length specified by the MAC maximum frame length register, MAMXFL. Because the Frame Check Sequence is always transmitted as the last four bytes of any Ethernet frame, reception of an oversize frame that becomes truncated will almost always result in an invalid CRC. When enabled, the CRC Error Rejection filter will discard these truncated frames, as well as collision fragments, and other frames that become corrupted during transmission. 

This filter is enabled at power-up. To disable this filter, clear CRCEN (ERXFCON<6>). If the filter is disabled, all frames will be passed on to the next lower priority filter, regardless of CRC validity. 

**Note:** Enable this filter for normal IEEE 802.3 compliant operation. 

### **10.4 Runt Error Rejection Filter** 

The Runt Error Rejection filter checks the length of each incoming frame. If the length of the frame is less than the Ethernet minimum of 64 bytes, the frame will be discarded. Frames of 64 bytes or larger will be passed on to the next filter. 

This filter is enabled at power-up. To disable this filter, clear RUNTEN (ERXFCON<4>). If the filter is disabled, all frames will be passed on to the next lower priority filter, regardless of length. 

**Note:** Enable this filter for normal IEEE 802.3 compliant operation. 

### **10.5 Unicast Collection Filter** 

The Unicast Collection filter checks the destination address of each incoming frame. If the destination address exactly matches the local MAC address, defined by the MAADR registers, the frame will be accepted. If there is a mismatch, the frame will be passed on to the next filter. 

This filter is enabled at power-up. To disable this filter, clear UCEN (ERXFCON<3>). If the filter is disabled, all frames will be passed on to the next lower priority filter, regardless of destination address. 

### **10.6 Not-Me Unicast Collection Filter** 

The Not-Me Unicast Collection filter checks the destination address of incoming frames. If the destination address is a Unicast address, but does not exactly match the contents of the MAADR registers, the frame will be accepted. This will include any frame specifically addressed to another station, but will not include Multicast or Broadcast frames. If the packet is a Multicast, Broadcast or Unicast frame for the local device, the frame will be passed on to the next filter. 

This filter is disabled at power-up. To enable this filter, set NOTMEEN (ERXFCON<2>). If the filter is disabled, all frames will be passed on to the next lower priority filter, regardless of destination address. 

DS39935C-page 99 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

### **10.7 Multicast Collection Filter** 

The Multicast Collection filter checks the destination address of incoming frames. If the Least Significant bit (LSb) of the first byte of the destination address is set, the frame will be accepted. This represents all Multicast frames. If the frame has a Unicast destination, it will be passed on to the next filter. 

This filter is disabled at power-up. To enable this filter, set MCEN (ERXFCON<1>). If the filter is disabled, all frames will be passed on to the next lower priority filter, regardless of destination address. 

### **10.8 Broadcast Collection Filter** 

The Broadcast Collection filter checks the destination address of incoming frames. If the destination address is FF-FF-FF-FF-FF-FF, the frame will be accepted. Frames matching this filter are designated as being broadcast to all nodes that receive them. All frames with other address values will be passed on to the next filter. 

This filter is enabled at power-up. To disable this filter, clear BCEN (ERXFCON<0>). If the filter is disabled, all frames will be passed on to the next lower priority filter, regardless of destination address. 

turn, points to a location in a table formed by the Ethernet Hash Table registers, ETH1 through ETH4. If the bit in that location is set, the packet meets the Hash Table filter criteria and is accepted. The specific pointer values for each bit location in the table are shown in Table 10-1. 

An example of the Hash Table operation is shown in Example 10-1. In this case, the destination address, 01-00-00-00-01-2C, produces a Hash Table Pointer value of 34h, which points to bit 4 of ETH4. If this bit is ‘ `1` ’, the packet will be accepted. If this Hash Table bit is ‘ `0` ’, the packet will be passed to the next lower priority filter. 

By extension, if every bit in the Hash Table is set, the filter criteria will always be met, so all packets will be accepted if no higher priority filter has rejected the packet. Similarly, clearing every bit in the Hash Table registers means that the filter criteria will never be met, so all packets will be passed on to the next lower priority filter. 

This filter is disabled at power-up. To enable this filter, set HTEN (ERXFCON<15>). If the filter is disabled, all frames will be passed on to the next lower priority filter, regardless of destination address or Hash Table register values. 

### **10.9 Hash Table Collection Filter** 

The Hash Table filter accepts frames based on their destination address, and is configurable for up to 64 different hash values. This filter allows the device to accept frames for multiple destination addresses (without accepting all Not-Me traffic as described in **Section 10.6 “Not-Me Unicast Collection Filter”** ). It can also be used to accept traffic for one or more specific Multicast groups (without accepting all Multicast traffic as described in **Section 10.7 “Multicast Collection Filter”** ). Note that Hash Table collisions are possible, so applications should still verify the MAC address of accepted frames. This filter simply reduces the amount of incoming traffic for these applications. 

The filter performs a 32-bit CRC over the six destination address bytes in the packet, using the polynomial, 4C11DB7h. From the resulting 32-bit binary number, a 6-bit value is taken from bits<28:23>. This value, in 

#### **EXAMPLE 10-1: DERIVING A HASH TABLE LOCATION** 

##### **Packet Destination Address:** 

01-00-00-00-01-2C (hex) 

##### **Result of CRC-32 with 4C11DB7h:** 

```
1101 1010 0000 1011 0100 0101 0111 0101
```

(binary) 

##### **Pointer Derived from bits<28:23> of CRC Result:** 

`110100` (binary) or 34 (hex) 

##### **Corresponding Hash Table Location:** 

EHT4<4> 

#### **TABLE 10-1: BIT ASSIGNMENTS IN HASH TABLE REGISTERS** 

|**Register**||||||**B**|**it Num**|**bers i**|**n Has**|**h Tabl**|**e**||||||
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||**15**|**14**|**13**|**12**|**11**|**10**|**9**|**8**|**7**|**6**|**5**|**4**|**3**|**2**|**1**|**0**|
|EHT1|0F|0E|0D|0C|0B|0A|09|08|07|06|05|04|03|02|01|00|
|EHT2|1F|1E|1D|1C|1B|1A|19|18|17|16|15|14|13|12|11|10|
|EHT3|2F|2E|2D|2C|2B|2A|29|28|27|26|25|24|23|22|21|20|
|EHT4|3F|3E|3D|3C|3B|3A|39|38|37|36|35|34|33|32|31|30|



DS39935C-page 100 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

### **10.10 Magic Packet™ Collection Filter** 

The Magic Packet filter scans all packet contents for a Magic Packet pattern for the local MAC address. If a valid Magic Packet pattern is found, then the frame will be accepted. The Magic Packet pattern consists of a sync pattern of six FFh bytes, followed by the MAC address of the station the Magic Packet is intended for, repeated 16 times. See Figure 10-2 for a sample Magic 

Packet. This pattern may be located anywhere within the packet. Other fields in the packet, such as the destination address or bytes preceding or following the Magic Packet pattern, are ignored. 

This filter is disabled at power-up. To enable this filter, set MPEN (ERXFCON<14>). If the filter is disabled or the received packet is not a Magic Packet, the frame will be passed to the next lower priority filter. 

**FIGURE 10-2: SAMPLE MAGIC PACKET™ FORMAT** 

|**Rec**<br>**D**|**eived**<br>**ata**|**Field**|**Comments**|
|---|---|---|---|
|FF FF FF|FF FF FF|Destination Address||
|00 01 1A|00 CA FE|Source Address||
|08 00||Type/Length||
|09 0A 0B|0C 0D<br>0E|||
|FF FF FF|FF FF 00|||
|FF FF FF|FF FF FF||Sync Pattern|
|00 04 A3|11 23 33|||
|00 04 A3|11 23 33|||
|00 04 A3|11 23 33|||
|00 04 A3|11 23 33|||
|00 04 A3|11 23 33|||
|00 04 A3|11 23 33|||
|00 04 A3|11 23 33|||
|00 04 A3|11 23 33|Data|Sixteen Reeats of|
|00 04 A3|11 23 33||p<br>the MAADR MAC Address|
|00 04 A3|11 23 33|||
|00 04 A3|11 23 33|||
|00 04 A3|11 23 33|||
|00 04 A3|11 23 33|||
|00 04 A3|11 23 33|||
|00 04 A3|11 23 33|||
|00 04 A3|11 23 33|||
|19 1A 1B|1C 1D<br>1E|||
|EF 54 32|10|FCS||



DS39935C-page 101 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

### **10.11 Pattern Match Collection Filter** 

The Pattern Match filter accepts frames that match or do not match a specific pattern. This filter is useful for accepting frames that contain expected data sequences. 

Pattern matching is accomplished by choosing a 64-byte window within the first 128 bytes of a frame, then selecting some or all of those bytes for a checksum calculation. The checksum algorithm is the same as the TCP/IP checksum calculation described in **Section 14.2 “Checksum Calculations”** . This checksum is then compared to the EPMCS register and the result is optionally negated by the NOTPM (ERXFCON<12>) flag. 

The Pattern Match filter’s control bits, PMEN<3:0> (ERXFCON<11:8>), differ from all other filters in that there are multiple options. The output of the above match can be ANDed with several other conditions. This adds significant flexibility to the filter as it can require both a Pattern Match (or non-match) and other criteria (such as a Broadcast frame or Hash Table match). 

To use the Pattern Match filter, the host controller must first program the Pattern Match Offset (EPMO) to select the 64-byte window to be used. Setting this register to 0000h selects the first 64 bytes of the frame, beginning with the first byte of the destination address. Setting 0006h selects byte numbers, 6 through 69, beginning with the first byte of the source address. This window must fall within the first 128 bytes of a frame; the offset value of 1 is not supported, thus, the valid values for EPMO are 0, 2-63. 

Note that if the frame length is short enough so that the entire window would not exist in the frame, the filter will automatically fail to match. This is true even if the corresponding mask bits are all ‘ `0` ’. 

Then, the host must select the Pattern Match mask bytes by using the EPMM registers. Within this 64-byte window, each byte can be selectively included or excluded from the checksum computation by setting or clearing the respective bit in the Pattern Match mask. A bit set to ‘ `1` ’ indicates that the byte is to be included. Data bytes with corresponding mask bits set to ‘ `0` ’ are completely removed for the purpose of the checksum calculation (as opposed to treating the data bytes as zero). 

Next, write the expected checksum to the EPMCS register. To select frames that match the checksum, clear NOTPM (ERXFCON<12>). To select only frames that fail to match the checksum, set NOTPM to ‘ `1` ’. Finally, set the PMEN bits to ‘ `0001b` ’ to require only the Pattern Match criteria, or one of the other values to add additional conditions. 

For example, to filter all frames having a particular source MAC address of 00-04-A3-FF-FF-FF: 

1. Program the Pattern Match offset to 0000h. 

2. Set bits, 6-11, of EPMM1 (assuming all other mask bits are ‘ 0 ’). 

3. Program the EPMCS register with a checksum value of 5BFCh. 

4. Clear NOTPM to require an exact match. 

Note that the offset is not programmed to 0006h and the EPMM1<5:0> bits are not set; the checksum would still be 5BFCh. However, in this second case, frames less than 70 bytes would never meet the Pattern Match criteria because there would not be a complete 64-byte window beginning at offset position, 0006h. Another example of a Pattern Match filter is illustrated in Figure 10-3. 

The Pattern Match Collection filter is disabled at power-up. Because this filter has the lowest priority of all receive filters, if this filter is disabled or the packet does not meet the configured Pattern Match criteria, the packet is automatically discarded. 

### **10.12 Promiscuous Mode** 

To accept all incoming frames regardless of content (Promiscuous mode), set the CRCEN, RUNTEN, UCEN, NOTMEEN and MCEN bits. Disable all other filters. 

To accept absolutely all recognizable Ethernet frames, including those with errors, set PASSALL (MACCON1<1>) to ‘ `1` ’ and set UCEN, NOTMEEN and MCEN in ERXFCON. 

In any mode, frames which cannot fit in the receive buffer, or would cause the PKTCNT field (ESTAT<7:0>) to overflow, are still discarded. 

DS39935C-page 102 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### **FIGURE 10-3: SAMPLE PATTERN MATCH FORMAT** 

**Input Configuration:** EPMO = 0006h EPMM4:EPMM1 = 0000000000001F0Ah EPMCS = 563Fh **Field DA SA Type/Length Data FCS** Received Data 11 22 33 44 55 66   77 88 99 AA BB CC 00  5A 09  0A  0B  0C 0D . . . 40 . . .  FE 45 23 01 Byte # 0   1   2   3   4   5     6   7   8   9   10  11    12   13        14  15  16  17  18 . . . 69 . . . Bytes used for Checksum Computation 64-Byte Window used for Pattern Match 

Values used for Checksum Computation = {88h, AAh, 09h, 0Ah, 0Bh, 0Ch, 0Dh, 00h} (00h padding byte added by hardware) 

**Note:** Received data is shown in hexadecimal. Byte numbers are shown in decimal format. 

DS39935C-page 103 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### **NOTES:** 

DS39935C-page 104 

 2010 Microchip Technology Inc. 

