<!-- Chapter: 5.0 Parallel Slave Port Interface (PSP) | pages 53-72 -->

**ENC424J600/624J600** 

## **5.0 PARALLEL SLAVE PORT INTERFACE (PSP)** 

ENC424J600/624J600 devices are designed to interface directly with the parallel port available on many microcontrollers, including the Parallel Master Port (PMP) available on many Microchip PIC<sup>®</sup> microcontrollers. The Parallel Slave Port interface is highly flexible, and can communicate using either Intel<sup>®</sup> or Motorola<sup>®</sup> formats for read and write control strobes. In the event that a parallel port is not available on the host microcontroller, a software-managed parallel interface derived from general purpose I/O pins can be used. 

When the PSP interface is enabled, the ENCX24J600 functions as a slave device on the parallel bus. The host controller must be configured to generate the destination or target address on the slave device, as well as the necessary port control signals. 

### **5.1 Physical Implementation** 

The PSP interface is mutually exclusive with the serial interface. To enable the PSP and disable the SPI, tie the INT/SPISEL pin to Vss through an external resistor. 

The PSP interface can use from 12 to 34 pins, depending on the device pin count and the PSP operating mode. There are up to eight modes, covering the permutations of data widths, data/address multiplexing and bus strobe formats. The modes are selected by 

tieing each of the PSPCFG<4:0> pins to either VDD or VSS. The available combinations along with relative performance metrics are summarized in Table 5-1. Additional information on physical connections are provided in **Section 2.7.2 “PSP”** . 

In PSP mode, the CS/CS pin becomes the active-high Chip Select (CS) pin. A weak internal pull-down is automatically connected to the pin when the PSP interface is selected, preventing the pin from floating to an indeterminate state when an external Chip Select signal is absent. 

When CS is in the inactive (logic-low) state, the AD15 (64-pin devices only) and AD<14:0> pins are placed in a high-impedance state and are 5V tolerant. This allows the ENCX24J600 to share a single parallel bus with other slave devices that function the same way while deselected. All other PSP pins, including the A<14:0> pins (64-pin devices only) and the port control strobes, are 5V tolerant inputs at all times. Inputs on these pins are ignored while the chip select pin is at logic low. 

Unlike the SPI port, the use of chip select is optional with the PSP. The CS pin can be tied permanently to VDD if the parallel bus is not shared with other slave devices. This saves one I/O pin from the host controller while leaving the ENCX24J600 in a perpetually selected state. 

**TABLE 5-1: OPERATING MODES SUPPORTED BY THE PSP INTERFACE** 

|**PSP**<br>**Mode**|**Availa**<br>**44-pin**|**bility**<br>**64-pin**|**# Pi**<br>**Min**|**ns**<sup>**(1)**</sup><br>**Max**|**Data**<br>**Width**|**Address/Data**<br>**Multiplexing**|**Control Lines**|**Theoretical**<br>**Performance**<br>**@ 10 MHz**<br>**(Mbit/s)**|
|---|---|---|---|---|---|---|---|---|
|1||X|19|26|8 bit|No|CS, RD, WR|80|
|2||X|19|26|8 bit|No|CS, EN, R/W|80|
|3||X|26|34|16 bit|No|CS, RD, WRL, WRH|160|
|4||X|26|34|16 bit|No|CS, R/W<br>, B0SEL, B1SEL|160|
|5|X|X|12|19|8 bit|Yes|AL, CS, RD, WR|<80|
|6|X|X|12|19|8 bit|Yes|AL, CS, EN, R/W|<80|
|9||X|19|21|16 bit|Yes|AL, CS, RD, WRL, WRH|<80|
|10||X|19|21|16 bit|Yes|AL, CS, R/W<br>, B0SEL,<br>B1SEL|<80|



**Note 1:** Includes only address, data and port control strobes. INT/SPISEL and PSPCFG pins used for mode configuration are not included. 

DS39935C-page 51 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

### **5.2 Using the PSP Interface** 

Unlike the serial interface, the PSP interface does not use opcodes or a command architecture to control the device. Instead, the memory space is accessed directly using the addressing schemes described in **Section 3.1.2 “PSP Interface Maps”** . Control SFRs are read and written to directly, or manipulated through their accompanying Bit Set and Bit Clear registers. 

In 16-bit modes, each address (from 0 to 16,384) points to a different word. The individual write high and write low strobes allow the upper or lower byte of each word to be written individually. 

#### 5.2.1 DIRECT AND INDIRECT SRAM BUFFER ACCESS 

Direct addressing allows the host controller to access all SFRs and SRAM buffer addresses in the ENCX24J600 memory space directly. This provides the greatest flexibility and speed for accessing the SRAM buffer. However, this configuration requires up to 15 address pins to be driven by the host controller. This may be prohibitive in smaller, pin-constrained applications. 

In Modes 1 through 6, it is possible to conserve six address pins by tying them to VDD. In this configuration, only the addresses corresponding to the SFR area of the memory space can be directly addressed. The SRAM buffer memory can still be accessed, but only through the EGPDATA, ERXDATA and EUDADATA data windows in the SFR space, described in **Section 3.5.5 “Indirect SRAM Buffer Access”** . 

Indirect buffer access works well for Multiplexed modes, such as PSP Modes 5, 6, 9 and 10. In these modes, the auto-incrementing feature of the Data Window Pointers allows access to the buffer at speeds similar to byte-wise demultiplexed access, since a separate address phase in not required for each byte. 

The 8-Bit PSP modes have separate addresses for the low and high bytes of each register. Since these modes, therefore, have a “longer” memory space (i.e., more individual addresses), indirect access requires 9 lines to address all registers between 7E00h and 7FFFh. In contrast, the 16-bit modes require only 8 lines to address all of the registers in their SFR range (3F00h to 3FFFh). Even so, using indirect access still saves six pins in either data width: AD<14:9> in 8-bit modes and AD<13:8> in 16-bit modes. 

In 8-bit modes, the address latch is implemented on all of the AD pins. In 16-bit modes, the address latch is implemented for only the AD<13:0> pins. Because it spans all required address lines, it is necessary to present the desired address to the ENCX24J600 for only a brief period while strobing the Address Latch (AL) pin. On 8-bit interfaces, where AD<14:8> are used exclusively for addressing, it is not necessary to drive these upper address lines with a valid address continually through read and write operations. 

During operation, strobing the AL pin high and then low causes the address presented on the AD pins to be saved to the address latch. The address is retained for all future read and write operations. It is retained until either a POR event occurs or a subsequent write to the address latch occurs by restrobing AL. This allows multiple read and write requests to take place to the same address, without requiring multiple address latching operations. 

The address latch does not auto-increment after accesses. However, by using the indirect buffer access method, it is possible to sequentially read or write an entire array of sequential SRAM locations without updating the address latch. 

#### 5.2.3 WRITE SELECT PINS 

The 16-Bit PSP modes make use of either two write pins (WRL and WRH), or a R/W select and two Byte Lane (B0SEL and B1SEL) controls. When writing to the device, these pins allow the host controller to instruct whether to write only the low byte, only the high byte or both bytes. 

If only one write select pin is available on the host controller, the high and low selection pins may be tied together to create a single 16-bit write strobe. When this is done, only word writes are possible. However, the host controller can still write single bytes when accessing the SRAM buffer through the EGPDATA, ERXDATA or EUDADATA Window registers, which always perform 8-bit accesses. 

#### 5.2.4 UNUSED INTERFACE PINS 

Any unused PSP pins are placed in a high-impedance state, regardless of the state of the CS pin. For maximum ESD performance, it is recommended that unused interface pins not be allowed to float. Instead, it is recommended that unused interface pins be tied to either VSS or VDD. 

#### 5.2.2 ADDRESS LATCHING 

In Multiplexed Address/Data modes (PSP Modes 5 through 10), the ENCX24J600 implements an internal address latch. This allows a reduction in the total number of interface pins by multiplexing the data and addresses that need to be communicated onto a single bus. 

DS39935C-page 52 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### 5.2.5 PERFORMANCE CONSIDERATIONS 

When using a 16-bit data bus width, all registers and direct access to SRAM can be accomplished through 16-bit accesses. Therefore, these modes are potentially twice as fast as their 8-bit equivalent parallel mode. However, accesses through the hardware-managed SRAM read/write registers, EGPDATA, ERXDATA and EUDADATA, are always 8-bit regardless of the interface used. Therefore, in many applications, it will not be practically feasible to transfer 16 bits of meaningful data for all bus transfer cycles. 

When reading from the EGPDATA, ERXDATA and EUDADATA registers on an interface with a multiplexed address bus, it is possible to latch the address only once and then perform back-to-back reads or writes without performing additional address latch cycles. This can provide a significant performance improvement when sequentially reading or writing an array of data to/from the RAM. Due to this benefit, 8-Bit Multiplexed modes (Modes 5 and 6) approach the theoretical performance of the Demultiplexed PSP Modes 1 and 2. 

### **5.3 PSP Modes** 

The eight PSP modes are selected using the PSPCFG pins. The address/data bus and port control connections differ between the modes, sometimes significantly, as do the timing relationships between address/data and control signals. Each of the modes is described in detail in the following sections. 

#### 5.3.1 MODE 1 

PSP Mode 1 is an 8-bit, fully demultiplexed mode that is available on 64-pin devices only. The parallel interface consists of 8 bi-directional data pins (AD<7:0>) and 9 to 15 separate address pins (A<14:0>). To select PSP Mode 1, tie PSPCFG2, PSPCFG3 and PSPCFG4 to VSS. Figure 5-1 shows the connections required. 

This mode uses active-high Read and Write strobes (RD and WR) in conjunction with a Chip Select (CS) signal. These three pins allow the host to select the device, then signal when a read operation is desired or when valid data is being presented to be written. The AD<7:0> pins stay in a high-impedance state any time CS or RD is low. 

To perform a read operation: 

1. Raise the CS line (if connected to the host). 

2. Present the address to be read onto the address bus. 

3. Raise the RD strobe and wait the required time for the access to occur. 

When RD is raised high, the data bus begins to drive out indeterminate data for a brief period, then switches to the correct read data after the appropriate read access time has elapsed. When the RD strobe is lowered, AD<7:0> return to a high-impedance state. 

To perform a write operation: 

1. Raise the CS line (if connected to the host). 

2. Present the address onto the address bus. 

3. Present the data on the data bus. 

4. Strobe the WR signal high and then low. 

For proper operation, do not raise RD and WR simultaneously while the ENCX24J600 is selected. 

Sample timing diagrams for reading and writing data in this mode are provided in Figure 5-2 and Figure 5-3, respectively. 

DS39935C-page 53 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

**FIGURE 5-1:** 

**DEVICE CONNECTIONS FOR PSP MODE 1** 



<!-- Start of picture text -->
Host MCU ENC624J600<br>PMCSx CS (1)<br>PMRD RD<br>PMWR WR<br>6<br>PMA<14:9> A<14:9> (2)<br>9<br>PMA<8:0> A<8:0><br>8<br>PMD<7:0> AD<7:0><br>INTx (3) INT/SPISEL<br>100 k<br>PSPCFG2<br>PSPCFG3<br>PSPCFG4<br>Note 1: Use of the CS strobe from the controller is optional. If not used, tie CS to VDD.<br>2: Connect these pins when direct addressing of the entire SRAM buffer is required. Tie to VDD when only indirect<br>addressing is desired.<br><!-- End of picture text -->

- **3:** Use of the external interrupt signal to the controller is optional. 

#### **FIGURE 5-2: MODE 1 READ OPERATION TIMING (TWO BYTES)** 



<!-- Start of picture text -->
CS<br>RD TPSP1 TPSP4<br>WR<br>A<14:0> Address<14:0> Address<14:0><br>AD<7:0> Hi-Z Data<7:0> Hi-Z Data<7:0> Hi-Z<br>TPSP2 TPSP3<br>FIGURE 5-3: MODE 1 WRITE OPERATION TIMING (TWO BYTES)<br>CS TPSP5<br>RD<br>WR TPSP8 TPSP11<br>A<14:0> TPSP6 Address<14:0> TPSP9 Address<14:0><br>AD<7:0> Hi-Z TPSP7 Data<7:0> TPSP10 Data<7:0> Hi-Z<br><!-- End of picture text -->

DS39935C-page 54 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### 5.3.2 MODE 2 

PSP Mode 2 is also an 8-bit, fully demultiplexed mode that is available on 64-pin devices only. The parallel interface consists of 8 bidirectional data pins (AD<7:0>) and 9 to 15 separate address pins (A<14:0>). To select PSP Mode 2, tie PSPCFG2 and PSPCFG3 to VSS, while connecting PSPCFG4 to VDD. Figure 5-4 demonstrates connections required to use Mode 2. 

This mode uses a combined Read/Write (R/W) select, an Enable (EN) strobe pin and a separate Chip Select pin (CS). These three pins allow the host to select the device, indicate whether a read or write operation is desired and signal when valid data is being presented 

A logic high signal on the R/W pin indicates that a read operation is to be performed when the EN strobe is asserted, while a logic low indicates that a write operation is to be performed. The state of R/W only affects the data bus state when the EN signal is active. When either CS, EN or R/W is driven low, the data bus stays in a high-impedance state. 

To perform a read operation: 

1. Raise the CS line (if connected to the host). 

2. Raise the R/W signal. 

3. Present the address to be read onto the address bus. 

4. Raise the EN strobe. 

5. Wait the required time for the access to occur. 

When EN is raised high, the data bus begins to drive out indeterminate data for a brief period, then switches to the correct read data after the appropriate read access time has elapsed. When the EN strobe is lowered, the data bus pins return to a high-impedance state. 

To perform a write operation: 

1. Raise the CS line (if connected to the host). 

2. Lower the R/W signal. 

3. Present the address onto the address bus. 

4. Present the data on the data bus. 

5. Strobe the EN signal high and then low. 

Sample timing diagrams for reading and writing data in this mode are provided in Figure 5-5 and Figure 5-6, respectively. 

#### **FIGURE 5-4: DEVICE CONNECTIONS FOR PSP MODE 2** 



<!-- Start of picture text -->
Host MCU ENC624J600<br>PMCSx CS (1)<br>PMRD/PMWR R/W<br>PMENB EN<br>6<br>PMA<14:9> A<14:9> (2)<br>9<br>PMA<8:0> A<8:0><br>8<br>PMD<7:0> AD<7:0><br>INTx (3) INT/SPISEL<br>+3.3V<br>100 k<br>PSPCFG2<br>PSPCFG3<br>PSPCFG4<br><!-- End of picture text -->

- **Note 1:** Use of the CS strobe from the controller is optional. If not used, tie CS to VDD. 

   - **2:** Connect these pins when direct addressing of the entire SRAM buffer is required. Tie to VDD when only indirect addressing is desired. 

   - **3:** Use of the external interrupt signal to the controller is optional. 

DS39935C-page 55 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

**FIGURE 5-5: MODE 2 READ OPERATION TIMING (TWO BYTES)** 



<!-- Start of picture text -->
CS<br>R/W<br>EN TPSP1 TPSP4<br>A<14:0> Address<14:0> Address<14:0><br>AD<7:0> Hi-Z Data<7:0> Hi-Z Data<7:0> Hi-Z<br>TPSP2 TPSP3<br><!-- End of picture text -->

**FIGURE 5-6: MODE 2 WRITE OPERATION TIMING (TWO BYTES)** 



<!-- Start of picture text -->
CS<br>TPSP5<br>R/W<br>EN TPSP8 TPSP11<br>A<14:0> TPSP6 Address<14:0> TPSP9 Address<14:0><br>AD<7:0> Hi-Z TPSP7 Data<7:0> TPSP10 Data<7:0> Hi-Z<br><!-- End of picture text -->

DS39935C-page 56 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### 5.3.3 MODE 3 

PSP Mode 3 is a 16-bit, fully demultiplexed mode that is available on 64-pin devices only. The parallel interface consists of 16 bidirectional data pins (AD<15:0>) and 8 to 14 separate address pins (A<13:0>). To select PSP Mode 3, tie PSPCFG3 and PSPCFG4 to VSS, while connecting PSPCFG2 to VDD. Figure 5-7 shows the connections required. 

An active-high RD strobe and two Write strobes (WRH and WRL) are utilized in conjunction with a separate Chip Select (CS). These four pins allow the host to select the device, then signal when a read operation is desired or when valid data is being presented to be written on either the low byte, high byte or both. For proper operation, do not assert CS and RD while simultaneously asserting either WRL or WRH. 

In PSP Mode 3, AD<15:0> stay in a high-impedance state any time CS or RD are low. 

To perform a read operation: 

1. Raise the CS line (if connected to the host). 

2. Present the address to be read onto the address bus. 

3. Raise the RD strobe and wait the required time for the access to occur. 

When RD is raised high, the data bus begins driving out indeterminate data for a brief period, then switches to the correct read data after the appropriate read access time has elapsed. When the RD strobe is lowered, the data pins will return to a high-impedance state. 

The device always outputs a full 16 bits of data for each read request. If only 8 bits of data are required, read the data from the correct pins (AD<15:8> or AD<7:0>) and discard the remaining byte. 

To perform a write operation: 

1. Raise the CS line (if connected to the host). 

2. Present the address onto the A<13:0> address bus. 

3. If writing to the low byte of the memory location, present the data on AD<7:0>, and strobe the WRL signal high and then low. 

4. If writing to the high byte, present the data on the AD<15:8> and strobe the WRH signal. 

5. If writing a whole word, strobe both WRL and WRH simultaneously. 

Sample timing diagrams for reading and writing data in this mode are provided in Figure 5-8 and Figure 5-9, respectively. 

**FIGURE 5-7:** 

#### **DEVICE CONNECTIONS FOR PSP MODE 3** 



<!-- Start of picture text -->
Host MCU ENC624J600<br>PMCSx CS (1)<br>PMRD RD<br>PMWRL WRL<br>(2)<br>PMWRH WRH (2)<br>6<br>PMA<13:8> A<13:8> (3)<br>8<br>PMA<7:0> A<7:0><br>16<br>PMD<15:0> AD<15:0><br>INTx (4) INT/SPISEL<br>+3.3V<br>100 k<br>PSPCFG2<br>PSPCFG3<br>PSPCFG4<br><!-- End of picture text -->

- **Note 1:** Use of the CS strobe from the controller is optional. If not used, tie CS to VDD. 

   - **2:** WRL and WRH may optionally be tied together to form a 16-bit write strobe. See **Section 5.2.3 “Write Select Pins”** for details. 

   - **3:** Connect these pins when direct addressing of the entire SRAM buffer is required. Tie to VDD when only indirect addressing is desired. 

   - **4:** Use of the external interrupt signal to the controller is optional. 

DS39935C-page 57 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

**FIGURE 5-8: MODE 3 READ OPERATION TIMING (FOUR BYTES)** 



<!-- Start of picture text -->
CS<br>RD TPSP1 TPSP4<br>WRL<br>WRH<br>A<13:0> Address<13:0> Address<13:0><br>AD<15:0> Hi-Z Data<15:0> Hi-Z Data<15:0> Hi-Z<br>TPSP2 TPSP3<br><!-- End of picture text -->

**FIGURE 5-9: MODE 3 WRITE OPERATION TIMING (THREE BYTES)** 



<!-- Start of picture text -->
CS TPSP5<br>RD<br>WRL TPSP8 TPSP11<br>WRH<br>A<13:0> TPSP6 Address<13:0> TPSP9 Address<13:0><br>AD<15:0> Hi-Z TPSP7 Data<15:0> TPSP10 Data<7:0> Hi-Z<br><!-- End of picture text -->

DS39935C-page 58 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### 5.3.4 MODE 4 

PSP Mode 4 is also a 16-bit, fully demultiplexed mode that is available in 64-pin devices only. When using PSP Mode 4, the parallel interface consists of 16 bidirectional data pins (AD<15:0>) and 8 to 14 separate address pins (A<13:0>). To select PSP Mode 4, tie PSPCFG2 and PSPCFG4 to VDD, while connecting PSPCFG3 to VSS. Figure 5-10 shows the connections required. 

This mode uses a combined Read/Write (R/W) select, two Byte Select (B0SEL and B1SEL) lines and a separate Chip Select (CS) signal. These four pins allow the host to select the device, indicate whether a read or write operation is desired and signal when valid data is being presented for writing on either the low byte, high byte or both. 

A logic-high signal on R/W indicates that a read operation is to be performed when either the B0SEL or B1SEL strobe is asserted, while a logic low signal indicates that a write operation is to be performed. The state of R/W only affects the data bus state when either B0SEL or B1SEL is active. When CS is driven low, R/W is driven low, or both B0SEL and B1SEL are driven low and the data bus stays in a high-impedance state. 

To perform a read operation: 

1. Raise the CS line (if connected to the host). 

2. Raise the R/W signal. 

4. Raise one or both byte select strobes. 

When either BxSEL pin is raised high, the data bus begins driving out indeterminate data for a brief period, then switches to the correct read data after the appropriate read access time has elapsed. When B0SEL and B1SEL are both low, the data bus pins return to a high-impedance state. 

The device always outputs a full 16 bits of data for each read request, even if only one byte select is strobed. If only 8 bits of data are required, read the data from the correct pins (AD<15:8> or AD<7:0>) and discard the remaining byte. 

To perform a write operation: 

1. Raise the CS line (if connected to the host). 

2. Lower R/W. 

3. Present the address onto the address bus. 

4. If writing to the low byte of the memory location, present the data on the AD<7:0>; then strobe B0SEL high, then low. 

5. If writing to the high byte, present the data on AD<15:8> and strobe B1SEL. 

6. If writing a whole word, strobe both B0SEL and B1SEL simultaneously. 

Sample timing diagrams for reading and writing data in this mode are provided in Figure 5-11 and Figure 5-12, respectively. 

3. Present the address to be read onto the address bus. 

**FIGURE 5-10: DEVICE CONNECTIONS FOR PSP MODE 4** 



<!-- Start of picture text -->
Host MCU ENC624J600<br>PMCSx CS (1)<br>PMRD/PMWR R/W<br>PMENB0 B0SEL<br>(2)<br>PMENB1 B1SEL (2)<br>6<br>PMA<13:8> A<13:8> (3)<br>8<br>PMA<7:0> A<7:0><br>16<br>PMD<15:0> AD<15:0><br>INTx (4) INT/SPISEL<br>+3.3V<br>100 k PSPCFG2<br>PSPCFG3<br>PSPCFG4<br>Note 1: Use of the CS strobe from the controller is optional. If not used, tie CS to VDD.<br><!-- End of picture text -->

- **2:** B0SEL and B1SEL may optionally be tied together to form a 16-bit write strobe. See **Section 5.2.3 “Write Select Pins”** for details. 

- **3:** Connect these pins when direct addressing of the entire SRAM buffer is required. Tie to VDD when only indirect addressing is desired. 

- **4:** Use of the external interrupt signal to the controller is optional. 

DS39935C-page 59 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

**FIGURE 5-11: MODE 4 READ OPERATION TIMING (FOUR BYTES)** 



<!-- Start of picture text -->
CS<br>R/W<br>B0SEL TPSP1 TPSP4<br>B1SEL<br>A<13:0> Address<13:0> Address<13:0><br>AD<15:0> Hi-Z Data<15:0> Hi-Z Data<15:0> Hi-Z<br>TPSP2 TPSP3<br><!-- End of picture text -->

**FIGURE 5-12: MODE 4 WRITE OPERATION TIMING (THREE BYTES)** 



<!-- Start of picture text -->
CS<br>TPSP5<br>R/W<br>B0SEL TPSP8 TPSP11<br>B1SEL<br>A<13:0> TPSP6 Address<13:0> TPSP9 Address<13:0><br>AD<15:0> Hi-Z TPSP7 Data<15:0> TPSP10 Data<7:0> Hi-Z<br><!-- End of picture text -->

DS39935C-page 60 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### 5.3.5 MODE 5 

PSP Mode 5 is an 8-bit, partially multiplexed mode that is available on all devices. The parallel interface consists of 8 multiplexed address and data pins (AD<7:0>), plus one required high address bit (AD8) and 6 optional address-only pins (AD<14:9>). 

Selecting PSP Mode 5 differs between 44-pin and 64-pin devices, as shown in Figure 5-13. For the 44-pin ENC424J600, tie PSPCFG0 to VSS. For the 64-pin ENC624J600, tie PSPCFG1 and PSPCFG2 to VSS, and PSPCFG3 to VDD. 

This mode uses active-high Read and Write (RD and WR) strobes, as well as separate Chip Select and Address Latch (CS and AL) lines. These four pins allow the host to select the device, latch an address, then indicate when a read or write operation is desired. For proper operation, treat the RD, WR and AL strobes as mutually exclusive whenever the ENCX24J600 is selected. Only raise one of these to logic high at any given time. 

To perform a write operation: 

1. Raise CS (if connected to the host). 

2. Present the address to write to on AD<14:0>. 

3. Strobe the AL pin. 

4. Change the data on AD<7:0> from the lower address byte to the data to be written. 

5. Strobe WR high and then low. 

If a subsequent read or write of the same memory address is desired, it is possible to restrobe RD or WR without going through another address latch cycle. 

Sample timing diagrams for reading and writing data in this mode are provided in Figure 5-14 and Figure 5-15, respectively. 

AD<14:8> are used as address inputs only, and are therefore, always left in a high-impedance state. When CS or RD is driven low, the multiplexed AD<7:0> pins stay in a high-impedance state. 

To perform a read operation: 

1. Raise CS (if connected to the host). 

2. Present the address to read from on AD<14:0>. 

3. Strobe the AL pin high and low. 

4. Set the host controller’s AD<7:0> bus pins as inputs. 

5. Raise RD. 

The AD<7:0> bus begins driving out indeterminate data for a brief period, then switches to the correct read data after the appropriate read access time has elapsed. When RD is lowered, the AD<7:0> pins return to a high-impedance state. 

DS39935C-page 61 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

#### **FIGURE 5-13: DEVICE CONNECTIONS FOR PSP MODE 5** 



<!-- Start of picture text -->
44-pin Devices: Host MCU ENC424J600<br>PMCSx CS (1)<br>PMRD RD<br>PMWR WR<br>PMALL AL<br>6<br>PMA<14:9> AD<14:9> (2)<br>PMA8 AD8<br>8<br>PMD<7:0> AD<7:0><br>INTx (3) INT/SPISEL<br>100 k<br>PSPCFG0<br>64-pin Devices: Host MCU ENC624J600<br>PMCSx CS (1)<br>PMRD RD<br>PMWR WR<br>PMALL AL<br>6<br>PMA<14:9> AD<14:9> (2)<br>PMA8 AD8<br>8<br>PMD<7:0> AD<7:0><br>INTx (3) INT/SPISEL<br>+3.3V<br>100 k<br>PSPCFG1<br>PSPCFG2<br>PSPCFG3<br>Note 1: Use of the CS strobe from the controller is optional. If not used, tie CS to VDD.<br>2: Connect these pins when direct addressing of the entire SRAM buffer is required. Tie to VDD when only indirect<br>addressing is desired.<br>3: Use of the external interrupt signal to the controller is optional.<br><!-- End of picture text -->

DS39935C-page 62 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### **FIGURE 5-14: MODE 5 READ OPERATION TIMING (TWO BYTES – SAME ADDRESS)** 



<!-- Start of picture text -->
CS TPSP12<br>RD TPSP4<br>WR<br>AL TPSP13 TPSP15<br>AD<14:9> (1) Address<14:9><br>AD8 (1) Address<8><br>AD<7:0> Hi-Z Address<7:0> Data<7:0> Hi-Z Data<7:0> Hi-Z<br>TPSP12 TPSP2 TPSP3<br>TPSP14<br><!-- End of picture text -->

**Note 1:** AD8 must be driven by the host controller. AD<14:9> may be tied to logic high when only indirect access is desired. 

#### **FIGURE 5-15: MODE 5 WRITE OPERATION TIMING (TWO BYTES – SAME ADDRESS)** 



<!-- Start of picture text -->
CS TPSP12<br>RD<br>WR TPSP8 TPSP11<br>AL TPSP13<br>AD<14:9> (1) Address<14:9><br>AD8 (1) Address<8><br>AD<7:0> Hi-Z Address<7:0> Data<7:0> Data<7:0> Hi-Z<br>TPSP12 TPSP7<br>TPSP14 TPSP10<br><!-- End of picture text -->

**Note 1:** AD8 must be driven by the host controller. AD<14:9> may be tied to logic high when only indirect access is desired. 

DS39935C-page 63 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

#### 5.3.6 MODE 6 

PSP Mode 6 is also an 8-bit, partially multiplexed mode that is available on all devices. The parallel interface consists of 8 multiplexed address and data pins (AD<7:0>), plus one required high address bit (AD8) and 6 optional address-only pins (AD<14:9>). 

Selecting PSP Mode 6 differs between 44-pin and 64-pin devices, as shown in Figure 5-16. For the 44-pin ENC424J600, tie PSPCFG0 to VDD. For the 64-pin ENC624J600, tie PSPCFG1 and PSPCFG3 to VDD, and PSPCFG2 to VSS. 

This mode uses a combined Read/Write (R/W) select, an Enable (EN) strobe and separate Chip Select (CS) and Address Latch (AL) lines. These four pins allow the host to select the device, latch an address, select either a read or write operation, then assert the Enable pin when a read is requested or the data to be written is valid. For proper operation, do not assert EN and AL simultaneously while the ENCX24J600 is selected. 

AD<14:8> are used as address inputs only, and are therefore, always left in a high-impedance state. When CS, R/W or EN is driven low, the multiplexed AD<7:0> pins stay in a high-impedance state. 

To perform a read operation: 

1. Raise CS (if connected to the host). 

2. Present the address to read from on AD<14:0>. 

3. Strobe AL high and then low. 

4. Set the host controller’s AD<7:0> bus pins as inputs. 

5. Raise R/W. 

6. Raise the EN strobe. 

The AD<7:0> bus begins driving out indeterminate data for a brief period, then switches to the correct read data after the appropriate read access time has elapsed. When EN is lowered, the multiplexed AD<7:0> pins return to a high-impedance state. 

To perform a write operation: 

1. Raise CS (if connected to the host). 

2. Present the address to write to on AD<14:0>. 

3. Strobe AL. 

4. Lower R/W. 

5. Change the data on AD<7:0> from the lower address byte to the data to be written. 

6. Strobe EN high, then low. 

If a subsequent read or write of the same memory address is desired, it is possible to restrobe EN without going through another address latch cycle. 

Sample timing diagrams for reading and writing data in this mode are provided in Figure 5-17 and Figure 5-18, respectively. 

DS39935C-page 64 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### **FIGURE 5-16: DEVICE CONNECTIONS FOR PSP MODE 6** 



<!-- Start of picture text -->
44-pin Devices: Host MCU ENC424J600<br>PMCSx CS (1)<br>PMRD/PMWR R/W<br>PMENB EN<br>PMALL AL<br>6<br>PMA<14:9> AD<14:9> (2)<br>PMA8 AD8<br>8<br>PMD<7:0> AD<7:0><br>INTx (3) INT/SPISEL<br>+3.3V<br>100 k<br>PSPCFG0<br>64-pin Devices: Host MCU ENC624J600<br>PMCSx CS (1)<br>PMRD/PMWR R/W<br>PMENB EN<br>PMALL AL<br>6<br>PMA<14:9> AD<14:9> (2)<br>PMA8 AD8<br>8<br>PMD<7:0> AD<7:0><br>INTx (3) INT/SPISEL<br>+3.3V<br>100 k<br>PSPCFG1<br>PSPCFG2<br>PSPCFG3<br>Note 1: Use of the CS strobe from the controller is optional. If not used, tie CS to VDD.<br>2: Connect these pins when direct addressing of the entire SRAM buffer is required. Tie to VDD when only indirect<br>addressing is desired.<br>3: Use of the external interrupt signal to the controller is optional.<br><!-- End of picture text -->

DS39935C-page 65 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

**FIGURE 5-17: MODE 6 READ OPERATION TIMING (TWO BYTES – SAME ADDRESS)** 



<!-- Start of picture text -->
CS TPSP12<br>R/W TPSP1<br>EN TPSP4<br>AL TPSP13 TPSP15<br>AD<14:9> (1) Address<14:9><br>AD8 (1) Address<8><br>AD<7:0> Hi-Z Address<7:0> Data<7:0> Hi-Z Data<7:0> Hi-Z<br>TPSP12 TPSP2 TPSP3<br>TPSP14<br><!-- End of picture text -->

**Note 1:** AD8 must be driven by the host controller. AD<14:9> may be tied to logic high when only indirect access is desired. 

**FIGURE 5-18: MODE 6 WRITE OPERATION TIMING (TWO BYTES – SAME ADDRESS)** 



<!-- Start of picture text -->
CS TPSP12<br>R/W TPSP5<br>EN TPSP8 TPSP11<br>AL TPSP13<br>AD<14:9> (1) Address<14:9><br>AD8 (1) Address<8><br>AD<7:0> Hi-Z Address<7:0> Data<7:0> Data<7:0> Hi-Z<br>TPSP12 TPSP7<br>TPSP14 TPSP10<br><!-- End of picture text -->

**Note 1:** AD8 must be driven by the host controller. AD<14:9> may be tied to logic high when only indirect access is desired. 

DS39935C-page 66 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### 5.3.7 MODE 9 

PSP Mode 9 is a 16-bit, fully-multiplexed mode that is available on 64-pin devices only. The parallel interface consists of 16 bidirectional data pins (AD<15:0>); the lower 14 (AD<13:0>) also function as address pins. To select PSP Mode 9, tie PSPCFG2 and PSPCFG3 to VDD, while connecting PSPCFG1 to VSS. Figure 5-19 shows the connections required. 

This mode uses an active-high Read (RD) strobe and two Write (WRH and WRL) strobes in conjunction with separate Chip Select (CS) and Address Latch (AL) inputs. These five pins allow the host to select the device, latch an address and then signal when a read operation is desired or when valid data is being presented to be written to either the low byte, high byte or both. For proper operation while the ENCX24J600 is selected, do not assert RD or AL while simultaneously asserting either WRL or WRH. 

AD<15:0> stay in a high-impedance state any time CS or RD is low. 

To perform a read operation: 

1. Raise CS (if connected to the host). 

2. Present the address to read from on AD<13:0>. 

3. Strobe AL high, then low. 

4. Set the host controller’s AD<15:0> bus pins as inputs. 

5. Raise RD. 

The AD<15:0> bus begins driving out indeterminate data for a brief period, then switches to the correct read data after the appropriate read access time has elapsed. When RD is lowered, the AD<15:0> pins return to a high-impedance state. 

The device always outputs a full 16 bits of data for each read request. If only 8 bits of data are required, read the data from the correct pins (AD<15:8> or AD<7:0>) and discard the remaining byte. 

To perform a write operation: 

1. Raise CS (if connected to the host). 

2. Present the address to write to on AD<13:0>. 

3. Strobe AL. 

4. If writing to the low byte of the memory location, present the data on AD<7:0>, then strobe WRL high, then low. 

5. If writing to the high byte, present the data on AD<15:8>, then strobe WRH. 

6. If writing a whole word, strobe both WRL and WRH simultaneously. 

If a subsequent read or write of the same memory address is desired, it is possible to restrobe RD, WRL or WRH without going through another address latch cycle. 

Sample timing diagrams for reading and writing data in this mode are provided in Figure 5-20 and Figure 5-21, respectively. 

#### **FIGURE 5-19: DEVICE CONNECTIONS FOR PSP MODE 9** 



<!-- Start of picture text -->
Host MCU ENC624J600<br>PMCSx CS (1)<br>PMRD RD<br>PMWRL WRL<br>(2)<br>PMWRH WRH (2)<br>PMALL AL<br>16<br>PMD<15:0> AD<15:0><br>INTx (3) INT/SPISEL<br>+3.3V<br>100 k<br>PSPCFG1<br>PSPCFG2<br>PSPCFG3<br>Note 1: Use of the CS strobe from the controller is optional. If not used, tie CS to VDD.<br><!-- End of picture text -->

- **2:** WRL and WRH may optionally be tied together to form a 16-bit write strobe. See **Section 5.2.3 “Write Select Pins”** for details. 

- **3:** Use of the external interrupt signal to the controller is optional. 

DS39935C-page 67 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 



<!-- Start of picture text -->
FIGURE 5-20: MODE 9 READ OPERATION TIMING (FOUR BYTES – SAME ADDRESS)<br><!-- End of picture text -->



<!-- Start of picture text -->
CS TPSP12<br>RD TPSP4<br>WRL<br>WRH<br>AL TPSP13 TPSP15<br>AD<15:0> Hi-Z Address<13:0> Data<15:0> Hi-Z Data<15:0> Hi-Z<br>TPSP12 TPSP2 TPSP3<br>TPSP14<br><!-- End of picture text -->

**FIGURE 5-21: MODE 9 WRITE OPERATION TIMING (THREE BYTES – SAME ADDRESS)** 



<!-- Start of picture text -->
CS TPSP12<br>RD<br>WRL TPSP8 TPSP11<br>WRH<br>AL TPSP13<br>AD<15:0> Hi-Z Address<13:0> Data<15:0> Data<7:0> Hi-Z<br>TPSP12 TPSP7<br>TPSP14 TPSP10<br><!-- End of picture text -->

DS39935C-page 68 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### 5.3.8 MODE 10 

PSP Mode 10 is also a 16-bit, fully-multiplexed mode that is available on 64-pin devices only. The parallel interface consists of 16 bidirectional data pins (AD<15:0>); the lower 14 (AD<13:0>) also function as address pins. To select PSP Mode 10, tie PSPCFG1, PSPCFG2 and PSPCFG3 to VDD. Figure 5-22 shows the connections required. 

This mode uses an active-high Read/Write (R/W) select and two Byte Select (B0SEL and B1SEL) strobes in conjunction with separate Chip Select (CS) and Address Latch (AL) inputs. These five pins allow the host to select the device, latch an address, select either a read or write operation, then assert the proper Byte Select strobe(s) to perform the operation. 

A logic high signal on the R/W pin indicates that a read operation is to be performed when either the B0SEL or B1SEL strobe is asserted, while a logic low signal indicates that a write operation is to be performed. For proper operation while the ENCX24J600 is selected, the host controller should not assert AL while simultaneously asserting either B0SEL or B1SEL. 

The state of R/W only affects the AD<15:0> bus state when either B0SEL or B1SEL is active. When CS is driven low, R/W is driven low, or both B0SEL and B1SEL are driven low, AD<15:0> stays in a high-impedance state. 

To perform a read operation: 

1. Raise CS (if connected to the host). 

2. Present the address to be read onto AD<13:0>. 

When either BxSEL pin is raised high, the AD<15:0> bus begins driving out indeterminate data for a brief period, then switches to the correct read data after the appropriate read access time has elapsed. When B0SEL and B1SEL are both low, AD<15:0> return to a high-impedance state. 

The device always outputs a full 16 bits of data for each read request, even if only one byte select is strobed. If only 8 bits of data are required, read the data from the correct pins (AD<15:8> or AD<7:0>) and discard the remaining byte. 

To perform a write operation: 

1. Raise CS (if connected to the host). 

2. Present the address to write to on AD<13:0>. 

3. Strobe AL. 

4. Lower R/W. 

5. If writing to the low byte of the memory location, present the data on AD<7:0>, then strobe B0SEL. 

6. If writing to the high byte, present the data on AD<15:8>, then strobe the B1SEL signal. 

7. If writing a whole word, strobe both B0SEL and B1SEL simultaneously. 

If a subsequent read or write of the same memory address is desired, it is possible to restrobe B0SEL or B1SEL without going through another address latch cycle. 

Sample timing diagrams for reading and writing data in this mode are provided in Figure 5-23 and Figure 5-24, respectively. 

3. Strobe AL high, then low. 

4. Raise R/W. 

5. Set the host controller’s AD<15:0> bus pins as inputs. 

6. Raise either B0SEL or B1SEL, or both. 

#### **FIGURE 5-22: DEVICE CONNECTIONS FOR PSP MODE 1** 



<!-- Start of picture text -->
Host MCU ENC624J600<br>PMCSx CS (1)<br>PMRD/PMWR R/W<br>PMENB0 B0SEL<br>(2)<br>PMENB1 B1SEL (2)<br>PMALL AL<br>16<br>PMD<15:0> AD<15:0><br>INTx (3) INT/SPISEL<br>+3.3V<br>100 k PSPCFG1<br>PSPCFG2<br>PSPCFG3<br><!-- End of picture text -->

**Note 1:** Use of the CS strobe from the controller is optional. If not used, tie CS to VDD. 

- **2:** B0SEL and B1SEL may optionally be tied together to form a 16-bit write strobe. See **Section 5.2.3 “Write Select Pins”** for details. 

- **3:** Use of the external interrupt signal to the controller is optional. 

DS39935C-page 69 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 



<!-- Start of picture text -->
FIGURE 5-23: MODE 10 READ OPERATION TIMING (FOUR BYTES – SAME ADDRESS)<br><!-- End of picture text -->



<!-- Start of picture text -->
CS TPSP12<br>R/W TPSP1<br>B0SEL TPSP4<br>B1SEL<br>AL TPSP13 TPSP15<br>AD<15:0> Hi-Z Address<13:0> Data<15:0> Hi-Z Data<15:0> Hi-Z<br>TPSP12 TPSP2 TPSP3<br>TPSP14<br><!-- End of picture text -->

**FIGURE 5-24: MODE 10 WRITE OPERATION TIMING (THREE BYTES – SAME ADDRESS)** 



<!-- Start of picture text -->
CS TPSP12<br>R/W TPSP5<br>B0SEL TPSP8 TPSP11<br>B1SEL<br>AL TPSP13<br>AD<15:0> Hi-Z Address<13:0> Data<15:0> Data<7:0> Hi-Z<br>TPSP12 TPSP14 TPSP7 TPSP10<br><!-- End of picture text -->

DS39935C-page 70 

 2010 Microchip Technology Inc. 

