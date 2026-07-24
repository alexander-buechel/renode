<!-- Chapter: 4.0 Serial Peripheral Interface (SPI) | pages 41-52 -->

**ENC424J600/624J600** 

## **4.0 SERIAL PERIPHERAL INTERFACE (SPI)** 

ENC424J600/624J600 devices implement an optional SPI I/O port for applications where a parallel microcontroller interface is not available or is undesirable. An SPI port is commonly available on many microcontrollers, and can be simulated in software on regular I/O pins where it is not implemented. This makes the SPI port ideal for using ENC424J600/624J600 devices with the widest possible range of host controllers. 

### **4.2 SPI Instruction Set** 

The SPI interface supports a unique instruction set, consisting of 47 distinct opcodes. These include a large number of optimized opcodes that perform a wide range of frequently performed operations with a minimum of SPI protocol overhead. Complete Ethernet functionality can be achieved with as few as six N-byte opcodes. The use of the other 41 is optional; however, doing so will generally improve overall system performance. 

The SPI opcodes are divided into four families: 

### **4.1 Physical Implementation** 

The SPI port on ENC424J600/624J600 devices operates as a slave port only. The host controller must be configured as an SPI master that generates the Serial Clock (SCK) signal. 

This implementation supports SPI Mode 0,0, which requires: 

- SCK is Idle at a logic low state 

- Data is clocked in on rising clock edges and changes on falling clock edges 

Other SPI modes that use inverted clock polarity and/or phase are not supported. 

Commands and data are sent to the device on the SI pin. Data is driven out on the SO line on the falling edge of SCK. The CS pin must be held low while any operation is performed, and returned to logic high when finished. 

- Single Byte: Direct opcode instructions; designed for task-oriented SFR operations with no data returned 

- Two-Byte: Direct opcode instruction; designed for SFR operation with byte data returned 

- Three-Byte: Opcode with word length argument; includes read and write operations, designed for pointer manipulation with word length data returned 

- N-Byte: Opcode with one or more bytes of argument; includes read and write operations designed for general memory space access with one or more bytes of data returned 

A complete summary of all opcodes is provided in Table 4-1. A detailed explanation of each opcode family follows. 

When CS is in the inactive (logic high) state, the SO pin is set to a high-impedance state and becomes 5V tolerant. This allows the ENCX24J600 to be connected to a single SPI bus shared by multiple SPI slave devices that also go to a high-impedance state when inactive. 

For details on the physical connections to the interface, see **Section 2.7 “Host Interface Pins”** . 

DS39935C-page 39 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

#### **TABLE 4-1: SPI INSTRUCTION SET** 

|**Instruction**|**Mnemonic**||**Instr**|**uction**||
|---|---|---|---|---|---|
|||**1st Byte**|**2nd Byte**|**3rd Byte**|**Nth Byte**|
|Bank 0 Select|`B0SEL`|`1100 0000`|—|—|—|
|Bank 1 Select|`B1SEL`|`1100 0010`|—|—|—|
|Bank 2 Select|`B2SEL`|`1100 0100`|—|—|—|
|Bank 3 Select|`B3SEL`|`1100 0110`|—|—|—|
|System Reset|`SETETHRST`|`1100 1010`|—|—|—|
|Flow Control Disable|`FCDISABLE`|`1110 0000`|—|—|—|
|Flow Control Single|`FCSINGLE`|`1110 0010`|—|—|—|
|Flow Control Multiple|`FCMULTIPLE`|`1110 0100`|—|—|—|
|Flow Control Clear|`FCCLEAR`|`1110 0110`|—|—|—|
|Decrement Packet Counter|`SETPKTDEC`|`1100 1100`|—|—|—|
|DMA Stop|`DMASTOP`|`1101 0010`|—|—|—|
|DMA Start Checksum|`DMACKSUM`|`1101 1000`|—|—|—|
|DMA Start Checksum with Seed|`DMACKSUMS`|`1101 1010`|—|—|—|
|DMA Start Copy|`DMACOPY`|`1101 1100`|—|—|—|
|DMA Start Copyand Checksum with Seed|`DMACOPYS`|`1101 1110`|—|—|—|
|Request Packet Transmission|`SETTXRTS`|`1101 0100`|—|—|—|
|Enable RX|`ENABLERX`|`1110 1000`|—|—|—|
|Disable RX|`DISABLERX`|`1110 1010`|—|—|—|
|Enable Interrupts|`SETEIE`|`1110 1100`|—|—|—|
|Disable Interrupts|`CLREIE`|`1110 1110`|—|—|—|
|Read Bank Select|`RBSEL`|`1100 1000`|`xxxx xxxx`|—|—|
|Write EGPRDPT|`WGPRDPT`|`0110 0000`|`dddd dddd`|`DDDD DDDD`|—|
|Read EGPRDPT|`RGPRDPT`|`0110 0010`|`xxxx xxxx`|`XXXX XXXX`|—|
|Write ERXRDPT|`WRXRDPT`|`0110 0100`|`dddd dddd`|`DDDD DDDD`|—|
|Read ERXRDPT|`RRXRDPT`|`0110 0110`|`xxxx xxxx`|`XXXX XXXX`|—|
|Write EUDARDPT|`WUDARDPT`|`0110 1000`|`dddd dddd`|`DDDD DDDD`|—|
|Read EUDARDPT|`RUDARDPT`|`0110 1010`|`xxxx xxxx`|`XXXX XXXX`|—|
|Write EGPWRPT|`WGPWRPT`|`0110 1100`|`dddd dddd`|`DDDD DDDD`|—|
|Read EGPWRPT|`RGPWRPT`|`0110 1110`|`xxxx xxxx`|`XXXX XXXX`|—|
|Write ERXWRPT|`WRXWRPT`|`0111 0000`|`dddd dddd`|`DDDD DDDD`|—|
|Read ERXWRPT|`RRXWRPT`|`0111 0010`|`xxxx xxxx`|`XXXX XXXX`|—|
|Write EUDAWRPT|`WUDAWRPT`|`0111 0100`|`dddd dddd`|`DDDD DDDD`|—|
|Read EUDAWRPT|`RUDAWRPT`|`0111 0110`|`xxxx xxxx`|`XXXX XXXX`|—|
|Read Control Register|`RCR`|`000a aaaa`|`xxxx xxxx`|`XXXX XXXX`|`XXXX XXXX`|
|Write Control Register|`WCR`|`010a aaaa`|`dddd dddd`|`DDDD DDDD`|`DDDD DDDD`|
|Read Control Register Unbanked|`RCRU`|`0010 0000`|`AAAA AAAA`|`xxxx xxxx`|`XXXX XXXX`|
|Write Control Register Unbanked|`WCRU`|`0010 0010`|`AAAA AAAA`|`dddd dddd`|`DDDD DDDD`|
|Bit Field Set|`BFS`|`100a aaaa`|`dddd dddd`|`DDDD DDDD`|`DDDD DDDD`|
|Bit Field Clear|`BFC`|`101a aaaa`|`dddd dddd`|`DDDD DDDD`|`DDDD DDDD`|
|Bit Field Set Unbanked|`BFSU`|`0010 0100`|`AAAA AAAA`|`dddd dddd`|`DDDD DDDD`|
|Bit Field Clear Unbanked|`BFCU`|`0010 0110`|`AAAA AAAA`|`dddd dddd`|`DDDD DDDD`|
|Read EGPDATA|`RGPDATA`|`0010 1000`|`xxxx xxxx`|`XXXX XXXX`|`XXXX XXXX`|
|Write EGPDATA|`WGPDATA`|`0010 1010`|`dddd dddd`|`DDDD DDDD`|`DDDD DDDD`|
|Read ERXDATA|`RRXDATA`|`0010 1100`|`xxxx xxxx`|`XXXX XXXX`|`XXXX XXXX`|
|Write ERXDATA|`WRXDATA`|`0010 1110`|`dddd dddd`|`DDDD DDDD`|`DDDD DDDD`|
|Read EUDADATA|`RUDADATA`|`0011 0000`|`xxxx xxxx`|`XXXX XXXX`|`XXXX XXXX`|
|Write EUDADATA|`WUDADATA`|`0011 0010`|`dddd dddd`|`DDDD DDDD`|`DDDD DDDD`|
|**Legend:**<br>`x`/`X`= read data,`d/D`= write dat|a,`a`= banked SFR|address,`A`= unb|anked SFR addre|ss. ‘`X`’ and ‘`D`’ are|optional.|



DS39935C-page 40 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

### **4.3 Single Byte Instructions** 

All single byte instructions are designed to perform a simple command that affects the ENCX24J600 device’s state. In most cases, they set or clear a small number of control bits which would otherwise require one or more N-byte opcodes to perform. None of these instructions return any data to the host microcontroller. 

Figure 4-1 shows the timing relationships for performing a single byte operation. The opcode (‘ `11xxxxx0` ’) is presented on the device’s SI pin starting with the Most Significant bit of the opcode; the Least Significant bit is always ‘ `0` ’. The SO pin is actively driven with indeterminate ‘ `1` ’s or ‘ `0` ’s while the CS pin is driven low. It continues to be driven until the CS pin is returned high. 

Because all single byte instructions are fixed length with no optional parameters, it is possible to execute any instruction immediately following the execution of any single byte instruction without deasserting the chip select line in between. 

If the CS control signal is deactivated before the 8th bit of the opcode is sent to the ENCX24J600, indeterminate results will occur. In some cases, the instruction is executed or partially executed. To avoid this, it is recommended that a single byte instruction should not be interrupted. If it is unavoidable that an instruction gets partially executed, have the application later reissue the same instruction and let it complete to place the device into a known state. 

There are a total of 20 single byte opcodes, which are listed in Table 4-2. All single byte opcodes will operate regardless of which SFR bank is selected at the time. Those opcodes that affect multiple bits, or affect SFR addressing, are detailed below. 

#### 4.3.1 `BxSEL` OPCODES 

The bank select opcodes, `B0SEL` , `B1SEL` , `B2SEL` and `B3SEL` , switch the SFR bank to Bank 0, Bank 1, Bank 2 or Bank 3, respectively. The updated bank select state is saved internally inside the ENCX24J600 in volatile memory. Firmware can retrieve the currently selected SFR bank state by using the Read Bank Select ( `RBSEL` ) opcode. 

The bank select opcodes are needed to access most SFR addresses when using the `RCR` , `WCR` , `BFS` and `BFC` instructions. These are discussed in more detail in **Section 4.6 “N-Byte Instructions”** . 

Upon device power-up or System Reset, Bank 0 is automatically selected. After Reset, hardware does not modify the bank state again. Any value programmed by a `BxSEL` opcode is retained until the next `BxSEL` opcode is executed or a System Reset is issued. 

#### 4.3.2 FC (FLOW CONTROL) OPCODES 

The flow control opcodes, `FCDISABLE` , `FCSINGLE` , `FCMULTIPLE` and `FCCLEAR` , all modify the device’s Flow Control mode by changing the values of the FCOP<1:0> bits (ECON1<7:6>). These opcodes execute regardless of the currently selected SFR bank. For more information on flow control operation, see **Section 11.0 “Flow Control”** . 

#### 4.3.3 DMA OPCODES 

The DMA opcodes, `DMASTOP` , `DMACKSUM` , `DMACKSUMS` , `DMACOPY` and `DMACOPYS` , modify the operation of the device’s DMA controller, all by simultaneously changing the values of the DMAST, DMACPY, DMACSSD and DMANOCS control bits (ECON1<5:2>). For more information on DMA operation, see **Section 14.0 “Direct Memory Access (DMA) Controller”** . 

**FIGURE 4-1: SINGLE BYTE INSTRUCTION TIMING** 



<!-- Start of picture text -->
CS<br>1 2 3 4 5 6 7 8<br>SCK<br>SI 1 1 c5 c4 c3 c2 c1 0<br>Opcode<br>SO Hi-Z x x x x x x x x x Hi-Z<br><!-- End of picture text -->

DS39935C-page 41 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

**TABLE 4-2: SINGLE BYTE INSTRUCTIONS** 

|**Mnemonic**|**Opcode**|**Instruction**|
|---|---|---|
|`B0SEL`|`1100 0000`|Selects SFR Bank 0|
|`B1SEL`|`1100 0010`|Selects SFR Bank 1|
|`B2SEL`|`1100 0100`|Selects SFR Bank 2|
|`B3SEL`|`1100 0110`|Selects SFR Bank 3|
|`SETETHRST`|`1100 1010`|Issues System Reset bysettingETHRST(ECON2<4>)|
|`FCDISABLE`|`1110 0000`|Disables flow control(sets ECON1<7:6> =`00`)|
|`FCSINGLE`|`1110 0010`|Transmits a single pause frame(sets ECON1<7:6> =`01`)|
|`FCMULTIPLE`|`1110 0100`|Enables flow control withperiodicpause frames(sets ECON1<7:6> =`10`)|
|`FCCLEAR`|`1110 0110`|Terminates flow control with a finalpause frame(sets ECON1<7:6> =`11`)|
|`SETPKTDEC`|`1100 1100`|Decrements PKTCNT bysettingPKTDEC(ECON1<8>)|
|`DMASTOP`|`1101 0010`|Stops current DMA operation byclearingDMAST(ECON1<5>)|
|`DMACKSUM`|`1101 1000`|Starts DMA and checksum operation(sets ECON1<5:2> =`1000`)|
|`DMACKSUMS`|`1101 1010`|Starts DMA checksum operation with seed(sets ECON1<5:2> =`1010`)|
|`DMACOPY`|`1101 1100`|Starts DMA copyand checksum operation(sets ECON1<5:2> =`1100`)|
|`DMACOPYS`|`1101 1110`|Starts DMA copyand checksum operation with seed(sets ECON1<5:2> =`1110`)|
|`SETTXRTS`|`1101 0100`|Sets TXRTS(ECON1<1>), sends an Ethernet packet|
|`ENABLERX`|`1110 1000`|Enablespacket reception bysettingRXEN(ECON1<0>)|
|`DISABLERX`|`1110 1010`|Disablespacket reception byclearingRXEN(ECON1<0>)|
|`SETEIE`|`1110 1100`|Enable Ethernet Interrupts bysettingINT(ESTAT<15>)|
|`CLREIE`|`1110 1110`|Disable Ethernet Interrupts byclearingINT(ESTAT<15>)|



### **4.4 Two-Byte Instructions** 

There is only one instruction in the ENCX24J600 command set which uses two SPI bytes. The Read Bank Select opcode, `RBSEL` , reads the internal SFR bank select state and returns the value to the host controller. 

Figure 4-2 shows the timing relationships for performing the two-byte operation. The first byte of the opcode (‘ `11001000` ’) must be presented on the SI pin, MSb first, followed by “don’t care” values for the second byte (9<sup>th</sup> through 16<sup>th</sup> SCK rising edges). The bank select 

value (00h through 03h) is returned on the SO pin, MSb first, while the second byte is being presented on the SI pin. 

Because this instruction is a fixed length with no optional parameters, it is possible to execute any instruction following the execution of `RBSEL` without deasserting the chip select line in between. 

Since this opcode does not modify the ENCX24J600 internal state, it can be aborted at any time by returning the CS pin to the inactive state. 

#### **FIGURE 4-2: TWO-BYTE INSTRUCTION TIMING (** **`RBSEL` OPCODE)** 



<!-- Start of picture text -->
CS<br>1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16<br>SCK<br>SI 1 1 0 0 1 0 0 0<br>RBSEL  Opcode<br>SFR Bank Select<br>SO Hi-Z x x x x x x x x 0 0 0 0 0 0 d d x Hi-Z<br><!-- End of picture text -->

DS39935C-page 42 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

### **4.5 Three-Byte Instructions** 

All three-byte instructions are designed to quickly read or update the Read and Write Pointers used to access the SRAM buffer area. Unlike the single byte instructions and `RBSEL` , each instruction in this group has distinct read and write implementations. 

For read commands (shown in Figure 4-3), the opcode byte (‘ `011xxx10` ’) must be presented on the SI pin, MSb first, followed by “don’t care” values for the second and third bytes (9<sup>th</sup> through 24<sup>th</sup> SCK rising edges). Response data is returned on the SO line during the second and third bytes. 

Data on the SO line is also presented in MSb first bit ordering. However, read commands are intended to read a 16-bit pointer in little-endian byte ordering. Therefore, the first byte on the SO line (returned during SCK clocks, 9 through 16) is the lower byte of the 16-bit pointer and is followed by the upper byte (returned during SCK clocks 17 through 24). 

Read operations do not affect the ENCX24J600 device’s internal state, and therefore, can be aborted at any time by deasserting chip select. 

For write commands (shown in Figure 4-4), the opcode byte (‘ `011xxx00` ’) must be presented on the SI line, MSb first, followed immediately by the pointer data to be written. Like the data returned during a read operation, the write data must be presented MSb first, Least Significant Byte first. 

If the application only needs to write to the lower byte of a 16-bit pointer, it can optionally skip the upper byte by raising chip select after the 16<sup>th</sup> clock pulse and allowing adequate chip select hold time to elapse. The hardware would then update the lower byte of the pointer while maintaining the original value in the upper byte. 

During write operations, the device actively drives the SO line while the chip select line is active. The value during this interval is to be ignored. 

All three-byte instructions, including read operations, are considered to be finished at the end of the 24th SCK clock (if reached). The host controller may issue another SPI instruction or multiple fixed length instructions without deasserting chip select. 

There are 12 three-byte instructions, which are divided equally between read and write instructions. They are listed in Table 4-3. 

#### **FIGURE 4-3: THREE-BYTE READ INSTRUCTION TIMING** 



<!-- Start of picture text -->
CS<br>1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24<br>SCK<br>SI 0 1 1 c4 c3 c2 1 0<br>Opcode Read Low Byte Read High Byte<br>(optional)<br>SO Hi-Z x x x x x x x x d7 d6 d5 d4 d3 d2 d1 d0 D7 D6 D5 D4 D3 D2 D1 D0 x Hi-Z<br>FIGURE 4-4: THREE-BYTE WRITE INSTRUCTION TIMING<br>CS<br>1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24<br>SCK<br>SI 0 1 1 c4 c3 c2 0 0 d7 d6 d5 d4 d3 d2 d1 d0 D7 D6 D5 D4 D3 D2 D1 D0<br>Opcode Write Low Byte Write High Byte<br>(optional)<br>SO Hi-Z x x x x x x x x x x x x x x x x x x x x x x x x x Hi-Z<br><!-- End of picture text -->

DS39935C-page 43 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

**TABLE 4-3: THREE-BYTE INSTRUCTIONS** 

|**Mnemonic**|**Opcode**|**Argu**|**ment**|**Instruction**|
|---|---|---|---|---|
||**1st Byte**|**2nd Byte**|**3rd Byte**||
|`WGPRDPT`|`0110 0000`|`dddd dddd`|`DDDD DDDD`|Write General Purpose Buffer Read Pointer<br>(EGPRDPT).|
|`RGPRDPT`|`0110 0010`|`xxxx xxxx`|`XXXX XXXX`|Read General Purpose Buffer Read Pointer<br>(EGPRDPT).|
|`WRXRDPT`|`0110 0100`|`dddd dddd`|`DDDD DDDD`|Write Receive Buffer Read Pointer(ERXRDPT).|
|`RRXRDPT`|`0110 0110`|`xxxx xxxx`|`XXXX XXXX`|Read Receive Buffer Read Pointer(ERXRDPT).|
|`WUDARDPT`|`0110 1000`|`dddd dddd`|`DDDD DDDD`|Write User-Defined Area Read Pointer(EUDARDPT).|
|`RUDARDPT`|`0110 1010`|`xxxx xxxx`|`XXXX XXXX`|Read User-Defined Area Read Pointer(EUDARDPT).|
|`WGPWRPT`|`0110 1100`|`dddd dddd`|`DDDD DDDD`|Write General Purpose Buffer Write Pointer<br>(EGPWRPT).|
|`RGPWRPT`|`0110 1110`|`xxxx xxxx`|`XXXX XXXX`|Read General Purpose Buffer Write Pointer<br>(EGPWRPT).|
|`WRXWRPT`|`0111 0000`|`dddd dddd`|`DDDD DDDD`|Write Receive Buffer Write Pointer(ERXWRPT).|
|`RRXWRPT`|`0111 0010`|`xxxx xxxx`|`XXXX XXXX`|Read Receive Buffer Write Pointer(ERXWRPT).|
|`WUDAWRPT`|`0111 0100`|`dddd dddd`|`DDDD DDDD`|Write User-Defined Area Write Pointer(EUDAWRPT).|
|`RUDAWRPT`|`0111 0110`|`xxxx xxxx`|`XXXX XXXX`|Read User-Defined Area Write Pointer(EUDAWRPT).|



**Legend:** `x/d` = pointer data (LSB), `X/D` = pointer data (MSB, optional). 

DS39935C-page 44 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

### **4.6 N-Byte Instructions** 

N-byte instructions make up the most versatile class of SPI commands, as they can read or write to any addressable SFR or SRAM space. Their name comes from their variable length nature; they require a minimum of two bytes, but can take an indefinite number of bytes of data argument, or return an unlimited number of output bytes. This makes them useful for reading or writing entire arrays of data to or from the SRAM buffer. 

Since these instructions are of an intrinsically variable length, no other opcode may follow any N-byte instruction until the CS line is driven high. Driving CS high terminates the instruction and then places the SO pin in a high-impedance state. 

The format of the N-byte instructions differs depending on if a read versus a write command is executed, and if a banked SFR, unbanked SFR or SRAM location is accessed. The differences are discussed in the following sections. 

#### 4.6.1 BANKED SFR OPERATION 

The N-byte Banked SFR instructions are `WCR` , `RCR` , `BFS` and `BFC` . These instructions depend on the use of the appropriate `BxSEL` instructions to select the proper SFR 

bank prior to their execution. Because of this, they cannot be used for the unbanked SFR space (80h through 9Fh). 

Figure 4-5 shows the timing relationships for these operations. Like all other opcodes, data must be presented on the SI pin, MSb first. For all banked instructions, the first byte of data must be the opcode, comprised of a 3-bit prefix designating the instruction and a 5-bit banked SFR address. If the instruction is a write or bit field set/clear opcode, the next bytes are the data or bit mask to be written. For read instructions, the next bytes on the SI pin are “don’t care”. 

For write and bit field set/clear instructions, the SO pin is actively driven with indeterminate ‘ `1` ’s or ‘ `0` ’s while the CS pin is driven low. For read instructions, indeterminate data is clocked out on SO during SCK clocks, 1 through 8. Starting with the 9th clock, valid data is clocked out byte-wise on SO, MSb first. 

As long as the CS pin is held low, clocks on SCK are provided and data is presented on SI, the instruction continues to execute indefinitely, automatically incrementing to the next register address in the SFR Bank and writing data from SI to, or outputting data on SO from, subsequent registers. When the end of a bank is reached, the address automatically wraps back to the beginning (00h) of the bank and continues; the selected bank does not change. 

#### **FIGURE 4-5: N-BYTE SPI INSTRUCTION TIMING (BANKED SFR OPERATIONS)** 



<!-- Start of picture text -->
Write Operation<br>CS<br>1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27<br>SCK<br>SI c7 c6 c5 a4 a3 a2 a1 a0 d7 d6 d5 d4 d3 d2 d1 d0 D7 D6 D5 D4 D3 D2 D1 D0 D7 D6 D5<br>Opcode  w/SFR A ddress Write 1st Byte Write 2nd Byte Addition al<br>(optional)<br>SO Hi-Z x x x x x x x x x x x x x x x x x x x x x x x x x x x<br>Read Operation<br>CS<br>1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27<br>SCK<br>SI c7 c6 c5 a4 a3 a2 a1 a0<br>Opcode  w/SFR A ddress<br>Read 1st Byte Read 2nd Byte Addition al<br>(optional)<br>SO Hi-Z x x x x x x x x d7 d6 d5 d4 d3 d2 d1 d0 D7 D6 D5 D4 D3 D2 D1 D0 D7 D6 D5<br><!-- End of picture text -->

DS39935C-page 45 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

There are four banked SFR opcodes, summarized in Table 4-4. Additional details for these opcodes are provided below. 

#### 4.6.1.1 `WCR` Opcode 

The Write Control Register ( `WCR` ) opcode byte consists of the prefix, ‘ `010` ’, concatenated with the 5-bit banked SFR address of the first register to write to. For example, if Bank 3 were currently selected and the host microcontroller wanted to write to the ECON2L register at banked address 0Eh, the 8-bit opcode would be ‘ `01001110` ’ or 4Eh. 

Generally, `WCR` can be executed on most register addresses, in any sequence and for any length. An important exception is when WCR is used on any MAC or MII register. These registers must be written as a whole 16-bit register, low byte first (e.g., MACON1 must be written by first writing to MACON1L, then MACON1H). Writing only to the upper byte of a MAC or MII register results in a successful write to the upper register, while the lower register is written with indeterminate data. If a `WCR` instruction is aborted by raising CS while writing to the upper byte of a MAC or MII register, neither upper nor lower byte will be updated. 

#### 4.6.1.2 `RCR` Opcode 

The Read Control Register ( `RCR` ) opcode byte consists of the prefix, ‘ `000` ’, concatenated with the 5-bit banked SFR address of the first register to read from. Using the previous example, the 8-bit opcode to read ECON2L would be ‘ `00001110` ’ or 0Eh. 

Read operations can be performed against any register address, in any sequence and for any length. However, due to volatile register shadowing, it is recommended that the ERXHEADH:ERXHEADL register pair be read in sequence (low byte first) to obtain the correct value. See **Section 9.2 “Receiving Packets”** for additional information. 

#### 4.6.1.3 `BFS` and `BFC` Opcodes 

The Bit Field Set ( `BFS` ) and Bit Field Clear ( `BFC` ) opcodes consist of the prefix, ‘ `100` ’ (for `BFS` ) or ‘ `101` ’ (for `BFC` ), concatenated with the 5-bit banked SFR address of the first register to write to. In terms of timing 

and automatic address increment, they behave almost identically to the `WCR` opcode. However, instead of absolute data to be written to a register, the host microcontroller provides a bit mask showing which bits of the target register need to be set or cleared. 

For `BFS` , the ENCX24J600 performs a logical OR operation with the supplied bit field causing ‘ `1` ’ bits in the bit field to become set bits in the register; ‘ `0` ’ bits in the bit field have no effect on the corresponding register bits. For `BFC` , the ENCX24J600 performs a logical AND with the _complement_ of the supplied mask. This causes ‘ `1` ’ bits in the mask to become clear bits in the register; ‘ `0` ’ bits in the mask do not affect the corresponding register bits. 

The host controller must use bit field operations when attempting to change bits in a volatile control or interrupt flag register. Normally, changing such a bit might be accomplished by the application as a “read-modify-write” operation: reading the control register’s contents, modifying the register copy in memory on the controller side and writing the modified register data back to the ENCX24J600. In a dynamic environment, however, one or more control bits may change state between the read and write, resulting in an incorrect device state after the write. As an example, assume that the DMA module is in use (ECON1L<5> = `1` ) at the same time that the application wants to transmit a packet (i.e., setting ECON1L<1>). By the time a read-modify-write on ECON1L is complete, the DMA operation may have completed and cleared ECON1L<5>. In this case, the write back erroneously starts a new DMA operation. 

Using `BFS` and `BFC` allows for bit level changes to one or more control bits without the delay of a read and write back. In the previous example, using `BFS` with a bit mask of ‘ `00000010` ’ on ECON1L, sets ECON1L<1> and starts a packet transmission without affecting the status of ECON1L<5>. 

**Note:** Unlike the `WCR` opcode, `BFS` and `BFC` cannot be used to modify MAC or MII registers. Never use these opcodes on MAC and MII registers. 

#### **TABLE 4-4: N-BYTE BANKED SFR INSTRUCTIONS** 

|**Instruction**|**Mnemonic**|**Opcode**||**Argument**||
|---|---|---|---|---|---|
|||**1st Byte**|**2nd Byte**|**3rd Byte**|**Nth Byte**|
|Read Control Register(s)|`RCR`|`000a aaaa`|`xxxx xxxx`|`XXXX XXXX`|`XXXX XXXX`|
|Write Control Register(s)|`WCR`|`010a aaaa`|`dddd dddd`|`DDDD DDDD`|`DDDD DDDD`|
|Bit Field(s)Set|`BFS`|`100a aaaa`|`dddd dddd`|`DDDD DDDD`|`DDDD DDDD`|
|Bit Field(s)Clear|`BFC`|`101a aaaa`|`dddd dddd`|`DDDD DDDD`|`DDDD DDDD`|



**Legend:** `x` / `X` = read data (LSB/MSB), `d` / `D` = write data (LSB/MSB), `a` = banked SFR address. 

DS39935C-page 46 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### 4.6.2 UNBANKED SFR OPERATIONS 

The N-byte unbanked SFR instructions are `WCRU` , `RCRU` , `BFSU` and `BFCU` . These instructions use an opcode with a one-byte address argument and do not depend on the use of `BxSEL` instructions for SFR bank selection. 

Figure 4-6 shows the timing relationships for these operations. Like all other opcodes, data is presented on the SI pin, MSb first. For this class of instructions, the first byte of data is a specific opcode; the second byte is the 8-bit absolute address of the target SFR. If the instruction is a write or bit set/clear opcode, the next bytes are the data or bit mask to be written. For read instructions, the next bytes are don’t cares. 

For write and bit set/clear instructions, the SO pin is actively driven with indeterminate ‘ `1` ’s or ‘ `0` ’s while the CS pin is driven low. For read instructions, random data is clocked out on SO during SCK clocks, 1 through 16. Starting with the 17th clock, data is clocked out 

byte-wise on SO, MSb first. As with three-byte instructions, the lower byte of a data word is presented first, followed by the upper byte. 

As long as the CS pin is held low, the instruction continues to execute, automatically incrementing to the next register address in the SFR space and writing data from SI to, or outputting data on SO from, subsequent registers. When the end of a bank is reached, the address continues to the top of the next bank. Addresses continue to increment through the banks into the unbanked SFR area (addresses 80h through 9Fh), then wrap around to the start of Bank 0 (00h). The SFR bank value used by the `BxSEL` and `RBSEL` opcodes is not affected by the execution of unbanked SFR instructions. 

There are four unbanked SFR opcodes, summarized in Table 4-5. Except for addressing, the unbanked SFR instructions are analogous to the banked SFR instructions. However, there are certain differences in their behavior with certain pointer registers, as noted below. 

#### **FIGURE 4-6: N-BYTE SPI OPCODE (UNBANKED SFR OPERATIONS)** 



<!-- Start of picture text -->
Write Operation<br>CS<br>1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27<br>SCK<br>SI 0 0 1 0 0 c2 c1 0 a7 a6 a5 a4 a3 a2 a1 a0 d7 d6 d5 d4 d3 d2 d1 d0 D7 D6 D5<br>Opcode Unbanked SFR Address Write 1st Byte Addition al<br>SO Hi-Z x x x x x x x x x x x x x x x x x x x x x x x x x x x<br>Read Operation<br>CS<br>1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27<br>SCK<br>SI 0 0 1 0 0 c2 c1 0 a7 a6 a5 a4 a3 a2 a1 a0<br>Opcode Unbanked SFR Address<br>Read 1st Byte Addition al<br>SO Hi-Z x x x x x x x x x x x x x x x x d7 d6 d5 d4 d3 d2 d1 d0 D7 D6 D5<br><!-- End of picture text -->

DS39935C-page 47 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

#### 4.6.2.1 `WCRU` Opcode 

The Write Control Register Unbanked ( `WCRU` ) opcode starts with the opcode, ‘ `00100010` ’ (22h), followed by the unbanked SFR register address during SPI clocks, 9 through 16. For example, to write to ECON2L at address 6Eh, the instruction would be ‘22h 6Eh’, followed by the data to be written. 

When the host controller is finished writing data, it should raise the CS line, putting the device in an inactive state and preparing it for the next SPI instruction. When finishing a `WCRU` transaction, ensure that adequate CS hold time is <u>provided for the last write to complete before</u> raising CS. 

Generally, `WCRU` can be executed on most register addresses, in any sequence and for any length. An important exception is when `WCRU` is used on any MAC or MII register. These registers must be written as whole 16-bit registers, low byte first (e.g., MACON1 must be written by first writing to MACON1L, then MACON1H). Writing only to the upper byte of a MAC or MII register results in a successful write to the upper register, while the lower register is written with indeterminate data. If a `WCRU` instruction is aborted by raising CS while writing to the upper byte of a MAC or MII register, neither the upper nor lower byte will be updated. 

In addition, `WCRU` cannot be used to write to the SRAM buffer virtual data windows (EGPDATA, ERXDATA and EUDADATA). Writing to the buffer address indicated by the corresponding address pointers’ attempts has no effect on the memory location, and the pointers do not auto-increment. To write to the SRAM buffer using the virtual data windows, always use the SRAM buffer opcodes ( `WGPDATA` , `WRXDATA` and `WUDADATA` ) instead. 

#### 4.6.2.2 `RCRU` Opcode 

The Read Control Register Unbanked ( `RCRU` ) opcode starts with the opcode, ‘ `00100000` ’ (20h), followed by the unbanked SFR register address during SPI clocks, 9 through 16. Continuing the previous example, to read ECON2L at address 6Eh, the complete two-byte instruction would be ‘20h 6Eh’. 

Read operations can be performed on most register addresses, in any sequence and for any length. However, due to volatile register shadowing, it is recommended that the ERXHEADH:ERXHEADL register pair be read in sequence (low byte first) to obtain the correct value. See **Section 9.2 “Receiving Packets”** for additional information. 

Similar to `WCRU` , `RCRU` cannot be used to read data from the SRAM buffer using the virtual data windows. Reading the buffer address indicated by the corresponding address pointers returns indeterminant data and the pointers do not auto-increment. To read from the buffer using the virtual data windows, always use the SRAM buffer opcodes ( `RGPDATA` , `RRXDATA` and `RUDADATA` ) instead. 

#### 4.6.2.3 `BFSU` and `BFCU` Opcodes 

The Bit Field Set Unbanked ( `BFSU` ) and Bit Filed Clear Unbanked ( `BFCU` ) opcodes start with the opcode, ‘ `00100100` ’ (24h) for `BFSU` , or ‘ `00100110` ’ (26h) for `BFCU` , followed by the unbanked SFR register address during SPI clocks, 9 through 16. In terms of timing and automatic address increment, they behave almost identically to the `WCRU` opcode. 

`BFSU` and `BFCU` function in the same manner as `BFS` and `BFC` , by setting or clearing individual bits in the target register through the use of a bit mask. They are also used in the same situations as `BFS` and `BFC` ; namely, when it is necessary to manipulate a single control bit or interrupt flag in a dynamic situation, while avoiding the disruption of other bits. See **Section 4.6.1.3 “BFS and BFC Opcodes”** for a detailed explanation. 

- **Note 1:** Unlike `WCRU` , `BFSU` and `BFCU` cannot be used to modify MAC or MII registers. Never use these opcodes on MAC and MII registers. 

   - **2:** `BFSU` and `BFCU` opcodes have no effect on any SFR in the unbanked region <u>(addresses 80h through 9Fh).</u> 

#### **TABLE 4-5: N-BYTE UNBANKED SFR INSTRUCTIONS** 

|**Instruction**|**Mnemonic**|**Opcode**||**Argument**||
|---|---|---|---|---|---|
|||**1st Byte**|**2nd Byte**|**3rd Byte**|**Nth Byte**|
|Read Control Register(s), Unbanked|`RCRU`|`0010 0000`|`AAAA AAAA`|`xxxx xxxx`|`XXXX XXXX`|
|Write Control Register(s), Unbanked|`WCRU`|`0010 0010`|`AAAA AAAA`|`dddd dddd`|`DDDD DDDD`|
|Bit Field(s)Set, Unbanked|`BFSU`|`0010 0100`|`AAAA AAAA`|`dddd dddd`|`DDDD DDDD`|
|Bit Field(s)Clear, Unbanked|`BFCU`|`0010 0110`|`AAAA AAAA`|`dddd dddd`|`DDDD DDDD`|



**Legend:** `x` / `X` = read data (LSB/MSB), `d` / `D` = write data (LSB/MSB), `A` = unbanked SFR address. ‘ `X` ’ and ‘ `D` ’ are optional. 

DS39935C-page 48 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### 4.6.3 SRAM BUFFER OPERATIONS 

The six N-byte SRAM instructions function in a similar manner to the banked SFR instructions, in that they use a single byte opcode to define the operation and target register. In terms of timing, they are virtually identical, as shown in Figure 4-7. 

Like all other opcodes, data is presented on the SI pin, MSb first. For all instructions, the first byte of data is the opcode. If the instruction is a write opcode, the next bytes are the data to be written. For read instructions, the next bytes are don’t cares. 

For write instructions, the SO pin is actively driven with indeterminate ‘ `1` ’s or ‘ `0` ’s while the CS pin is driven low. For read instructions, random data is clocked out on 

SO during SCK clocks, 1 through 8. Starting with the 9th clock, data is clocked out byte-wise on SO, MSb first. 

As long as the CS pin is held low, the instruction continues to execute, automatically incrementing to the next SRAM address according to the pointer wrapping rules described in **Section 3.5.5 “Indirect SRAM Buffer Access”** . The associated read or write pointer SFRs are automatically updated for each 8 SCK clocks. To terminate the read or write operation, the CS signal must be returned high. 

There are 6 instructions divided equally between read and write instructions. They are summarized in Table 4-6. 

#### **FIGURE 4-7: N-BYTE SPI OPCODE (SRAM BUFFER OPERATIONS)** 

##### **Write Operation** 



<!-- Start of picture text -->
CS<br>1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27<br>SCK<br>SI 0 0 1 c4 c3 c2 1 0 d7 d6 d5 d4 d3 d2 d1 d0 D7 D6 D5 D4 D3 D2 D1 D0 D7 D6 D5<br>Opcode Write 1st Byte Write 2nd Byte Addition al<br>(optional)<br>SO Hi-Z x x x x x x x x x x x x x x x x x x x x x x x x x x x<br>Read Operation<br>CS<br>1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27<br>SCK<br>SI 0 0 1 c4 c3 c2 0 0<br>Opcode Read 1st Byte Read 2nd Byte Addition al<br>(optional)<br>SO Hi-Z x x x x x x x x d7 d6 d5 d4 d3 d2 d1 d0 D7 D6 D5 D4 D3 D2 D1 D0 D7 D6 D5<br><!-- End of picture text -->

DS39935C-page 49 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

#### **TABLE 4-6: N-BYTE SRAM INSTRUCTIONS** 

|**Instruction**|**Mnemonic**|**Opcode**||**Argument**||
|---|---|---|---|---|---|
|||**1st Byte**|**2nd Byte**|**3rd Byte**|**Nth Byte**|
|Read Data from EGPDATA|`RGPDATA`|`0010 1000`|`xxxx xxxx`|`XXXX XXXX`|`XXXX XXXX`|
|Write Data from EGPDATA|`WGPDATA`|`0010 1010`|`dddd dddd`|`DDDD DDDD`|`DDDD DDDD`|
|Read Data from ERXDATA|`RRXDATA`|`0010 1100`|`xxxx xxxx`|`XXXX XXXX`|`XXXX XXXX`|
|Write Data from ERXDATA|`WRXDATA`|`0010 1110`|`dddd dddd`|`DDDD DDDD`|`DDDD DDDD`|
|Read Data from EUDADATA|`RUDADATA`|`0011 0000`|`xxxx xxxx`|`XXXX XXXX`|`XXXX XXXX`|
|Write Data from EUDADATA|`WUDADATA`|`0011 0010`|`dddd dddd`|`DDDD DDDD`|`DDDD DDDD`|



**Legend:** `x` / `X` = read data (LSB/MSB), `d` / `D` = write data (LSB/MSB). ‘ `X` ’ and ‘ `D` ’ are optional. 

DS39935C-page 50 

 2010 Microchip Technology Inc. 

