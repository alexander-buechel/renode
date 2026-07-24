<!-- Chapter: 7.0 Reset | pages 75-76 -->

**ENC424J600/624J600** 

# **7.0 RESET** 

ENC424J600/624J600 differentiates between five types of Resets: 

- Power-on Reset (POR) 

- System Reset 

- Transmit Only Reset 

- Receive Only Reset 

- PHY Subsystem Reset 

A simplified block diagram of the on-chip Reset circuit is shown in Figure 7-1. 

## **7.1 Power-on Reset** 

Power-on Reset occurs when VDD rises above VPOR. This allows the device to start in the initialized state when VDD is adequate for the device’s digital logic to operate correctly. The POR circuitry is always enabled. 

To ensure proper POR operation, the application circuit must meet the specified minimum rise rate of VDD (SVDD, DC parameter D003). 

After a Power-on Reset, the contents of the SRAM buffer and cryptographic memories are unknown. However, all registers will be loaded with their specified Reset values. The PHY and other logic should still not be accessed immediately after the POR. See **Section 8.1 “Reset”** for the recommended Reset procedure. 

## **7.2 System Reset** 

A System Reset reverts all registers back to their default Reset values, with the exception of COCON<3:0> (ECON2<11:8>), which controls the frequency output on CLKOUT. All transmit, receive, MAC, PHY, DMA and cryptographic logic are reset. Additionally, if the SPI interface is used, the current internal bank selection is reset to Bank 0. The packet buffer, cryptographic memories and the PSP address latch used in Multiplexed Parallel modes are unaffected by a System Reset. 

To initiate a System Reset, set the ETHRST bit (ECON2<4>). The bit is automatically cleared by hardware. After setting ETHRST, a delay of 25 s is required before the ENCX24J600 can be accessed again through the SPI or PSP interfaces. Additionally, all PHY registers and status bits derived from the PHY should not be accessed or used for an additional period of 256 s. 

A System Reset does not cause the SPISEL and PSPCFGx pin states to be relatched. Therefore, the currently selected controller interface remains available after issuing a System Reset and waiting the required 25 s. 

**FIGURE 7-1:** 

### **ON-CHIP RESET CIRCUIT** 



<!-- Start of picture text -->
Reset I/O Interface<br>and CLKOUT<br>POR<br>Reset SFRs and<br>System Reset SPI Bank Select<br>(ETHRST)<br>Reset TX<br>Transmit Reset<br>(TXRST)<br>Reset RX<br>Receive Reset<br>(RXRST)<br>Reset PHY<br>PHY Reset<br>(PRST)<br><!-- End of picture text -->

DS39935C-page 73 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

## **7.3 Transmit Only Reset** 

A Transmit Only Reset is performed by setting the TXRST bit (ECON2<6>). The transmit logic is held in Reset until the bit is cleared. Any pending transmission is aborted and TXRTS (ECON1<1>) is cleared. To resume normal operation, clear the TXRST bit. 

Both the POR and System Resets automatically perform a Transmit Reset, so this step does not need to be performed after a System or Power-on Reset. Only the transmit logic is affected by this operation. Other register and control blocks are not affected by this event. 

## **7.4 Receive Only Reset** 

A Receive Only Reset is performed by setting the RXRST bit (ECON2<5>). The receive logic is held in Reset until the bit is cleared. Any packet being received is aborted and RXEN (ECON1<0>) is cleared. To resume normal operation, clear the RXRST bit. 

## **7.5 PHY Subsystem Reset** 

The PHY module may be reset by setting the PRST bit (PHCON1<15>). The PHY register contents all revert to their default values. 

Unlike the Transmit and Receive Only Resets, the PHY cannot be removed from Reset immediately after setting PRST. The PHY requires a delay, after which the hardware automatically clears the PRST bit. It is recommended that, after issuing a Reset, the host controller polls PRST and waits for it to be cleared by hardware before using the PHY. 

The POR and System Resets automatically perform a PHY Reset, so this step does not need to be performed after a System or Power-on Reset. Only the PHY is affected by this operation. Other register and control blocks are not affected by this event. 

Both the POR and System Resets automatically perform a Receive Reset, so this step does not need to be performed after a System or Power-on Reset. Only the receive logic is affected by this operation. Other register and control blocks are not affected by this event. 

Following a Receive Only Reset, it is necessary to manually reconfigure the RX SFRs for normal receive operation again. For example, applications must clear the PKTCNT field in ESTAT by setting the PKTDEC bit (ECON1<8>) enough times for the count to reach zero. Similarly, applications must reset the ERXST and ERXTAIL Pointers before enabling reception again with the RXEN bit. 

DS39935C-page 74 

 2010 Microchip Technology Inc. 

