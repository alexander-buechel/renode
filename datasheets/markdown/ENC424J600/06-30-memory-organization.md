<!-- Chapter: 3.0 Memory Organization | pages 19-40 -->

**ENC424J600/624J600** 

## **3.0 MEMORY ORGANIZATION** 

All memory in ENC424J600/624J600 devices is implemented as volatile RAM. Functionally, there are four unique memories: 

- Special Function Registers (SFRs) 

- PHY Special Function Registers 

- Cryptographic Data Memory 

- SRAM Buffer 

The SFRs configure, control and provide status information for most of the device. They are directly accessible through the I/O interface. 

The PHY SFRs configure, control and provide status information for the PHY module. They are located inside the PHY module and isolated from all other normal SFRs, so they are not directly accessible through the I/O interface. 

The cryptography data memory is used to store key and data material for the modular exponentiation, AES and MD5/SHA-1 hashing engines. This memory area can only be accessed through the DMA module. 

The SRAM buffer is a bulk 12K x 16-bit (24 Kbyte) RAM array used for TX and RX packet buffering, as well as general purpose storage by the host microcontroller. Although the SRAM uses a 16-bit word, it is byte-writable. This memory is indirectly accessible through pointers on all I/O interfaces. It can also be accessed directly through the PSP interfaces. 

### **3.1 I/O Interface and Memory Map** 

Depending on the I/O interface selected, the four memories are arranged into two or three different memory address spaces. When the serial interface is selected, the memories are grouped into three address spaces. When one of the parallel interfaces is selected, they are arranged into two address spaces. In all cases, the PHY SFRs reside in their own memory address space. 

#### 3.1.1 SPI INTERFACE MAP 

When the SPI interface is selected, the device memory map is comprised of three memory address spaces (Figure ): 

- the SFR area 

- the main memory area 

- the PHY register area 

The SFR area is directly accessible to the user. This is a linear memory space that is 160 bytes long. For efficiency, the SFR area can be addressed as four banks of 32 bytes each, starting at the beginning of the space (00h), with an additional unbanked area of 32 bytes at the end of the SFR memory. Banked addressing allows SFRs to be addressed with fewer address bits being exchanged over the serial interface for each transaction. This decreases protocol overhead and enhances performance. SFRs can also be directly addressed by their 8-bit unbanked addresses using unbanked SPI commands. This allows for a simpler interface whenever transaction overhead is not critical. 

The main memory area is organized as a linear, byte-addressable space of 32 Kbytes. Of this, the first 24-Kbyte area (0000h through 5FFFh) is implemented as the SRAM buffer. The buffer is accessed by the device using several SFRs as memory pointers and virtual data window registers, as described in **Section 3.5.5 “Indirect SRAM Buffer Access”** . 

Addresses in the main memory area, between 7800h and 7C4Fh, are mapped to the memory for the cryptographic data modules. These addresses are not directly accessible through the SPI interface; they can only be accessed through the DMA. 

The PHY SFRs are the final memory space. This is a linear, word-addressable memory space of 32 words. This area is only accessible by the MIIM interface (see **Section 3.3 “PHY Special Function Registers”** for more details). 

**FIGURE 3-1: ENC424J600/624J600 MEMORY MAP WITH SPI INTERFACE** 



<!-- Start of picture text -->
SFR Area Unbanked Opcodes Pointers<br>Banked Opcodes Main Area 0000h<br>00h 00h<br>Bank 0<br>1Fh 1Fh<br>00h 20h<br>Bank 1<br>SRAM Buffer<br>1Fh 3Fh<br>00h 40h<br>Bank 2<br>1Fh 5Fh<br>00h 60h<br>Bank 3 5FFFh<br>1Fh 7Fh<br>Unbanked 80h Unimplemented<br>(inaccessible using<br>banked opcodes) 9Fh<br>7800h<br>Cryptographic Data<br>PHY Register  MIREGADR (DMA access only)<br>Area 7C4Fh<br>00h<br>16-Bit, MIIM Access Only Unimplemented 7FFFh<br>1Fh<br><!-- End of picture text -->

DS39935C-page 17 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

#### 3.1.2 PSP INTERFACE MAPS 

When one of the parallel interfaces is selected, the memory map is very different from the SPI map. There are two different memory address spaces (Figure 3-2): 

- the main memory area 

- the PHY register area 

As in the serial memory map, the main memory area is a linear, byte-addressable space of 32 Kbytes, with the SRAM buffer located in the first 24-Kbyte region. The cryptographic data memory is also mapped to the same location as in the serial memory map. The main difference is that the SFRs are now located to an area with a higher address than the cryptographic data space. Additional memory areas above the SFRs are reserved for their accompanying Bit Set and Bit Clear registers. 

Except for the cryptographic data memory, all addresses in the main memory area are directly accessible using the PSP bus. As with the serial interface, the cryptographic memory can only be accessed through the DMA. 

The difference between the 8-bit and 16-bit interfaces is how the SRAM buffer is addressed by the external address bus. In 16-bit data modes, the address bus treats the buffer as a 16-byte wide, word-addressable space, spanning 000h to 3FFFh. In 8-bit data modes, the address bus treats the buffer as an 8-bit, byte-addressable space, ranging from 0000h to 7FFFh. In either case, the SFRs used as memory pointers still address the buffer as a byte-wide, byte-addressable space. 

The PHY SFR space is implemented in the same manner as the SPI interface described above. 

In both 8-bit and 16-bit PSP modes, full device functionality can be realized without using the full width of the address bus. This is because the SRAM buffer can still be read and written to by using SFR pointers. In practical terms, this can allow designers in space or pin constrained applications to only connect a subset of the A or AD address pins to the host microcontroller. For example, in the 8-Bit Multiplexed PSP Modes 5 or 6, tying pins, AD<14:9> to VDD, still allows direct address access to all SFRs. This reduces the number of pins required for connection to the host controller, including the interface control pins to 12 or 13. 

**FIGURE 3-2: ENC424J600/624J600 MEMORY MAPS FOR PSP INTERFACES**<sup>**(1)**</sup> 



<!-- Start of picture text -->
8-Bit PSP 16-Bit PSP<br>Main Area Main Area<br>PSP Address Bus and  PSP Address Bus (Word Address)<br>All Pointers Pointers (Byte Address)<br>0000h 0000h 0000h<br>SRAM Buffer SRAM Buffer<br>5FFFh 5FFFh 2FFFh<br>Unimplemented Unimplemented<br>7800h (2) 7800h (2)<br>Cryptographic Data Cryptographic Data<br>(DMA access only) (DMA access only)<br>7C4Fh (2) 7C4Fh (2)<br>Unimplemented Unimplemented<br>7E00h 3F00h<br>Special Function<br>Special Function Registers (R/W)<br>Registers (R/W) 7E9Fh 3F4Fh<br>7F00h 3F80h<br>SFR Bit Set Registers 7F7Fh SFR Bit Set Registers 3FBFh<br>7F80h 3FC0h<br>SFR Bit Clear Registers SFR Bit Clear Registers<br>7FFFh 3FFFh<br>MIREGADR MIREGADR<br>PHY Register Area PHY Register Area<br>00h 00h<br>16-Bit, MIIM Access Only 1Fh 16-Bit, MIIM Access Only 1Fh<br>Note 1: Memory areas not shown to scale.<br>2: Addresses in this range are accessible only through internal address pointers of the DMA module.<br><!-- End of picture text -->

DS39935C-page 18 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

### **3.2 Special Function Registers** 

The SFRs provide the main interface between the host controller and the on-chip Ethernet controller logic. Writing to these registers controls the operation of the interface, while reading the registers allows the host controller to monitor operations. 

All registers are 16 bits wide. On the SPI and 8-bit PSP interfaces, which are inherently byte-oriented, the registers are split into separate high and low locations which are designated by an “H” or “L” suffix, respectively. All registers are organized in little-endian format such that the low byte is always at the lower memory address. 

Some of the available addresses are unimplemented or marked as reserved. These locations should not be written to. Data read from reserved locations should be ignored. Reading from unimplemented locations will return ‘ `0` ’. When reading and writing to registers which contain reserved bits, any rules stated in the register definition should be observed. 

The addresses of all user-accessible registers are provided in Tables 3-1 through 3-6. A complete bit level listing of the SFRs is presented in Table 3-7 (page 26). 

#### 3.2.1 E REGISTERS 

SFRs with names starting with “E” are the primary control and pointer registers. They configure and control all of the (non-MAC) top-level features of the device, as well as manipulate the pointers that define the memory buffers. These registers can be read and written in any order, with any length, without concern for address alignment. 

#### 3.2.3 SPI REGISTER MAP 

As previously described, the SFR memory is partitioned into four banks plus a special region that is not bank addressable. Each bank is 32 bytes long and addressed by a 5-bit address value. All SFR memory may also be accessed via unbanked SPI opcodes which use a full 8-bit address to form a linear address map without banking. 

The last 10 bytes (16h to 1Fh) of all SPI banks point to a common set of five registers: EUDAST, EUDAND, ESTAT, EIR and ECON1. These are key registers used in controlling and monitoring the operation of the device. Their common banked addresses allow easy access without switching the bank. 

The SPI interface implements a comprehensive instruction set that allows for reading and writing of registers, as well as setting and clearing individual bits or bit fields within registers. The SPI instruction set is explained in detail in **Section 4.0 “Serial Peripheral Interface (SPI)”** . 

The SFR map for the SPI interface is shown in Table 3-1. Registers are presented by a bank. The banked (5-bit) address applicable to the registers in each row is shown in the left most column. The unbanked (8-bit) address for each register is shown to the immediate left of the register name. 

**Note:** SFRs in the unbanked region (80h through 9Fh) cannot be accessed using banked addressing. The use of an unbanked SFR opcode is required to perform operations on these registers. 

#### 3.2.2 MAC REGISTERS 

SFRs with names that start with “MA” or “MI” are implemented in the MAC module hardware. For this reason, their operation differs from “E” registers in two ways. 

First, MAC registers support read and write operations only. Individual bit set and bit clear operations cannot be performed. 

Additionally, MAC registers must always be written as a 16-bit word, regardless of the I/O interface being used. That is, on the SPI or 8-bit PSP interfaces, all write operations must be performed by writing to the low byte, followed by a write to the associated high byte. On 16-bit PSP interfaces, both write enables or byte selects must be asserted to perform the 16-bit write. Non-sequential writes, such as writing to the low byte of one MAC register, the low byte of a second MAC register and then the high byte of the first register cannot be performed. 

DS39935C-page 19 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

#### **TABLE 3-1: ENC424J600/624J600 SFR MAP (SPI INTERFACE)** 

|**gister**<br>**es**|**(**|**Bank 0**<br>**00h offset)**|**(2**|**Bank 1**<br>**0h offset)**|**(**|**Bank 2**<br>**40h offset)**|**(6**|**Bank 3**<br>**0h offset)**|**U**<br>**(**|**nbanked**<sup>**(1)**</sup><br>**80h offset)**|
|---|---|---|---|---|---|---|---|---|---|---|
|**Banked Re**<br>**Address**|**Unbanked**<br>**Address**|**Name**|**Unbanked**<br>**Address**|**Name**|**Unbanked**<br>**Address**|**Name**|**Unbanked**<br>**Address**|**Name**|**Unbanked**<br>**Address**|**Name**|
|00|00|ETXSTL|20|EHT1L|40|MACON1L|60|MAADR3L|80|EGPDATA<sup>**(2)**</sup>|
|01|01|ETXSTH|21|EHT1H|41|MACON1H|61|MAADR3H|81|Reserved|
|02|02|ETXLENL|22|EHT2L|42|MACON2L|62|MAADR2L|82|ERXDATA<sup>**(2)**</sup>|
|03|03|ETXLENH|23|EHT2H|43|MACON2H|63|MAADR2H|83|Reserved|
|04|04|ERXSTL|24|EHT3L|44|MABBIPGL|64|MAADR1L|84|EUDADATA<sup>**(2)**</sup>|
|05|05|ERXSTH|25|EHT3H|45|MABBIPGH|65|MAADR1H|85|Reserved|
|06|06|ERXTAILL|26|EHT4L|46|MAIPGL|66|MIWRL|86|EGPRDPTL|
|07|07|ERXTAILH|27|EHT4H|47|MAIPGH|67|MIWRH|87|EGPRDPTH|
|08|08|ERXHEADL|28|EPMM1L|48|MACLCONL|68|MIRDL|88|EGPWRPTL|
|09|09|ERXHEADH|29|EPMM1H|49|MACLCONH|69|MIRDH|89|EGPWRPTH|
|0A|0A|EDMASTL|2A|EPMM2L|4A|MAMXFLL|6A|MISTATL|8A|ERXRDPTL|
|0B|0B|EDMASTH|2B|EPMM2H|4B|MAMXFLH|6B|MISTATH|8B|ERXRDPTH|
|0C|0C|EDMALENL|2C|EPMM3L|4C|Reserved|6C|EPAUSL|8C|ERXWRPTL|
|0D|0D|EDMALENH|2D|EPMM3H|4D|Reserved|6D|EPAUSH|8D|ERXWRPTH|
|0E|0E|EDMADSTL|2E|EPMM4L|4E|Reserved|6E|ECON2L|8E|EUDARDPTL|
|0F|0F|EDMADSTH|2F|EPMM4H|4F|Reserved|6F|ECON2H|8F|EUDARDPTH|
|10|10|EDMACSL|30|EPMCSL|50|Reserved|70|ERXWML|90|EUDAWRPTL|
|11|11|EDMACSH|31|EPMCSH|51|Reserved|71|ERXWMH|91|EUDAWRPTH|
|12|12|ETXSTATL|32|EPMOL|52|MICMDL|72|EIEL|92|Reserved|
|13|13|ETXSTATH|33|EPMOH|53|MICMDH|73|EIEH|93|Reserved|
|14|14|ETXWIREL|34|ERXFCONL|54|MIREGADRL|74|EIDLEDL|94|Reserved|
|15|15|ETXWIREH|35|ERXFCONH|55|MIREGADRH|75|EIDLEDH|95|Reserved|
|16|16|EUDASTL|36|EUDASTL|56|EUDASTL|76|EUDASTL|96|Reserved|
|17|17|EUDASTH|37|EUDASTH|57|EUDASTH|77|EUDASTH|97|Reserved|
|18|18|EUDANDL|38|EUDANDL|58|EUDANDL|78|EUDANDL|98|Reserved|
|19|19|EUDANDH|39|EUDANDH|59|EUDANDH|79|EUDANDH|99|Reserved|
|1A|1A|ESTATL|3A|ESTATL|5A|ESTATL|7A|ESTATL|9A|Reserved|
|1B|1B|ESTATH|3B|ESTATH|5B|ESTATH|7B|ESTATH|9B|Reserved|
|1C|1C|EIRL|3C|EIRL|5C|EIRL|7C|EIRL|9C|Reserved|
|1D|1D|EIRH|3D|EIRH|5D|EIRH|7D|EIRH|9D|Reserved|
|1E|1E|ECON1L|3E|ECON1L|5E|ECON1L|7E|ECON1L|9E|—|
|1F|1F|ECON1H|3F|ECON1H|5F|ECON1H|7F|ECON1H|9F|—|



- **Note 1:** Unbanked SFRs can be accessed only by unbanked SPI opcodes. 

   - **2:** When using these registers to access the SRAM buffer, use only the N-byte SRAM instructions. See **Section 4.6.2 “Unbanked SFR Operations”** and **Section 4.6.3 “SRAM Buffer Operations”** for more details. 

DS39935C-page 20 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### 3.2.4 PSP REGISTER MAP 

When using a PSP interface, the SFR memory is linear; all registers are directly accessible without banking. To maintain consistency with the SPI interface, the EUDAST, EUDAND, ESTAT, EIR and ECON1 registers are instantiated in four locations in the PSP memory maps. Users may opt to use any one of these four locations. 

The SFR maps for the 8-bit and 16-bit PSP interfaces are shown in Table 3-2 and Table 3-3, respectively. 

**TABLE 3-2: ENC424J600/624J600 SFR MAP (BASE REGISTER MAP, 8-BIT PSP INTERFACE)** 

|**Addr**|**Name**|**Addr**|**Name**|**Addr**|**Name**|**Addr**|**Name**|**Addr**|**Name**|
|---|---|---|---|---|---|---|---|---|---|
|7E00|ETXSTL|7E20|EHT1L|7E40|MACON1L|7E60|MAADR3L|7E80|EGPDATA|
|7E01|ETXSTH|7E21|EHT1H|7E41|MACON1H|7E61|MAADR3H|7E81|Reserved|
|7E02|ETXLENL|7E22|EHT2L|7E42|MACON2L|7E62|MAADR2L|7E82|ERXDATA|
|7E03|ETXLENH|7E23|EHT2H|7E43|MACON2H|7E63|MAADR2H|7E83|Reserved|
|7E04|ERXSTL|7E24|EHT3L|7E44|MABBIPGL|7E64|MAADR1L|7E84|EUDADATA|
|7E05|ERXSTH|7E25|EHT3H|7E45|MABBIPGH|7E65|MAADR1H|7E85|Reserved|
|7E06|ERXTAILL|7E26|EHT4L|7E46|MAIPGL|7E66|MIWRL|7E86|EGPRDPTL|
|7E07|ERXTAILH|7E27|EHT4H|7E47|MAIPGH|7E67|MIWRH|7E87|EGPRDPTH|
|7E08|ERXHEADL|7E28|EPMM1L|7E48|MACLCONL|7E68|MIRDL|7E88|EGPWRPTL|
|7E09|ERXHEADH|7E29|EPMM1H|7E49|MACLCONH|7E69|MIRDH|7E89|EGPWRPTH|
|7E0A|EDMASTL|7E2A|EPMM2L|7E4A|MAMXFLL|7E6A|MISTATL|7E8A|ERXRDPTL|
|7E0B|EDMASTH|7E2B|EPMM2H|7E4B|MAMXFLH|7E6B|MISTATH|7E8B|ERXRDPTH|
|7E0C|EDMALENL|7E2C|EPMM3L|7E4C|Reserved|7E6C|EPAUSL|7E8C|ERXWRPTL|
|7E0D|EDMALENH|7E2D|EPMM3H|7E4D|Reserved|7E6D|EPAUSH|7E8D|ERXWRPTH|
|7E0E|EDMADSTL|7E2E|EPMM4L|7E4E|Reserved|7E6E|ECON2L|7E8E|EUDARDPTL|
|7E0F|EDMADSTH|7E2F|EPMM4H|7E4F|Reserved|7E6F|ECON2H|7E8F|EUDARDPTH|
|7E10|EDMACSL|7E30|EPMCSL|7E50|Reserved|7E70|ERXWML|7E90|EUDAWRPTL|
|7E11|EDMACSH|7E31|EPMCSH|7E51|Reserved|7E71|ERXWMH|7E91|EUDAWRPTH|
|7E12|ETXSTATL|7E32|EPMOL|7E52|MICMDL|7E72|EIEL|7E92|Reserved|
|7E13|ETXSTATH|7E33|EPMOH|7E53|MICMDH|7E73|EIEH|7E93|Reserved|
|7E14|ETXWIREL|7E34|ERXFCONL|7E54|MIREGADRL|7E74|EIDLEDL|7E94|Reserved|
|7E15|ETXWIREH|7E35|ERXFCONH|7E55|MIREGADRH|7E75|EIDLEDH|7E95|Reserved|
|7E16|EUDASTL|7E36|EUDASTL|7E56|EUDASTL|7E76|EUDASTL|7E96|Reserved|
|7E17|EUDASTH|7E37|EUDASTH|7E57|EUDASTH|7E77|EUDASTH|7E97|Reserved|
|7E18|EUDANDL|7E38|EUDANDL|7E58|EUDANDL|7E78|EUDANDL|7E98|Reserved|
|7E19|EUDANDH|7E39|EUDANDH|7E59|EUDANDH|7E79|EUDANDH|7E99|Reserved|
|7E1A|ESTATL|7E3A|ESTATL|7E5A|ESTATL|7E7A|ESTATL|7E9A|Reserved|
|7E1B|ESTATH|7E3B|ESTATH|7E5B|ESTATH|7E7B|ESTATH|7E9B|Reserved|
|7E1C|EIRL|7E3C|EIRL|7E5C|EIRL|7E7C|EIRL|7E9C|Reserved|
|7E1D|EIRH|7E3D|EIRH|7E5D|EIRH|7E7D|EIRH|7E9D|Reserved|
|7E1E|ECON1L|7E3E|ECON1L|7E5E|ECON1L|7E7E|ECON1L|7E9E|—|
|7E1F|ECON1H|7E3F|ECON1H|7E5F|ECON1H|7E7F|ECON1H|7E9F|—|



DS39935C-page 21 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

**TABLE 3-3: ENC424J600/624J600 SFR MAP (BASE REGISTER MAP, 16-BIT PSP INTERFACE)** 

|**Addr**|**Name**|**Addr**|**Name**|**Addr**|**Name**|**Addr**|**Name**|**Addr**|**Name**|
|---|---|---|---|---|---|---|---|---|---|
|3F00|ETXST|3F10|EHT1|3F20|MACON1|3F30|MAADR3|3F40|EGPDATA|
|3F01|ETXLEN|3F11|EHT2|3F21|MACON2|3F31|MAADR2|3F41|ERXDATA|
|3F02|ERXST|3F12|EHT3|3F22|MABBIPG|3F32|MAADR1|3F42|EUDADATA|
|3F03|ERXTAIL|3F13|EHT4|3F23|MAIPG|3F33|MIWR|3F43|EGPRDPT|
|3F04|ERXHEAD|3F14|EPMM1|3F24|MACLCON|3F34|MIRD|3F44|EGPWRPT|
|3F05|EDMAST|3F15|EPMM2|3F25|MAMXFL|3F35|MISTAT|3F45|ERXRDPT|
|3F06|EDMALEN|3F16|EPMM3|3F26|Reserved|3F36|EPAUS|3F46|ERXWRPT|
|3F07|EDMADST|3F17|EPMM4|3F27|Reserved|3F37|ECON2|3F47|EUDARDPT|
|3F08|EDMACS|3F18|EPMCS|3F28|Reserved|3F38|ERXWM|3F48|EUDAWRPT|
|3F09|ETXSTAT|3F19|EPMO|3F29|MICMD|3F39|EIE|3F49|Reserved|
|3F0A|ETXWIRE|3F1A|ERXFCON|3F2A|MIREGADR|3F3A|EIDLED|3F4A|Reserved|
|3F0B|EUDAST|3F1B|EUDAST|3F2B|EUDAST|3F3B|EUDAST|3F4B|Reserved|
|3F0C|EUDAND|3F1C|EUDAND|3F2C|EUDAND|3F3C|EUDAND|3F4C|Reserved|
|3F0D|ESTAT|3F1D|ESTAT|3F2D|ESTAT|3F3D|ESTAT|3F4D|Reserved|
|3F0E|EIR|3F1E|EIR|3F2E|EIR|3F3E|EIR|3F4E|Reserved|
|3F0F|ECON1|3F1F|ECON1|3F2F|ECON1|3F3F|ECON1|3F4F|—|



#### 3.2.4.1 PSP Bit Set and Bit Clear Registers 

A major difference between the SPI and PSP memory maps is the inclusion of companion Bit Set and Bit Clear registers for many of the E registers. Since the PSP interface allows direct access to memory locations, without a command interpreter, there are no instructions implemented to perform single bit manipulations. Instead, this interface implements separate Bit Set and Bit Clear registers, allowing users to individually work with volatile bits (such as interrupt flags) without the risk of disturbing the values of other bits. Setting the bit(s) in one of these registers sets or clears the corresponding bit(s) in the base register. 

In the PSP interface, Bit Set and Bit Clear registers are located in different areas of the addressable memory space from their corresponding “base” SFRs. The address of the registers is always at a fixed offset from their corresponding base register. For the 8-bit interface, the offset is 100h (Set) or 180h (Clear). For the 16-bit interface, the offset is 80H (Set) or C0 (Clear). Symbolically, the names of the companion registers are the names of the base registers, plus the suffix form “-SET” (or “-SETH/SETL”) for Bit Set registers and “-CLR” (“-CLRH/CLRL”) for Bit Clear registers. 

Most SFRs have their own pair of Bit Set and Bit Clear registers. However, these SFRs do not: 

- MAC registers, including MI registers for PHY access 

- Read-only status registers (ERXHEAD, ETXSTAT, ETXWIRE and ESTAT) 

- All of the SRAM Buffer Pointers and data windows (SFRs located at 7E80h to 7E9Fh in the 8-bit interface, or 3F40h to 3F4Fh in the 16-bit interface) 

The Bit Set and Bit Clear registers for the 8-bit PSP interface are listed in Table 3-4 and Table 3-5, respectively. The registers for the 16-bit interface are listed together in Table 3-6. 

DS39935C-page 22 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

**TABLE 3-4: ENC424J600/624J600 SFR MAP (SET REGISTER MAP, 8-BIT PSP INTERFACE)** 

|**Bit Set R**|**egisters (7F00h to 7F**|**7Fh)**<sup>**(1)**</sup>||||||
|---|---|---|---|---|---|---|---|
|**Addr**|**Name**|**Addr**|**Name**|**Addr**|**Name**|**Addr**|**Name**|
|7F00|ETXSTSETL|7F20|EHT1SETL|7F40|Reserved|7F60|Reserved|
|7F01|ETXSTSETH|7F21|EHT1SETH|7F41|Reserved|7F61|Reserved|
|7F02|ETXLENSETL|7F22|EHT2SETL|7F42|Reserved|7F62|Reserved|
|7F03|ETXLENSETH|7F23|EHT2SETH|7F43|Reserved|7F63|Reserved|
|7F04|ERXSTSETL|7F24|EHT3SETL|7F44|Reserved|7F64|Reserved|
|7F05|ERXSTSETH|7F25|EHT3SETH|7F45|Reserved|7F65|Reserved|
|7F06|ERXTAILSETL|7F26|EHT4SETL|7F46|Reserved|7F66|Reserved|
|7F07|ERXTAILSETH|7F27|EHT4SETH|7F47|Reserved|7F67|Reserved|
|7F08|—|7F28|EPMM1SETL|7F48|Reserved|7F68|Reserved|
|7F09|—|7F29|EPMM1SETH|7F49|Reserved|7F69|Reserved|
|7F0A|EDMASTSETL|7F2A|EPMM2SETL|7F4A|Reserved|7F6A|Reserved|
|7F0B|EDMASTSETH|7F2B|EPMM2SETH|7F4B|Reserved|7F6B|Reserved|
|7F0C|EDMALENSETL|7F2C|EPMM3SETL|7F4C|Reserved|7F6C|EPAUSSETL|
|7F0D|EDMALENSETH|7F2D|EPMM3SETH|7F4D|Reserved|7F6D|EPAUSSETH|
|7F0E|EDMADSTSETL|7F2E|EPMM4SETL|7F4E|Reserved|7F6E|ECON2SETL|
|7F0F|EDMADSTSETH|7F2F|EPMM4SETH|7F4F|Reserved|7F6F|ECON2SETH|
|7F10|EDMACSSETL|7F30|EPMCSSETL|7F50|Reserved|7F70|ERXWMSETL|
|7F11|EDMACSSETH|7F31|EPMCSSETH|7F51|Reserved|7F71|ERXWMSETH|
|7F12|—|7F32|EPMOSETL|7F52|Reserved|7F72|EIESETL|
|7F13|—|7F33|EPMOSETH|7F53|Reserved|7F73|EIESETH|
|7F14|—|7F34|ERXFCONSETL|7F54|Reserved|7F74|EIDLEDSETL|
|7F15|—|7F35|ERXFCONSETH|7F55|Reserved|7F75|EIDLEDSETH|
|7F16|EUDASTSETL|7F36|EUDASTSETL|7F56|EUDASTSETL|7F76|EUDASTSETL|
|7F17|EUDASTSETH|7F37|EUDASTSETH|7F57|EUDASTSETH|7F77|EUDASTSETH|
|7F18|EUDANDSETL|7F38|EUDANDSETL|7F58|EUDANDSETL|7F78|EUDANDSETL|
|7F19|EUDANDSETH|7F39|EUDANDSETH|7F59|EUDANDSETH|7F79|EUDANDSETH|
|7F1A|—|7F3A|—|7F5A|—|7F7A|—|
|7F1B|—|7F3B|—|7F5B|—|7F7B|—|
|7F1C|EIRSETL|7F3C|EIRSETL|7F5C|EIRSETL|7F7C|EIRSETL|
|7F1D|EIRSETH|7F3D|EIRSETH|7F5D|EIRSETH|7F7D|EIRSETH|
|7F1E|ECON1SETL|7F3E|ECON1SETL|7F5E|ECON1SETL|7F7E|ECON1SETL|
|7F1F|ECON1SETH|7F3F|ECON1SETH|7F5F|ECON1SETH|7F7F|ECON1SETH|



**Note 1:** Bit Set and Bit Clear registers are not implemented for the base SFRs located between 7E80h and 7E9Fh. 

DS39935C-page 23 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

**TABLE 3-5: ENC424J600/624J600 SFR MAP (CLR REGISTER MAP, 8-BIT PSP INTERFACE)** 

|**Bit Clear**|**Registers (7F80h to**|**7FFFh)**<sup>**(1)**</sup>||||||
|---|---|---|---|---|---|---|---|
|**Addr**|**Name**|**Addr**|**Name**|**Addr**|**Name**|**Addr**|**Name**|
|7F80|ETXSTCLRL|7FA0|EHT1CLRL|7FC0|Reserved|7FE0|Reserved|
|7F81|ETXSTCLRH|7FA1|EHT1CLRH|7FC1|Reserved|7FE1|Reserved|
|7F82|ETXLENCLRL|7FA2|EHT2CLRL|7FC2|Reserved|7FE2|Reserved|
|7F83|ETXLENCLRH|7FA3|EHT2CLRH|7FC3|Reserved|7FE3|Reserved|
|7F84|ERXSTCLRL|7FA4|EHT3CLRL|7FC4|Reserved|7FE4|Reserved|
|7F85|ERXSTCLRH|7FA5|EHT3CLRH|7FC5|Reserved|7FE5|Reserved|
|7F86|ERXTAILCLRL|7FA6|EHT4CLRL|7FC6|Reserved|7FE6|Reserved|
|7F87|ERXTAILCLRH|7FA7|EHT4CLRH|7FC7|Reserved|7FE7|Reserved|
|7F88|—|7FA8|EPMM1CLRL|7FC8|Reserved|7FE8|Reserved|
|7F89|—|7FA9|EPMM1CLRH|7FC9|Reserved|7FE9|Reserved|
|7F8A|EDMASTCLRL|7FAA|EPMM2CLRL|7FCA|Reserved|7FEA|Reserved|
|7F8B|EDMASTCLRH|7FAB|EPMM2CLRH|7FCB|Reserved|7FEB|Reserved|
|7F8C|EDMALENCLRL|7FAC|EPMM3CLRL|7FCC|Reserved|7FEC|EPAUSCLRL|
|7F8D|EDMALENCLRH|7FAD|EPMM3CLRH|7FCD|Reserved|7FED|EPAUSCLRH|
|7F8E|EDMADSTCLRL|7FAE|EPMM4CLRL|7FCE|Reserved|7FEE|ECON2CLRL|
|7F8F|EDMADSTCLRH|7FAF|EPMM4CLRH|7FCF|Reserved|7FEF|ECON2CLRH|
|7F90|EDMACSCLRL|7FB0|EPMCSCLRL|7FD0|Reserved|7FF0|ERXWMCLRL|
|7F91|EDMACSCLRH|7FB1|EPMCSCLRH|7FD1|Reserved|7FF1|ERXWMCLRH|
|7F92|—|7FB2|EPMOCLRL|7FD2|Reserved|7FF2|EIECLRL|
|7F93|—|7FB3|EPMOCLRH|7FD3|Reserved|7FF3|EIECLRH|
|7F94|—|7FB4|ERXFCONCLRL|7FD4|Reserved|7FF4|EIDLEDCLRL|
|7F95|—|7FB5|ERXFCONCLRH|7FD5|Reserved|7FF5|EIDLEDCLRH|
|7F96|EUDASTCLRL|7FB6|EUDASTCLRL|7FD6|EUDASTCLRL|7FF6|EUDASTCLRL|
|7F97|EUDASTCLRH|7FB7|EUDASTCLRH|7FD7|EUDASTCLRH|7FF7|EUDASTCLRH|
|7F98|EUDANDCLRL|7FB8|EUDANDCLRL|7FD8|EUDANDCLRL|7FF8|EUDANDCLRL|
|7F99|EUDANDCLRH|7FB9|EUDANDCLRH|7FD9|EUDANDCLRH|7FF9|EUDANDCLRH|
|7F9A|—|7FBA|—|7FDA|—|7FFA|—|
|7F9B|—|7FBB|—|7FDB|—|7FFB|—|
|7F9C|EIRCLRL|7FBC|EIRCLRL|7FDC|EIRCLRL|7FFC|EIRCLRL|
|7F9D|EIRCLRH|7FBD|EIRCLRH|7FDD|EIRCLRH|7FFD|EIRCLRH|
|7F9E|ECON1CLRL|7FBE|ECON1CLRL|7FDE|ECON1CLRL|7FFE|ECON1CLRL|
|7F9F|ECON1CLRH|7FBF|ECON1CLRH|7FDF|ECON1CLRH|7FFF|ECON1CLRH|



**Note 1:** Bit Set and Bit Clear registers are not implemented for the base SFRs located between 7E80h and 7E9Fh. 

DS39935C-page 24 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

**TABLE 3-6: ENC424J600/624J600 SFR MAP (SET/CLR REGISTER MAP, 16-BIT PSP INTERFACE)** 

|**Bit Set R**|**egisters (3F80h to 3**|**FBFh)**<sup>**(1)**</sup>||||||
|---|---|---|---|---|---|---|---|
|**Addr**|**Name**|**Addr**|**Name**|**Addr**|**Name**|**Addr**|**Name**|
|3F80|ETXSTSET|3F90|EHT1SET|3FA0|Reserved|3FB0|Reserved|
|3F81|ETXLENSET|3F91|EHT2SET|3FA1|Reserved|3FB1|Reserved|
|3F82|ERXSTSET|3F92|EHT3SET|3FA2|Reserved|3FB2|Reserved|
|3F83|ERXTAILSET|3F93|EHT4SET|3FA3|Reserved|3FB3|Reserved|
|3F84|—|3F94|EPMM1SET|3FA4|Reserved|3FB4|Reserved|
|3F85|EDMASTSET|3F95|EPMM2SET|3FA5|Reserved|3FB5|Reserved|
|3F86|EDMALENSET|3F96|EPMM3SET|3FA6|Reserved|3FB6|EPAUSSET|
|3F87|EDMADSTSET|3F97|EPMM4SET|3FA7|Reserved|3FB7|ECON2SET|
|3F88|EDMACSSET|3F98|EPMCSSET|3FA8|Reserved|3FB8|ERXWMSET|
|3F89|—|3F99|EPMOSET|3FA9|Reserved|3FB9|EIESET|
|3F8A|—|3F9A|ERXFCON|3FAA|Reserved|3FBA|EIDLEDSET|
|3F8B|EUDASTSET|3F9B|EUDASTSET|3FAB|EUDASTSET|3FBB|EUDASTSET|
|3F8C|EUDANDSET|3F9C|EUDANDSET|3FAC|EUDANDSET|3FBC|EUDANDSET|
|3F8D|—|3F9D|—|3FAD|—|3FBD|—|
|3F8E|EIRSET|3F9E|EIRSET|3FAE|EIRSET|3FBE|EIRSET|
|3F8F|ECON1SET|3F9F|ECON1SET|3FAF|ECON1SET|3FBF|ECON1SET|
|**Bit Clear**|**Registers (3FC0h to**|**3FFFh)**<sup>**(1)**</sup>||||||
|**Addr**|**Name**|**Addr**|**Name**|**Addr**|**Name**|**Addr**|**Name**|
|3FC0|ETXSTCLR|3FD0|EHT1CLR|3FE0|Reserved|3FF0|Reserved|
|3FC1|ETXLENCLR|3FD1|EHT2CLR|3FE1|Reserved|3FF1|Reserved|
|3FC2|ERXSTCLR|3FD2|EHT3CLR|3FE2|Reserved|3FF2|Reserved|
|3FC3|ERXTAILCLR|3FD3|EHT4CLR|3FE3|Reserved|3FF3|Reserved|
|3FC4|—|3FD4|EPMM1CLR|3FE4|Reserved|3FF4|Reserved|
|3FC5|EDMASTCLR|3FD5|EPMM2CLR|3FE5|Reserved|3FF5|Reserved|
|3FC6|EDMALENCLR|3FD6|EPMM3CLR|3FE6|Reserved|3FF6|EPAUSCLR|
|3FC7|EDMADSTCLR|3FD7|EPMM4CLR|3FE7|Reserved|3FF7|ECON2CLR|
|3FC8|EDMACSCLR|3FD8|EPMCSCLR|3FE8|Reserved|3FF8|ERXWMCLR|
|3FC9|—|3FD9|EPMOCLR|3FE9|Reserved|3FF9|EIECLR|
|3FCA|—|3FDA|ERXFCONCLR|3FEA|Reserved|3FFA|EIDLEDCLR|
|3FCB|EUDASTCLR|3FDB|EUDASTCLR|3FEB|EUDASTCLR|3FFB|EUDASTCLR|
|3FCC|EUDANDCLR|3FDC|EUDANDCLR|3FEC|EUDANDCLR|3FFC|EUDANDCLR|
|3FCD|—|3FDD|—|3FED|—|3FFD|—|
|3FCE|EIRCLR|3FDE|EIRCLR|3FEE|EIRCLR|3FFE|EIRCLR|
|3FCF|ECON1CLR|3FDF|ECON1CLR|3FEF|ECON1CLR|3FFF|ECON1CLR|



**Note 1:** Bit Set and Bit Clear registers are not implemented for the base SFRs located between 3F40h and 3F4Fh. 

DS39935C-page 25 

 2010 Microchip Technology Inc. 

|<br>**TABLE 3-**<br> <br>**8-Bit**|**7:**<br>**ENC424J600/624J600 REGISTER FILE SUMMARY**<br>**High Byte (‘H’ Register)**<br>**Low Byte (‘L’ Register)**|
|---|---|
|<br>**File**<br>**Name**<br>|**Reset**<br>**Bit 7**<br>**Bit 6**<br>**Bit 5**<br>**Bit 4**<br>**Bit 3**<br>**Bit 2**<br>**Bit 1**<br>**Bit 0**<br>**Bit 7**<br>**Bit 6**<br>**Bit 5**<br>**Bit 4**<br>**Bit 3**<br>**Bit 2**<br>**Bit 1**<br>**Bit 0**|
|<br>**16-Bi**|**t**<br>**Bit 15**<br>**Bit 14**<br>**Bit 13**<br>**Bit 12**<br>**Bit 11**<br>**Bit 10**<br>**Bit 9**<br>**Bit 8**<br>**Bit 7**<br>**Bit 6**<br>**Bit 5**<br>**Bit 4**<br>**Bit 3**<br>**Bit 2**<br>**Bit 1**<br>**Bit 0**|
|<br>EUDAST|—<br>User-Defined Area Start Pointer (EUDAST<14:8>)<br>User-Defined Area Start Pointer (EUDAST<7:0>)<br>`00, 00`|
|EUDAND|—<br>User-Defined Area End Pointer (EUDAND<14:8>)<br>User-Defined Area End Pointer (EUDAND<7:0>)<br>`5F, FF`|
|ESTAT|INT<br>FCIDLE<br>RXBUSY<br>CLKRDY<br>r<br>PHYDPX<br>r<br>PHYLNK<br>PKTCNT7 PKTCNT6 PKTCNT5 PKTCNT4<br>PKTCNT3<br>PKTCNT2<br>PKTCNT1 PKTCNT0 `00, 00`|
|EIR|CRYPTEN MODEXIF<br>HASHIF<br>AESIF<br>LINKIF<br>r<br>r<br>r<br>r<br>PKTIF<br>DMAIF<br>r<br>TXIF<br>TXABTIF<br>RXABTIF<br>PCFULIF<br>`0A, 00`|
|ECON1|MODEXST<br>HASHEN<br>HASHOP<br>HASHLST<br>AESST<br>AESOP1<br>AESOP0<br>PKTDEC<br>FCOP1<br>FCOP0<br>DMAST<br>DMACPY<br>DMACSSD DMANOCS<br>TXRTS<br>RXEN<br>`00, 00`|
|ETXST|—<br>TX Start Address (ETXST<14:8>)<br>TX Start Address (ETXST<7:0>)<br>`00, 00`|
|ETXLEN|—<br>TX Length (ETXLEN<14:8>)<br>TX Length (ETXLEN<7:0>)<br>`00, 00`|
|ERXST|—<br>RX Buffer Start Address (ERXST<14:8>)<br>RX Buffer Start Address (ERXST<7:0>)<br>`53, 40`|
|ERXTAIL|—<br>RX Tail Pointer (ERXTAIL<14:8>)<br>RX Tail Pointer (ERXTAIL<7:0>)<br>`5F, FE`|
|ERXHEAD|—<br>RX Head Pointer (ERXHEAD<14:8>)<br>RX Head Pointer (ERXHEAD<7:0>)<br>`53, 40`|
|EDMAST|—<br>DMA Start Address (EDMAST<14:8>)<br>DMA Start Address (EDMAST<7:0>)<br>`00, 00`|
|EDMALEN|—<br>DMA Length (EDMALEN<14:8>)<br>DMA Length (EDMALEN<7:0>)<br>`00, 00`|
|EDMADST|—<br>DMA Destination Address (EDMADST<14:8>)<br>DMA Destination Address (EDMADST<7:0>)<br>`00, 00`|
|EDMACS|DMA Checksum, High Byte (EDMACS<15:8>)<br>DMA Checksum, Low Byte (EDMACS<7:0>)<br>`00, 00`|
|ETXSTAT|—<br>—<br>—<br>r<br>r<br>LATECOL<br>MAXCOL EXDEFER<br>DEFER<br>r<br>r<br>CRCBAD<br>COLCNT3<br>COLCNT2<br>COLCNT1 COLCNT0 `00, 00`|
|ETXWIRE|Transmit Byte Count on Wire (including collision bytes), High Byte (ETXWIRE<15:8>)<br>Transmit Byte Count on Wire (including collision bytes), Low Byte (ETXWIRE<7:0>)<br>`00, 00`|
|EHT1|Hash Table Filter (EHT1<15:8>)<br>Hash Table Filter (EHT1<7:0>)<br>`00, 00`|
|EHT2|Hash Table Filter (EHT2<31:24>)<br>Hash Table Filter (EHT2<23:16>)<br>`00, 00`|
|ETH3|Hash Table Filter (EHT3<47:40>)<br>Hash Table Filter (EHT3<39:32>)<br>`00, 00`|
|ETH4|Hash Table Filter (EHT4<63:56>)<br>Hash Table Filter (EHT4<55:48>)<br>`00, 00`|
|EPMM1|Pattern Match Filter Mask (EPMM1<15:8>)<br>Pattern Match Filter Mask (EPMM1<7:0>)<br>`00, 00`|
|EPMM2|Pattern Match Filter Mask (EPMM2<15:8>)<br>Pattern Match Filter Mask (EPMM2<7:0>)<br>`00, 00`|
|EPMM3|Pattern Match Filter Mask (EPMM3<15:8>)<br>Pattern Match Filter Mask (EPMM3<7:0>)<br>`00, 00`|
|EPMM4|Pattern Match Filter Mask (EPMM4<15:8>)<br>Pattern Match Filter Mask (EPMM4<7:0>)<br>`00, 00`|
|EPMCS|Pattern Match Filter Checksum, High Byte (EPMCS<15:8>)<br>Pattern Match Filter Checksum, Low Byte (EPMCS<7:0>)<br>`00, 00`|
|ERXFCON|HTEN<br>MPEN<br>—<br>NOTPM<br>PMEN3<br>PMEN2<br>PMEN1<br>PMEN0<br>CRCEEN<br>CRCEN<br>RUNTEEN<br>RUNTEN<br>UCEN<br>NOTMEEN<br>MCEN<br>BCEN<br>`00, 59`|
|<br>EPMO|Pattern Match Filter Offset, High Byte (EPMO<15:8>)<br>Pattern Match Filter Offset, Low Byte (EPMO<7:0>)<br>`00, 00`|
|<br>MACON1|r<br>r<br>—<br>—<br>r<br>r<br>r<br>r<br>—<br>—<br>—<br>LOOPBK<br>r<br>RXPAUS<br>PASSALL<br>r<br>`x0, 0D`|
|<br>MACON2|—<br>DEFER<br>BPEN<br>NOBKOFF<br>—<br>—<br>r<br>r<br>PADCFG2 PADCFG1 PADCFG0 TXCRCEN<br>PHDREN<br>HFRMEN<br>r<br>FULDPX<br>`40, B2`|
|<br>MABBIPG|—<br>—<br>—<br>—<br>—<br>—<br>—<br>—<br>—<br>BBIPG6<br>BBIPG5<br>BBIPG4<br>BBIPG3<br>BBIPG2<br>BBIPG1<br>BBIPG0<br>`00, 12`|
|<br>MAIPG|—<br>r<br>r<br>r<br>r<br>r<br>r<br>r<br>—<br>IPG6<br>IPG5<br>IPG4<br>IPG3<br>IPG2<br>IPG1<br>IPG0<br>`0C, 12`|
|<br>MACLCON|—<br>—<br>r<br>r<br>r<br>r<br>r<br>r<br>—<br>—<br>—<br>—<br>MAXRET3<br>MAXRET2<br>MAXRET1 MAXRET0 `37, 0F`|
|<br>MAMXFL<br>**Legend:**|MAC Maximum Frame Length, High Byte (MAMXFL<15:8>)<br>MAC Maximum Frame Length, Low Byte (MAMXFL<7:0>)<br>`05, EE`<br>— = unimplemented, read as ‘`0`’;`q`= unique MAC address or silicon revision nibble; r = reserved bit, do not modify;`x`= Reset value unknown. Reset values are shown in hexadecimal for each byte.|



#### **TABLE 3-7: ENC424J600/624J600 REGISTER FILE SUMMARY (CONTINUED)** 

|<br>**8-Bit**||||**High Byte (‘**|**H’ Register)**|||||||**Low Byte**|**(‘L’ Register)**|||||
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|**File**<br>**Name**|**Bit 7**|**Bit 6**|**Bit 5**|**Bit 4**|**Bit 3**|**Bit 2**|**Bit 1**|**Bit 0**|**Bit 7**|**Bit 6**|**Bit 5**|**Bit 4**|**Bit 3**|**Bit 2**|**Bit 1**|**Bit 0**|**Reset**|
|**16-Bit**|**Bit 15**|**Bit 14**|**Bit 13**|**Bit 12**|**Bit 11**|**Bit 10**|**Bit 9**|**Bit 8**|**Bit 7**|**Bit 6**|**Bit 5**|**Bit 4**|**Bit 3**|**Bit 2**|**Bit 1**|**Bit 0**||
|MICMD|—|—|—|—|—|—|—|—|—|—|—|—|—|—|MIISCAN|MIIRD|`--, 00`|
|MIREGADR|—|—|—|r|r|r|r|r|—|—|—|PHREG4|PHREG3|PHREG2|PHREG1|PHREG0|`01, 00`|
|MAADR3|MAC Addr|ess, Byte 6 (M|AADR<7:0>|)|||||MAC Addr|ess, Byte 5 (|MAADR<15:|8>)|||||`qq, qq`|
|MAADR2|MAC Addr|ess, Byte 4 (M|AADR<23:1|6>)|||||MAC Addr|ess, Byte 3 (|MAADR<31:|24>)/OUI By|te 3||||`qq, a3`|
|MAADR1|MAC Addr|ess, Byte 2 (M|AADR<39:3|2>)/OUI Byt|e 2||||MAC Addr|ess, Byte 1 (|MAADR<47:|40>)/OUI By|te 1||||`04, 00`|
|MIWR|MII Manage|ment Write D|ata, High By|te (MIWR<1|5:8>)||||MII Manag|ement Write|Data, Low B|yte (MIWR<|7:0>)||||`00, 00`|
|MIRD|MII Manage|ment Read|Data, High B|yte (MIRD<1|5:8>)||||MII Manag|ement Read|Data, Low B|yte (MIRD<|7:0>)||||`00, 00`|
|MISTAT|—|—|—|—|—|—|—|—|—|—|—|—|r|NVALID|SCAN|BUSY|`--, 00`|
|EPAUS|Pause Time|r Value, High|Byte (EPAU|S<15:8>)|||||Pause Tim|er Value, Low|Byte (EPA|US<7:0>)|||||`10, 00`|
|ECON2|ETHEN|STRCH|TXMAC|SHA1MD5|COCON3|COCON2|COCON1|COCON0|AUTOFC|TXRST|RXRST|ETHRST|MODLEN1|MODLEN0|AESLEN1|AESLEN0|`CB, 00`|
|ERXWM|RXFWM7|RXFWM6|RXFWM5|RXFWM4|RXFWM3|RXFWM2|RXFWM1|RXFWM0|RXEWM7|RXEWM6|RXEWM5|RXEWM4|RXEWM3|RXEWM2|RXEWM1|RXEWM0|`10, 0F`|
|EIE|INTIE|MODEXIE|HASHIE|AESIE|LINKIE|r|r|r|r|PKTIE|DMAIE|r|TXIE|TXABTIE|RXABTIE|PCFULIE|`80, 10`|
|EIDLED|LACFG3|LACFG2|LACFG1|LACFG0|LBCFG3|LBCFG2|LBCFG1|LBCFG0|DEVID2|DEVID1|DEVID0|REVID4|REVID3|REVID2|REVID1|REVID0|`26, qq`|
|EGPDATA|r|r|r|r|r|r|r|r|General Pu|rpose Data|Window Reg|ister|||||`--, xx`|
|ERXDATA|r|r|r|r|r|r|r|r|Ethernet R|X Data Wind|ow Register||||||`--, xx`|
|EUDADATA|r|r|r|r|r|r|r|r|User-Defin|ed Area Dat|a Window R|egister|||||`--, xx`|
|EGPRDPT|—|General Pu|rpose Windo|w Read Poin|ter, High Byte|(ETXRDPT|<14:8>)||General Pu|rpose Windo|w Read Poi|nter, Low By|te (ETXRDPT|<7:0>)|||`05, FA`|
|EGPWRPT|—|General Pu|rpose Windo|w Write Poin|ter, High Byte|(ETXWRPT|<14:8>)||General Pu|rpose Windo|w Write Poi|nter, Low By|te (ETXWRPT|<7:0>)|||`00, 00`|
|ERXRDPT|—|RX Window|Read Point|er, High Byte|(ERXRDPT<|14:8>)|||RX Window|Read Point|er, Low Byte|(ERXRDPT|<7:0>)||||`05, FA`|
|ERXWRPT|—|RX Window|Write Pointe|r, High Byte|(ERXWRPT<|14:8>)|||RX Window|Write Point|er, Low Byte|(ERXWRPT|<7:0>)||||`00, 00`|
|EUDARDPT|—|UDA Wind|ow Read Poi|nter (EUDAR|DPT<14:8>)||||UDA Wind|ow Read Poi|nter (EUDA|RDPT<7:0>)|||||`05, FA`|
|EUDAWRPT|—|UDA Wind|ow Write Poi|nter (EUDAW|RPT<14:8>)||||UDA Wind|ow Write Poi|nter (EUDA|WRPT<7:0>)|||||`00, 00`|



**Legend:** — = unimplemented, read as ‘ `0` ’; `q` = unique MAC address or silicon revision nibble; r = reserved bit, do not modify; `x` = Reset value unknown. Reset values are shown in hexadecimal for each byte. 

# **ENC424J600/624J600** 

### **3.3 PHY Special Function Registers** 

The PHY registers provide configuration and control of the PHY module, as well as status information about its operation. These 16-bit registers are located in their own memory space, outside of the main SFR space. 

Unlike other SFRs, the PHY SFRs are not directly accessible through the SPI or PSP interfaces. Instead, access is accomplished through a special set of MAC control registers that implement a Media Independent Interface Management (MIIM) defined by IEEE 802.3; these are the MICMD, MISTAT and MIREGADR registers. 

There are a total of 32 PHY addresses; however, only 10 locations implement user-accessible registers listed in Table 3-8. Writes to unimplemented locations are ignored and any attempts to read these locations return FFFFh. Do not write to reserved PHY register locations and ignore their content if read. 

#### 3.3.1 READING PHY REGISTERS 

When a PHY register is read, the entire 16 bits are obtained. 

To read from a PHY register: 

1. Write the address of the PHY register to read from into the MIREGADR register (Register 3-1). Make sure to also set reserved bit 8 of this register. 

2. Set the MIIRD bit (MICMD<0>, Register 3-2). The read operation begins and the BUSY bit (MISTAT<0>, Register 3-3) is automatically set by hardware. 

3. Wait 25.6 s. Poll the BUSY (MISTAT<0>) bit to be certain that the operation is complete. While busy, the host controller should not start any MIISCAN operations or write to the MIWR register. When the MAC has obtained the register contents, the BUSY bit will clear itself. 

4. Clear the MIIRD (MICMD<0>) bit. 

**TABLE 3-8: PHY SPECIAL FUNCTION REGISTER MAP** 

|**Address**|**Name**|**Address**|**Name**|
|---|---|---|---|
|00|PHCON1|10|Reserved|
|01|PHSTAT1|11|PHCON2|
|02|Reserved|12|Reserved|
|03|Reserved|13|—|
|04|PHANA|14|Reserved|
|05|PHANLPA|15|Reserved|
|06|PHANE|16|Reserved|
|07|—|17|Reserved|
|08|—|18|—|
|09|—|19|—|
|0A|—|1A|—|
|0B|—|1B|PHSTAT2|
|0C|—|1C|Reserved|
|0D|—|1D|Reserved|
|0E|—|1E|Reserved|
|0F|—|1F|PHSTAT3|



5. Read the desired data from the MIRD register. For 8-bit interfaces, the order that these bytes are read is unimportant. 

#### 3.3.2 WRITING PHY REGISTERS 

When a PHY register is written to, the entire 16 bits are written at once; selective bit writes are not implemented. If it is necessary to reprogram only select bits in the register, the host microcontroller must first read the PHY register, modify the resulting data and then write the data back to the PHY register. 

To write to a PHY register: 

1. Write the address of the PHY register to write to into the MIREGADR register. Make sure to also set reserved bit 8 of this register. 

2. Write the 16 bits of data into the MIWR register. The low byte must be written first, followed by the high byte. 

3. Writing to the high byte of MIWR begins the MIIM transaction and the BUSY (MISTAT<0>) bit is automatically set by hardware. 

The PHY register is written after the MIIM operation completes, which takes 25.6 s. When the write operation has completed, the BUSY bit clears itself. The host controller should not start any MIISCAN, MIWR or MIIRD operations while the BUSY bit is set. 

DS39935C-page 28 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### 3.3.3 SCANNING A PHY REGISTER 

The MAC can be configured to perform automatic back-to-back read operations on a PHY register. This can reduce the host controller complexity when periodic status information updates are desired. 

To perform the scan operation: 

1. Write the address of the PHY register to read from into the MIREGADR register. Make sure to also set reserved bit 8 of this register. 

2. Set the MIISCAN (MICMD<1>) bit. The scan operation begins and the BUSY (MISTAT<0>) bit is automatically set by hardware. The first read operation will complete after 25.6 s. Subsequent reads will be done at the same interval until the operation is cancelled. The NVALID (MISTAT<2>) bit may be polled to determine when the first read operation is complete. 

After setting the MIISCAN bit, the MIRD register will automatically be updated every 25.6 s. There is no status information which can be used to determine when the MIRD registers are updated. On the SPI or 8-bit PSP interfaces, the host controller can only read one register location at a time. Therefore, it must not be assumed that the values of MIRDL and MIRDH were read from the PHY at exactly the same time. 

When the MIISCAN operation is in progress, the host controller must not attempt to write to MIWR or start an MIIRD operation. The MIISCAN operation can be cancelled by clearing the MIISCAN (MICMD<1>) bit and then polling the BUSY (MISTAT<0>) bit. New operations may be started after the BUSY bit is cleared. 

#### **REGISTER 3-1: MIREGADR: MII MANAGEMENT ADDRESS REGISTER** 

|U-0<br>U-0|U-0<br>R/W-0|R/W-0|R/W-0|R/W-0|R/W-1|
|---|---|---|---|---|---|
|—<br>—|—<br>r|r|r|r|r|
|bit 15|||||bit 8|
|U-0<br>U-0|U-0<br>R/W-0|R/W-0|R/W-0|R/W-0|R/W-0|
|—<br>—|—<br>PHREG4|PHREG3|PHREG2|PHREG1|PHREG0|
|bit 7|||||bit 0|
|**Legend:**||||||
|R = Readable bit|W = Writable bit|U = Unimplem|ented bit, read|as ‘0’||
|-n = Value at POR|‘1’ = Bit is set|‘0’ = Bit is clea|red|x = Bit is unkn|own|



bit 15-13 **Unimplemented:** Read as ‘ `0` ’ bit 12-8 **Reserved:** Write as ‘ `00001` ’ (01h) bit 7-5 **Unimplemented:** Read as ‘ `0` ’ 

bit 4-0 **PHREG<4:0>:** MII Management PHY Register Address Select bits 

The address of the PHY register which MII Management read and write operations will apply to. 

DS39935C-page 29 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

#### **REGISTER 3-2: MICMD: MII MANAGEMENT COMMAND REGISTER** 

|U-0|U-0|U-0<br>U-0|U-0|U-0|U-0|U-0|
|---|---|---|---|---|---|---|
|—|—|—<br>—|—|—|—|—|
|bit 15||||||bit 8|
|U-0|U-0|U-0<br>U-0|U-0|U-0|R/W-0|R/W-0|
|—|—|—<br>—|—|—|MIISCAN|MIIRD|
|bit 7||||||bit 0|
|**Legend:**|||||||
|R = Readable|bit|W = Writable bit|U = Unimplem|ented bit, rea|d as ‘0’||
|-n = Value at|POR|‘1’ = Bit is set|‘0’ = Bit is clea|red|x = Bit is unkn|own|



- bit 15-2 **Unimplemented:** Read as ‘ `0` ’ 

- bit 1 **MIISCAN:** MII Scan Enable bit 

   - `1` = PHY register designated by MIREGADR<4:0> is continuously read and the data is copied to MIRD `0` = No MII Management scan operation is in progress 

- bit 0 **MIIRD:** MII Read Enable bit 

   - `1` = PHY register designated by MIREGADR<4:0> is read once and the data is copied to MIRD `0` = No MII Management read operation is in progress 

#### **REGISTER 3-3: MISTAT: MII MANAGEMENT STATUS REGISTER** 

|U-0|U-0|U-0|U-0|U-0|U-0|U-0|U-0|
|---|---|---|---|---|---|---|---|
|—|—|—|—|—|—|—|—|
|bit 15|||||||bit 8|
|U-0|U-0|U-0|U-0|R-0|R-0|R-0|R-0|
|—|—|—|—|r|NVALID|SCAN|BUSY|
|bit 7|||||||bit 0|



##### **Legend:** 

R = Readable bit W = Writable bit U = Unimplemented bit, read as ‘0’ -n = Value at POR ‘1’ = Bit is set ‘0’ = Bit is cleared x = Bit is unknown 

- bit 15-4 **Unimplemented:** Read as ‘ `0` ’ 

- bit 3 **Reserved:** Ignore on read 

- bit 2 **NVALID:** MII Management Read Data Not Valid Status bit 

- `1` = The contents of MIRD are not valid yet `0` = The MII Management read cycle has completed and MIRD has been updated 

- bit 1 **SCAN:** MII Management Scan Status bit 

   - `1` = MII Management scan operation is in progress `0` = No MII Management scan operation is in progress 

- bit 0 **BUSY:** MII Management Busy Status bit 

   - `1` = A PHY register is currently being read or written to `0` = The MII Management interface is Idle 

DS39935C-page 30 

 2010 Microchip Technology Inc. 

#### **TABLE 3-9: PHY REGISTER FILE SUMMARY** 

|**File Name**|**Bit 15**|**Bit 14**|**Bit 13**|**Bit 12**|**Bit 11**|**Bit 10**|**Bit 9**|**Bit 8**|**Bit 7**|**Bit 6**|**Bit 5**|**Bit 4**|**Bit 3**|**Bit 2**|**Bit 1**|**Bit 0**|**Value**<br>**on**<br>**Reset**|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|PHCON1|PRST|PLOOPBK|SPD100|ANEN|PSLEEP|r|RENEG|PFULDPX|r|r|r|r|r|r|r|r|`10, 00`|
|PHSTAT1|r|FULL100|HALF100|FULL10|HALF10|r|r|r|r|r|ANDONE|LRFAULT|ANABLE|LLSTAT|r|EXTREGS|`78, 09`|
|PHANA|ADNP|r|ADFAULT|r|ADPAUS1|ADPAUS0|r|AD100FD|AD100|AD10FD|AD10|ADIEEE4|ADIEEE3|ADIEEE2|ADIEEE1|ADIEEE0|`01, E1`|
|PHANLPA|LPNP|LPACK|LPFAULT|r|LPPAUS1|LPPAUS0|LP100T4|LP100FD|LP100|LP10FD|LP10|LPIEEE4|LPIEEE3|LPIEEE2|LPIEEE1|LPIEEE0|`xx, xx`|
|PHANE|r|r|r|r|r|r|r|r|r|r|r|PDFLT|r|r|LPARCD|LPANABL|`00, 00`|
|PHCON2|r|r|EDPWRDN|r|EDTHRES|r|r|r|r|r|r|r|r|FRCLNK|EDSTAT|r|`00, 02`|
|PHSTAT2|r|r|r|r|r|r|r|r|r|r|r|PLRITY|r|r|r|r|`xx, 0x`|
|PHSTAT3|r|r|r|r|r|r|r|r|r|r|r|SPDDPX2|SPDDPX1|SPDDPX0|r|r|`00, 40`|



**Legend:** r = reserved bit, write as ‘ `0` ’; ignore on read; `x` = unknown. Reset values are shown in hexadecimal for each byte. 

**ENC424J600/624J600** 

### **3.4 Cryptographic Data Memory** 

The cryptographic data memory is used to store key and data information for the Modular Exponentiation, AES and MD5/SHA-1 hashing engines. The RAM for these modules is actually implemented inside of the modules themselves; this allows fast memory access for the access-intensive encryption engines, as well as the simultaneous use of more than one module by an application. This memory is mapped into an area of address space that is accessible only by the DMA controller. The host controller must write to the cryptographic data memory by writing data to the 24-Kbyte SRAM buffer, then using the DMA to copy it into the security engine. Reading is performed in the opposite order, using the DMA to copy the data out of the security engine and into the SRAM buffer. 

The mapping of the cryptographic space is shown in Figure 3-3. For additional information on the cryptographic engines, refer to **Section 15.0 “Cryptographic Security Engines”** . For additional information on the DMA controller, see **Section 14.0 “Direct Memory Access (DMA) Controller”** . 

**FIGURE 3-3: CRYPTOGRAPHIC DATA MEMORY MAPPING** 

|DMA Pointers||
|---|---|
|Exponent (E)<br>(up to 1024 bits)<br>**ntiation**|7800h<br>787Fh<br>|
|Data/Result (X/Y)<br>(up to 1024 bits)<br>**r Expone**|7880h<br>78FFh|
|Modulus (M)<br>(512, 768 or 1024 bits)<br>**Modula**|7900h<br>797Fh|
|Unimplemented||
|Data In<br>(512 bits)<br>**ash**|7A00h<br>7A3Fh<br>|
|Initialization Vector/State In<br>(160 bits)<br>**A-1 H**|7A40h<br>7A53h<br>|
|Length State In<br>(55 bits)<br>**5/SH**|7A54h<br>7A5Bh|
|Digest/State Out<br>(128 or 160 bits)<br>**MD**|7A70h<br>7A83h<br>|
|Length State Out (55 bits)|7A84h<br>7A8Bh|
|Unimplemented||
|Encryption Key<br>(128, 192 or 256 bits)<br>|7C00h<br>7C1Fh<br>|
|Text A In/Out (128 bits)<br>**AES**|7C20h<br>7C2Fh<br>|
|Text B In/Out (128 bits)|7C30h<br>7C3Fh<br>|
|XOR Out (128 bits)|7C40h<br>7C4Fh|



### **3.5 SRAM Buffer** 

The SRAM buffer is a bulk 12K word x 16-bit (24 Kbytes) memory, used for TX/RX packet buffering and general purpose storage by the host microcontroller. In most cases, the memory is accessed using a byte-oriented interface, so the memory can normally be thought of as a simple 24-Kbyte memory buffer divided into a general purpose/TX area and an RX area (Figure 3-4). 

**FIGURE 3-4: SRAM BUFFER ORGANIZATION** 



<!-- Start of picture text -->
0000h<br>General Purpose<br>Buffer<br>ERXST – 1<br>ERXST<br>Circular RX FIFO<br>Buffer<br>5FFFh<br><!-- End of picture text -->

Ethernet communications on 10Base-T and 100Base-TX networks occur at a fixed speed of 10 Mbps or 100 Mbps, respectively. Intra-byte gaps are not allowed. This requires the host controller to build outbound transmit frames in their entirety in the SRAM buffer before the hardware is allowed to begin transmission. Similarly, when receiving packets, the buffer provides space for the hardware to write the incoming packet without forcing the host microcontroller to immediately read and process the packet. 

After the part exits Reset, the entire buffer is accessible by the host controller, regardless of other transmit, receive or DMA operations that may simultaneously also be accessing the general purpose or receive buffer memory. 

DS39935C-page 32 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### 3.5.1 GENERAL PURPOSE BUFFER 

The general purpose buffer memory starts at address 0000h and includes all memory up to, but not including, the memory address pointed to by the ERXST register (i.e., ERXST – 1). 

This buffer can be used to store transmit packets, received data that the host controller wishes to save for an extended period, or any type of volatile or state information that the host controller does not have room internally to save. Upper layer communications protocols and applications, such as a TCP/IP stack with SSL or TLS security, are generally infeasible or will perform poorly over high latency Internet links without using large buffers. 

For reliable, connection oriented protocols like TCP, the maximum theoretical throughput is directly proportional to the round trip Acknowledgement latency of the link and the size of the corresponding transmit or receive buffer. The general purpose buffer memory on the ENCX24J600 is well suited for use by TCP for implementing high-performance communications across the Internet, where round trip Acknowledgement latency is in the order of many milliseconds. 

#### 3.5.2 RECEIVE BUFFER 

The receive buffer constitutes a circular FIFO buffer managed by hardware. The buffer extends inclusively from the byte pointed to by the ERXST Pointer, to the very end of the SRAM at address 5FFFh. The size of the buffer, in bytes, is therefore defined as: 

##### RX Buffer Size = 5FFFh – ERXST + 1 

As bytes of data are received from the Ethernet interface, they are written into the receive buffer sequentially. However, after the memory at address 5FFFh is written to, the hardware will automatically wrap around and write the next byte of received data to the ERXST address. As a result, the receive hardware will never write outside the boundaries of the RX FIFO buffer. 

For proper 16-bit word alignment, the ERXST Pointer is required to point to an even memory address. The Least Significant bit of this register is read-only and fixed as ‘ `0` ’ to force even alignment. All other implemented bits in this register are read/write and can be programmed by software to point to any even address, from 0000h to 5FFEh. 

The default value of ERXST on device Reset is 5340h. This allocates 21,312 bytes to the general purpose buffer and 3,264 bytes to the RX buffer. This RX buffer size is adequate to store at least two maximum length Ethernet frames, or any combination of numerous smaller packets. 

The host controller may only program the ERXST Pointer when the receive logic is disabled. The pointer must not be modified while the receive logic is enabled by having RXEN (ECON1<0>) set. 

The receive memory is always accessible to the RX hardware, regardless of transmit, DMA operations or host controller read/write operations, which may be accessing the SRAM simultaneously. The RX hardware will never drop a packet due to insufficient memory access bandwidth. 

#### 3.5.3 TRANSMIT BUFFER 

The ENC624J600 family does not implement a dedicated transmit buffer. The transmit hardware has the flexibility of transmitting data starting at any memory address, including odd memory addresses which are off of a 16-bit word boundary. The host controller can transmit data from either the general purpose area or RX FIFO area of the entire 24 Kbytes of SRAM. 

Because of the transmit flexibility, the host controller may store many prebuilt packets in the general purpose buffer for quick transmission. Alternatively, because the hardware can transmit data from the receive buffer, it is possible to quickly modify certain packet header fields and retransmit received packets without reading the entire packet contents into the host microcontroller. This feature may improve performance on certain proxy, gateway or echoing (“ping”) applications. 

The transmit hardware performs reads from the SRAM only; it never writes anything into the SRAM. 

The entire SRAM is always accessible to the TX hardware, regardless of the receive activity, DMA operations or host controller read/write operations, which may be simultaneously attempting to access the SRAM. 

#### 3.5.4 DIRECT SRAM BUFFER ACCESS 

When one of the PSP interfaces is used, the SRAM buffer is directly accessible through the interface. Assuming that all necessary address lines are connected, all addresses in the memory maps shown in Figure 3-2 (except for the cryptographic data memory) may be directly read and written to. When accessed through this manner, the host controller must handle all address increment and wrap-around calculations that may be necessary. This also includes translation from byte to word addressing when a 16-bit PSP interface is used. 

Direct access is unavailable when the SPI interface is used. 

DS39935C-page 33 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### 3.5.5 INDIRECT SRAM BUFFER ACCESS 

Indirect access to the SRAM buffer is available to all I/O interfaces. For the SPI interface, it is the only method available. For PSP interfaces, it may be used in addition to the direct access method. 

Three separate pointer pairs are available for the host microcontroller to use when accessing the SRAM: 

- General Purpose Buffer Read/Write Pointer (EGPRDPT/EGPWRPT) 

- Receive Buffer Read/Write Pointer (ERXRDPT/ERXWRPT) 

- User-Defined Area Read/Write Pointer (EUDARDPT/EUDAWRPT) 

Each of these pointer pairs provides an 8-bit virtual window register (EGPDATA, ERXDATA and EUDATA) through which the SRAM data is read or written. The pointers and their associated data windows are shown in Figure 3-5. 

EGPDATA, ERXDATA and EUDADATA are all 8 bits wide. When writing to them using a 16-bit PSP interface, the low-order byte select or write enable must be used; strobing the high byte Byte Select or Write Enable has no effect. When reading from a 16-bit PSP interface, one byte of useful data will be returned on the lower 8 bits of the data bus; the upper 8 bits are to be ignored. 

When a data window register is read, the memory contents at the address indicated by the corresponding Read Pointer are obtained and presented to the host microcontroller. Similarly, when a data window register is written, the memory contents at the address indicated by the corresponding Write Pointer are updated by the data from the host microcontroller. Following a read/write operation, the appropriate pointer is automatically incremented in hardware. 

#### **FIGURE 3-5: POINTERS FOR INDIRECT BUFFER ACCESS** 



<!-- Start of picture text -->
Data Windows Buffer Pointers<br>0000h<br>Write<br>EGPDATA EGPDATA EGPWRPT<br>Write<br>ERXDATA ERXDATA ERXWRPT<br>General Purpose<br>Buffer<br>Read<br>EUDADATA EUDARDPT<br>EUDADATA<br>EUDADATA EUDAWRPT<br>Write<br>ERXST – 1<br>ERXST<br>Read<br>EGPDATA EGPRDPT<br>Circular RX FIFO<br>Buffer<br>Read<br>ERXDATA ERXRDPT<br>5FFFh<br>EUDAST<br>Unimplemented EUDAND<br><!-- End of picture text -->

DS39935C-page 34 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

For example, to read data from address 5402h of the buffer: 

1. Write 5402h to EGPRDPT. 

2. Read from EGPDATA. 

Following the read, the EGPRDPT value normally increments by 1 (to 5403h in this example). If the host subsequently wants to read from address 5403h, it can simply perform a second read from the EGPDATA Window register. The Write Pointer, EGPWRPT, is not affected by the read operation. 

Similarly, to write A3h to address 0007h of the buffer: 

1. Write 0007h to EGPWRPT. 

2. Write A3h to EGPDATA. 

Following the write, the EGPWRPT value normally increments by 1 (to 0008h in this example). The Read Pointer, EGPRDPT, is not affected by the write operation. 

Each of the three pointer sets (general purpose, receive and user-defined area) can be used to access any address within the SRAM buffer. They differ from each other based on their address wrapping behavior. 

Applications may choose to use all three pointer interfaces to access the RAM. This may offer maximum application performance as it will require minimal context switching overhead when, for example, switching from reading a received packet to reading from general purpose RAM. However, for simplicity, some applications may prefer to use only one or two of the three E*DATA interfaces. 

#### 3.5.5.1 Circular Wrapping with EGPDATA 

Normally, operations involving EGPDATA cause the EGPRDPT or EGPWRPT Pointer to automatically increment by one byte address. However, if the end of the general purpose buffer area (ERXST – 1) is reached, or the end of the implemented SRAM (5FFFh) is reached, the pointer will increment to address 0000h instead, causing subsequent accesses to wrap around to the beginning of the SRAM buffer (Figure 3-6). The increment behavior logic is explained in Equation 3-1. 

**FIGURE 3-6: CIRCULAR BUFFER WRAPPING USING THE EGPDATA WINDOW** 



<!-- Start of picture text -->
0000h<br>General Purpose<br>Buffer<br>ERXST – 1<br>ERXST<br>Circular RX FIFO<br>Buffer<br>5FFFh<br>Unimplemented<br><!-- End of picture text -->

#### **EQUATION 3-1: POINTER INCREMENT LOGIC FOR EGPRDPT AND EGPWRPT** 

if EGPRDPT/EGPWRPT = ERXST – 1, then EGPRDPT/EGPWRPT = 0000h else if EGPRDPT/EGPWRPT = 5FFFh, then EGPRDPT/EGPWRPT = 0000h 

else EGPRDPT/EGPWRPT = EGPRDPT/EGPWRPT + 1 

DS39935C-page 35 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

#### 3.5.5.2 Circular Wrapping with ERXDATA 

As with the general purpose pointers, operations with ERXDATA normally cause the ERXRDPT or ERXWRPT Pointer to automatically increment by one byte address. However, if the end of the receive buffer area (5FFFh) is reached, the pointer will increment to the start of the receive FIFO buffer area instead, as defined by ERXST (Figure 3-7). 

The receive wrapping rules for the ERXDATA interface are identical to the buffer wrapping rules used by the receive hardware. Therefore, this register interface is ideally suited to reading packet data from the receive buffer. The host controller can set the ERXRDPT value at the start of a packet in the receive buffer and sequentially read out the entire packet contents without having to write to the ERXRDPT Read Pointer again. 

#### **FIGURE 3-7: CIRCULAR BUFFER WRAPPING USING THE ERXDATA WINDOW** 



<!-- Start of picture text -->
0000h<br>General Purpose<br>Buffer<br>ERXST – 1<br>ERXST<br>Circular RX FIFO<br>Buffer<br>5FFFh<br>Unimplemented<br><!-- End of picture text -->

#### **EQUATION 3-2: POINTER INCREMENT LOGIC FOR ERXRDPT AND ERXWRPT** 

if ERXRDPT/ERXWRPT = 5FFFh, then ERXRDPT/ERXWRPT = ERXST 

else 

ERXRDPT/ERXWRPT = ERXRDPT/ERXWRPT + 1 

#### 3.5.5.3 Circular Wrapping with EUDADATA 

The user-defined buffer area is primarily useful for setting up a circular FIFO within the general purpose area for use by TCP/IP stacks or other applications. The wrap-around behavior of the user-defined buffer area is somewhat more complicated than with the general purpose or receive buffer cases. This is because the user-definable boundaries set by EUDAST and EUDAND take priority over normal wrapping behavior. 

Like other pointers, EUDAST and EUDAND are fully user-configurable from the host microcontroller. Unlike ERXST, which must not be modified while the receive hardware is enabled, EUDAST and EUDAND can be modified at any time. 

As in the previous instances, operations with EUDADATA normally cause the EUDARDPT or EUDAWRPT Pointer to automatically increment by one byte address. If the value in EUDAND is reached, the pointer will increment to the address specified by EUDAST instead. However, if the end of memory (5FFFh) is reached, and EUDAND is located at some other address, the pointer will increment to the beginning of memory (0000h). If EUDAND is set to 5FFFh, the pointer address increments to the value of EUDAST, instead of 0000h. 

The increment behavior logic is explained in Equation 3-3. 

#### **EQUATION 3-3: POINTER INCREMENT LOGIC FOR EUDARDPT AND EUDAWRPT** 

if EUDARDPT/EUDAWRPT = EUDAND, then EUDARDPT/EUDAWRPT = EUDAST else if EUDARDPT/EUDAWRPT = 5FFFh, then EUDARDPT/EUDAWRPT = 0000h 

else 

EUDARDPT/EUDAWRPT = EUDARDPT/EUDAWRPT + 1 

DS39935C-page 36 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

The user-defined area start address, EUDAST, is a read/write register. For wrapping to work correctly, the hardware enforces 16-bit even word alignment of this register by internally having the Least Significant bit tied off to ‘ `0` ’. Similarly, the user-defined area end address, EUDAND, is a read/write register that is forced to an odd memory address. The Least Significant bit of EUDAND is internally tied to ‘ `1` ’. Applications wishing to set up general purpose circular FIFOs in memory using these hardware features must observe these same alignment requirements. 

If the user-defined area end address, EUDAND, is at a higher memory address relative to the start address, EUDAST, the buffer wraps to either EUDAST or the beginning of memory, depending on where the EUDARDPT or EUDAWRPT Pointers are located. This is shown in Case 1 of Figure 3-8. 

In some cases (for example, when accessing fragmented data), it may be useful to place the EUDAST Pointer at a higher memory address relative to the end address. When organized in such a manner, an “exclusion zone” in the middle of the memory range is created; sequential read/write operations with the 

user-defined area pointers will jump over the range of addresses between EUDAND and EUDAST. This is shown in Case 2. 

If the user-defined buffer is not needed, it can effectively be disabled by setting EUDAST and EUDAND to addresses outside of the implemented memory area. For example, if EUDAST is set to 6000h and EUDAND is set to 6001h, EUDARDPT and EUDAWRPT will never reach these addresses. Instead, they wrap from the end of implemented RAM to its beginning, as shown in Case 3. 

When the user-defined buffer is disabled, the host controller can use the EUDADATA interface as a second general purpose window into RAM. Unlike the original general purpose pointers, however, EUDARDPT and EUDAWRPT do not wrap at the ERXST boundary, thereby allowing access to the full SRAM buffer area. This may be beneficial for debugging and testing purposes where it may be desirable to read or write the entire SRAM buffer in a single operation. 

**FIGURE 3-8: CIRCULAR BUFFER WRAPPING USING THE EUDATA WINDOW** 



<!-- Start of picture text -->
0000h 0000h 0000h<br>EUDAST<br>User-Defined<br>General Purpose General Purpose<br>Buffer<br>Buffer Buffer<br>EUDAND<br>EUDAND<br>Excluded<br>General Purpose<br>Buffer EUDAST<br>Circular RX FIFO Circular RX FIFO Circular RX FIFO<br>Buffer Buffer Buffer<br>5FFFh 5FFFh 5FFFh<br>EUDAST<br>Unimplemented Unimplemented Unimplemented EUDAND<br>Case 1: Case 2: Case 3:<br>EUDAND > EUDAST EUDAST > EUDAND EUDAST and EUDAND > 5FFFh<br>Normal User-Defined Buffer User-Defined Buffer with User-Defined Buffer Disabled<br>“Exclusion Zone”<br><!-- End of picture text -->



DS39935C-page 37 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### **NOTES:** 

DS39935C-page 38 

 2010 Microchip Technology Inc. 

