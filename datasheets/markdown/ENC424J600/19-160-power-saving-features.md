<!-- Chapter: 16.0 Power-Saving Features | pages 139-142 -->

**ENC424J600/624J600** 

## **16.0 POWER-SAVING FEATURES** 

Due to the high bandwidth and long cable length requirements, Ethernet applications can utilize a significant amount of power. ENC424J600/624J600 devices include power-down and PHY power management features to assist low-power applications. While features cannot completely mitigate power requirements, they can help reduce power consumption when the Ethernet interface is not needed. 

### **16.1 General Power-Down** 

The ENCX24J600 may be placed in Power-Down mode through the command interface. In this mode, the device will no longer be able to transmit or receive any packets or perform DMA operations. However, most registers, and all buffer memories, retain their states and remain accessible by the host controller. The clock driver also remains operational, leaving the CLKOUT function unaffected. However, the MAC/MII and PHY registers all become inaccessible, and the PHY registers lose their current states. 

To power-down the Ethernet interface: 

1. Turn off the Modular Exponentiation and AES engines by clearing CRYPTEN (EIR<15>). 

2. Turn off packet reception by clearing RXEN (ECON1<0>). 

3. Wait for any in-progress receptions to complete by polling RXBUSY (ESTAT<13>) until it is clear. 

4. Wait for any current transmission operation to complete by verifying that TXRTS (ECON1<1>) is clear. 

5. Power-down the PHY by setting the PSLEEP bit (PHCON1<11>). 

6. Power-down the Ethernet interface by clearing ETHEN and STRCH (ECON2<15,14>). Disabling the LED stretching behavior is necessary to ensure no LEDs get trapped in a perpetually illuminated state in the event they are being stretched on when ETHEN is cleared. 

After leaving Sleep mode, there will be a delay of several hundred milliseconds before a new link is established. If the host controller attempts to transmit any Ethernet packets before the link is established, the PHY will suppress the transmission onto the wire to avoid interfering with auto-negotiation or violating IEEE 802.3 standards. The link status can be monitored through the Link Change Interrupt Flag, LINKIF (EIR<11>), and PHYLNK status bit (ESTAT<8>). 

### **16.2 Energy Detect Power-Down** 

ENC424J600/624J600 devices also support an Energy Detect Power-Down mode. In this mode, the PHY remains powered down until a signal is detected on the Ethernet interface. While no packets can be sent or received, the internal PHY configuration is maintained. This is useful for applications in which the Ethernet cable may not always be connected, but need to automatically activate when a network cable is attached by the user and a link partner is detected. 

When a signal is detected on the Ethernet medium, the EDSTAT flag (PHCON2<1>) is set. 

To enable Energy Detect Power-Down mode, set the EDPWRDN bit (PHCON2<13>). The PHY automatically powers up and down based on the value of EDSTAT. When in Energy Detect Power-Down, the host microcontroller should monitor the Ethernet link status via the LINKIF interrupt flag and PHYLNK status bit. When linked, it should set ETHEN and STRCH (ECON2<15,14>) and begin using the network interface as normal. When unlinked, it should clear ETHEN and STRCH to save power. To resume normal operation, clear EDPWRDN. While the PHY is in Energy Detect Power-Down mode, the transmit logic will indefinitely hold off transmissions when unlinked. Therefore, if the application attempts to transmit a packet by setting TXRTS (ECON1<1>), this bit may not clear itself or cause a transmit interrupt to occur until the user plugs the device into another link partner. 

To resume normal operation, the PHY registers need to be reconfigured after wake-up. The typical restart sequence is: 

1. Wake-up the Ethernet interface by setting ETHEN and STRCH (ECON2<15,14>). 

2. Wake-up the PHY by clearing PSLEEP (PHCON1<11>). Care should be taken to modify only the PSLEEP bit. 

3. Restore receive capabilities by setting RXEN (ECON1<0>). 

DS39935C-page 137 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

A device in Energy Detect Power-Down mode does not transmit link pulses, but passively listens for the remote link partner to transmit a signal in order to wake the device. If the remote device is also in a similar Passive Listening mode, neither device will wake-up. This should not cause problems for normal Ethernet equipment, such as switches and routers, but may raise concerns if two embedded devices using this feature will be connected directly. 

**Note:** Through compatibility testing, it has been observed that some 3rd party Ethernet products do not transmit link pulses that are compliant with the IEEE 802.3 standard timing requirements. For such devices, the ENCX24J600 PHY energy detect feature may be unable to wake-up. Before enabling Energy Detect PowerDown, application designers should weigh the compatibility risks of using this feature, and where possible, implement a means of disabling it by the end product user. 

### **16.3 External Power-Down** 

For applications that are extremely power-sensitive and have no need for memory or register retention, it may be useful to control the device using an external power-down circuit. This allows the host controller to completely remove power from the device. External power-down circuitry can be designed with either a MOSFET on the power supply pins, or by using a regulator with output enable capabilities. 

Keep in mind that an externally controlled powerdown will require the ENCX24J600 to be completely re-initialized, as described in **Section 8.0 “Initialization”** . 

DS39935C-page 138 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### **REGISTER 16-1: PHCON2: PHY CONTROL REGISTER 2** 

|R/W-0|R/W-0<br>R/W-0<br>R/W-0|R/W-0|R/W-0|R/W-0<br>R/W-0|
|---|---|---|---|---|
|r|r<br>EDPWRDN<br>r|EDTHRES|r|r<br>r|
|bit 15||||bit 8|
|R/W-0|R/W-0<br>R/W-0<br>R/W-0|R/W-0|R/W-0|R-1<br>R/W-0|
|r|r<br>r<br>r|r|FRCLNK|EDSTAT<br>r|
|bit 7||||bit 0|
|**Legend:**|||||
|R = Readabl|e bit<br>W = Writable bit|U = Unimplem|ented bit, read|as ‘0’|
|-n = Value at|POR<br>‘1’ = Bit is set|‘0’ = Bit is clea|red|x = Bit is unknown|
|bit 15-14|**Reserved:**Write as ‘`0`’, ignore on read||||
|bit 13|**EDPWRDN:**Energy Detect Power-Down<br>`1`= Energy detect power-down enabled.<br>of EDSTAT.<br>`0`= Energy detect power-down disabled.|Enable bit<br>PHY automatical<br>Use this setting f|ly powers up<br>or maximal co|and down based on the state<br>mpatibility.|
|bit 12|**Reserved:**Write as ‘`0`’, ignore on read||||
|bit 11|**EDTHRES:**Energy Detect Threshold Con<br>`1`= Less energy is required to wake the P<br>`0`= Normal energy detect threshold|trol bit<br>HY from energy|detect power-|down|
|bit 10-3|**Reserved:**Write as ‘`0`’, ignore on read||||
|bit 2|**FRCLNK:**Force Link Control bit<br>`1`= Force immediate link up, even when<br>`0`= Normal operation|no link partner is|present (100|Mbps operation only)<sup>**(1)**</sup>|
|bit 1|**EDSTAT:**Energy Detect Status bit<br>`1`= Energy detect circuit has detected en<br>`0`= No energy has been detected on the|ergy on the TPIN<br>TPIN+/- pins with|+/- pins within<br>in the last 25|the last 256 ms<br>6 ms|
|bit 0|**Reserved:**Write as ‘`0`’, ignore on read||||



**Note 1:** Intended for testing purposes only. Do not use in 10 Mbps operation. 

DS39935C-page 139 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### **NOTES:** 

DS39935C-page 140 

 2010 Microchip Technology Inc. 

