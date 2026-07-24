<!-- Chapter: 14.0 Direct Memory Access (DMA) Controller | pages 125-126 -->

**ENC424J600/624J600** 

## **14.0 DIRECT MEMORY ACCESS (DMA) CONTROLLER** 

ENC424J600/624J600 devices incorporate a Direct Memory Access (DMA) controller to reduce the burden on the host processor. The module serves the following purposes: 

- Copying data from one part of the packet buffer to another. 

- Copying data between the packet buffer and one of the memory mapped cryptographic engines. 

- Calculating a 16-bit checksum over a block of data, compatible with the checksum used in standard protocols, such as IP and TCP. 

In general, the application configures the DMA operation parameters (such as source and destination addresses), then sets the DMAST (ECON1<5>) bit to start the transfer or calculation. The hardware automatically clears the bit when the operation finishes. Additionally, the module can be configured to set an interrupt flag on completion, as detailed in **Section 13.0 “Interrupts”** . 

The DMA module follows the same address wrap-around logic as the indirect memory access interfaces described in **Section 3.5.5 “Indirect SRAM Buffer Access”** . When a read or write operation reaches the end of the User-Defined Area (UDA) specified by   EUDAND, it automatically wraps to EUDAST. When an operation reaches the end of the general purpose buffer, as indicated by ERXST – 1, it automatically wraps to 0000h. Finally, when an operation reaches the end of the receive buffer (the last address in the physical memory space), it automatically wraps to ERXST. If any of these areas share an ending address, the UDA wrapping will take priority, followed by the general purpose buffer wrapping, then the receive buffer. The wrap-around applies to both the source and destination addresses as an operation progresses. 

Although memory is organized by the 16-bit word, the DMA accepts any byte address as the source and destination. It is also capable of operation over an even or an odd number of bytes. Internally, the DMA uses 16-bit accesses, so optimal efficiency is achieved when both the source and destination addresses are even, or when both are odd. Copy operations from an odd source address to an even destination address or vice versa are allowed; however, performance will be diminished by approximately 50% relative to copy operation on addresses that are aligned to each other. 

It is recommended that DMA configuration parameters (such as address pointers and operation selection bits) not be modified while DMAST (ECON1<5>) is set and the DMA is active. This requirement is additionally true for the EUDAND Pointer, even if it is not located anywhere within the source or destination memory ranges of the DMA. After processing each memory word, the DMA performs the necessary address wrap-around checks to increment to the next address(es). If the host controller writes to EUDAND at the exact moment the DMA is performing an address wrap-around check, it is possible that the EUDAND register will be in a temporary incoherent state and the DMA source or destination address will wrap to the EUDAST value unintentionally. 

Depending upon the operation and the alignment of the source and destination addresses, the DMA module typically requires between one and three clock cycles of OSC1 per 16-bit word. Any DMA operation in progress can be cancelled by clearing the DMAST bit. 

### **14.1 Copying Memory** 

The DMA can copy any length of data from any address to any destination, including the corner case when the length is zero. Source and destination addresses may be within the implemented SRAM area (0000h through 5FFFh) or the cryptographic data area (7800h through 7C4Fh). It is not possible to use the DMA to read or write from SFRs. 

Before initiating the first copy operation, verify that the ETHEN (ECON2<15>) and CLKRDY (ESTAT<12>) bits are set. This does not need to be done for subsequent operations. 

To copy data from one location to another: 

1. Verify that the values of ERXST, EUDAND and EUDAST (if applicable) are selecting the desired buffer wrapping configuration. 

2. Verify that DMAST (ECON1<5>) is clear, indicating that the module is Idle. 

3. Set DMACPY (ECON1<4>) to select a copy operation. 

4. Optionally, set DMANOCS (ECON1<2>) to prevent a checksum calculation. 

5. Set EDMAST to point to the source address. 

6. Set EDMADST to point to the destination address. 

7. Set EDMALEN to indicate the number of bytes to copy. 

8. Set DMAST to initiate the operation. 

9. Wait for the hardware to clear DMAST to indicate completion. If the DMA interrupt is enabled, it will be triggered when DMAST is cleared. 

DS39935C-page 123 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

Copy operations are performed starting with the first byte or word at the source address and incrementing forward. It is legal to use the DMA to move a block of data backwards in memory, even if the source and destination memory ranges overlap. For example, if a 65-byte packet of data was located starting at memory address 0001h, and the application wished to move the whole packet to address 0000h, it may simply program EDMAST to 0001h and EDMADST to 0000h. The non-overlapping byte at address 00041h will remain unchanged. Similarly, it is also legal to move a block of data from an even aligned address to an immediately prior odd aligned address. For example, moving from 0002h to 0001h will work correctly with the final non-overlapping byte again remaining unchanged. 

Since copy operations start at the beginning of the source address range and increment forward (as opposed to starting at the end of the source range and incrementing backwards), it is not possible to move blocks of data forward towards a higher memory address if the source and destination address ranges overlap. To perform this operation, the application must copy the source data to a non-overlapping temporary buffer location and then copy it from the temporary buffer to the final destination. 

### **14.2 Checksum Calculations** 

The DMA module can compute an IP checksum value over a given range of bytes. Checksums can be calculated over a specific range of memory, or simultaneously as a copy operation progresses. Remember to verify that the values of ERXST, EUDAND and EUDAST (if applicable) are selecting the desired buffer wrapping configuration before starting any checksum operation. 

The checksum calculation logic treats the source data as a series of 16-bit big-endian integers. If the source data has an odd number of bytes, a padding byte of 00h will be added for the calculation. (This byte is not copied to the destination if the checksum is part of a copy operation.) The calculated checksum is the 16-bit one’s complement of the one’s complement sum of all 16-bit integers in the series. For example, if the bytes included in the checksum were {89h, ABh, CDh}, the checksum would begin by calculating 89ABh + CD00h. A carry would occur and the result would be 56ACh. That value would be complemented to yield a checksum of A953h. 

To calculate a checksum without copying data: 

1. Verify that DMAST (ECON1<5>) is clear, indicating that the module is Idle. 

2. Clear DMACPY (ECON1<4>) to prevent a copy operation. 

3. Clear DMANOCS (ECON1<2>) to select a checksum calculation. 

4. Clear DMACSSD (ECON1<3>) to use the default seed of 0000h. See the paragraph below to seed a checksum with another value. 

5. Set EDMAST to point to the source address. 

6. Set EDMALEN to indicate the length of the input data. 

7. Set DMAST to initiate the operation. 

8. Wait for the hardware to clear DMAST to indicate completion. If the DMA interrupt is enabled, it will be triggered when DMAST is cleared. 

9. Read the computed checksum from EDMACS. 

To calculate a checksum while copying data: 

1. Verify that DMAST is clear, indicating that the module is Idle. 

2. Set DMACPY to select a copy operation. 

3. Clear DMANOCS to select a checksum calculation. 

4. Clear DMACSSD to use the default seed of 0000h. See the paragraph below to seed a checksum with another value. 

5. Set EDMAST to point to the source address. 

6. Set EDMADST to point to the destination address. 

7. Set EDMALEN to indicate the number of bytes to copy. 

8. Set DMAST to initiate the operation. 

9. Wait for the hardware to clear DMAST to indicate completion. If the DMA interrupt is enabled, it will be triggered when DMAST is cleared. 

10. Read the computed checksum from EDMACS. 

The checksum can be seeded with a previous value if required. Seeding may be useful when attempting to compute a checksum over non-contiguous blocks of data. To seed the checksum, set DMACSSD (ECON1<3>) before initiating the operation. The checksum calculation is seeded with the one’s complement of the value contained in EDMACS prior to the start of the DMA operation. 

### **14.3 DMA Performance** 

The DMA controller can operate at any time, without any regard to other modules in the device. Several factors affect its speed of operation, including: 

- Ethernet transmit and receive utilization, especially at 100 Mbps 

- SPI or PSP read or write operations to the SRAM 

- Operating mode (copy versus checksum only) 

- Even-to-odd or odd-to-even source and destination addresses (Copy mode) 

Neglecting the time it takes software to program the DMA control SFRs, under typical unloaded conditions, the DMA will have a Checksum Only mode throughput of 100 Mbytes/second. Copy mode (with or without checksum) will achieve a typical throughput of 50 Mbytes/second when the source and destination addresses share the same alignment. Differing source and destination alignment would slow the process to 33.3 Mbytes/second. 

Worst case conditions can cut the DMA throughput by no more than half of the typical values. 

DS39935C-page 124 

 2010 Microchip Technology Inc. 

