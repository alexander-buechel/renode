<!-- Chapter: 11.0 Flow Control | pages 107-110 -->

**ENC424J600/624J600** 

# **11.0 FLOW CONTROL** 

Flow control provides a mechanism for network stations to temporarily stop transmission of data to themselves. This feature is commonly used to prevent buffer overruns while receiving data. 

ENC424J600/624J600 devices are capable of both automatic and manual flow control. The hardware can advertise when it is temporarily unable to receive data and delay transmissions when a remote system does the same. Flow control is supported for both full and half-duplex links. It can either be initiated manually by software, or configured to enable automatically when insufficient space remains in the receive buffer memory. 

Flow control operation is configured by the FCOP<1:0> bits (ECON1<7:6>), the AUTOFC bit (ECON2<7>), the RXPAUS and PASSALL bits (MACON1<2:1>), and the EPAUS and ERXWM registers in some modes. 

**Note:** Flow control is an optional portion of the IEEE 802.3 specification and may not be implemented on all remote devices. 

## **11.1 Modes of Operation** 

Flow control operation differs between full and half-duplex links. Both modes are supported, but it is important to understand the difference before enabling flow control in an application. 

### 11.1.1 HALF-DUPLEX MODE 

When the link is operating in Half-Duplex mode, flow control operates by jamming the network. The node wishing to inhibit transmissions to itself sends a preamble pattern of alternating ones and zeros (55h) on the medium; this is also known as asserting back pressure on the link. Since the link is operating under Half-Duplex mode, all connected nodes must wait before transmitting. If a node does transmit, compliant nodes will detect the collision and wait until the jamming stops to retransmit. This effectively jams the network until flow control is disabled. 

If a frame is to be transmitted while flow control is enabled, the ENCX24J600 will stop jamming, wait the standard Inter-Packet Gap (IPG) delay, then attempt to transmit. Because all traffic was previously jammed, several nodes may begin transmitting and several collisions may occur. The hardware will transmit and resume jamming as soon as possible, but it is feasible for other nodes to transmit packets before this happens. This limitation of flow control in half-duplex operation cannot be avoided. 

Given the detrimental effect that back pressure based flow control inflicts on a network, along with the possible lack of effectiveness, it is recommended that flow control be avoided in Half-Duplex mode unless the application is used in a closed network environment with proper testing. 

When operating in Half-Duplex mode, setting FCOP<1:0> to ‘ `00` ’ disables the flow control. Any other combination enables flow control and causes the device to jam the network. 

### 11.1.2 FULL-DUPLEX MODE 

Flow control for full-duplex links is much more robust. Instead of jamming the network, a station can send a pause control frame to the remote system. The pause frame is directed to a special Multicast destination address (01-08-C2-00-00-01) and indicates how long the remote node should wait before transmitting again. This time is expressed in units of pause quanta, where one pause quanta is equal to 512 bit times. 

While a station is silenced or paused, reception is still enabled. If another pause control frame arrives, any previous value is discarded and the timer restarts using the new pause time value. If the received control frame has a timer value of zero, the pause is terminated and transmission resumes immediately. 

When operating in Full-Duplex mode, each combination of FCOP<1:0> has a different effect on transmitting control frames. These combinations are discussed in **Section 11.2.1 “Manual Flow Control”** . 

### 11.1.3 TRANSMITTING AND RECEIVING PAUSE CONTROL FRAMES 

The ENCX24J600 automatically processes incoming pause control frames without application intervention. When a pause control frame is received, the MAC internally sets the pause timer. Transmission is inhibited while the timer is active. If an application attempts to transmit a packet during this time, the transmission logic will stall until the time expires (i.e., TXRTS will stay set for longer than normal). 

Pause control frames are normally filtered out by the MAC and are not written to the receive buffer. Setting the PASSALL bit (MACON1<1>) alters this behavior and causes these frames to pass through the receive filters. If the frame is accepted, it will be written to the receive buffer. However, setting PASSALL will also cause the MAC to not process the pause control frame. The transmission logic will allow immediate transmission without regard to the remote pause requests. 

Before using either automatic or manual flow control, set the pause time value with the EPAUS register. This value controls the pause time value that is transmitted with each pause control frame. Each unit of pause quanta in this register is equal to 512 bit times. 

DS39935C-page 105 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

## **11.2 Manual and Automatic Flow Control** 

**Note:** When flow control is used in conjunction with auto-negotiation, also set the ADPAUS bits (PHANA<11:10>) to ‘ `01` ’ during initialization. See **Section 12.0 “Speed/Duplex Configuration and Auto-Negotiation”** for more information. 

### 11.2.1 MANUAL FLOW CONTROL 

Manual flow control is enabled by default on device power-up and whenever the AUTOFC bit (ECON2<7>) is cleared. Setting AUTOFC disables manual flow control. 

To begin manual flow control in Full-Duplex mode, set FCOP<1:0> to one of the following combinations: 

- Idle (‘ `00` ’): Flow control is disabled or Idle. 

- Single Pause (‘ `01` ’): Transmit one pause frame for the time indicated in EPAUS; automatically returns to the Idle state (‘ `00` ’). 

- Continuous Pause (‘ `10` ’): Periodically transmit pause frames using the value indicated in EPAUS for an indefinite time; must be terminated using End (‘ `11` ’). 

- End (‘ `11` ’): Transmit one pause frame with a timer of 0000h, then return to the Idle state (‘ `00` ’). 

In Half-Duplex mode, set FCOP<1:0> to ‘ `10` ’ to begin flow control and to ‘ `00` ’ to terminate flow control. 

### 11.2.2 AUTOMATIC FLOW CONTROL 

When the AUTOFC bit is set, the ENCX24J600 automatically initiates flow control operation when the amount of data in the receive buffer crosses an upper threshold value. Flow control automatically terminates once the amount of pending data shrinks below a lower threshold. These thresholds, or “watermarks”, are determined by the upper and lower bytes (respectively) of the Receive Watermark register, ERXWM. These thresholds represent 96-byte blocks. 

For example, setting the RXFWM bits to 20h and the RXEWM bits to 10h initiates flow control when more than 3072 bytes of data are present in the buffer. Flow control terminates when fewer than 1536 bytes of data are in the buffer. 

In Automatic mode, the value of FCOP<1:0> is controlled by the device and must not be changed by software. These bits, however, can be used as status bits to determine what state the automatic flow control engine is in. A value of ‘ `10` ’ indicates flow control is active, while ‘ `00` ’ indicates that flow control is Idle. 

To use automatic flow control: 

1. Set the EPAUS register to indicate how many pause quanta should be specified in each control frame. It is recommended that the default value be used. 

2. Set RXFWM<7:0> (ERXWM<15:8>) to indicate when flow control is to begin. When this number of 96-byte blocks is consumed in the receive buffer, the device considers its receive buffer to be full and initiates flow control. Use the default value of 16 if the full threshold is to be set at 1536 bytes. 

3. Set RXEWM<7:0> (ERXWM<7:0>) to indicate when flow control is to end. When the number of occupied 96-byte blocks falls below this level, the device considers its receive buffer to be empty enough to receive more data. Use the default value of 15 if the empty threshold is to be set at 1440 bytes. 

4. Set AUTOFC (ECON2<7>) to give control of the FCOP<1:0> bits to the automatic flow control hardware. 

**Note:** Setting RXFWM to be equal to RXEWM (i.e., no hysteresis between full and empty) is not permitted. For automatic flow control to operate correctly, RXEWM must always be at least one less than RXFWM, implying at least 96 bytes of hysteresis. 

DS39935C-page 106 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

### **REGISTER 11-1: MACON1: MAC CONTROL REGISTER 1** 

|R/W-x|R/W-0<br>U-0<br>U-0|R/W-0|R/W-0|R/W-0<br>R/W-0|
|---|---|---|---|---|
|r|r<br>—<br>—|r|r|r<br>r|
|bit 15||||bit 8|
|U-0|U-0<br>U-0<br>R/W-0|R/W-1|R/W-1|R/W-0<br>R/W-1|
|—|—<br>—<br>LOOPBK|r|RXPAUS|PASSALL<br>r|
|bit 7||||bit 0|
|**Legend:**|||||
|R = Readab|le bit<br>W = Writable bit|U = Unimple|mented bit, rea|d as ‘0’|
|-n = Value a|t POR<br>‘1’ = Bit is set|‘0’ = Bit is cle|ared|x = Bit is unknown|
|bit 15-14|**Reserved:**Write as ‘`0`’||||
|bit 13-12|**Unimplemented:**Read as ‘`0`’||||
|bit 11-8|**Reserved:**Write as ‘`0`’||||
|bit 7-5|**Unimplemented:**Read as ‘`0`’||||
|bit 4|**LOOPBK:**MAC Loopback Enable bit<br>`1`= Transmitted packets are looped back in<br>`0`= Normal operation|side the MAC|before reachin|g the PHY|
|bit 3|**Reserved:**Write as ‘`1`’||||
|bit 2|**RXPAUS:**Pause Control Frame Reception<br>`1`= Inhibit transmissions when pause contr<br>`0`= Ignore pause control frames which are|Enable bit<br>ol frames are r<br>received|eceived (norm|al operation)|
|bit 1<br>bit 0|**PASSALL:**Pass All Received Frames Ena<br>`1`= Control frames received by the MAC ar<br>`0`= Control frames are discarded after bein<br>**Reserved:**Write as ‘`1`’|ble bit<br>e written into t<br>g processed b|he receive buff<br>y the MAC (nor|er if not filtered out<br>mal operation)|



DS39935C-page 107 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

### **NOTES:** 

DS39935C-page 108 

 2010 Microchip Technology Inc. 

